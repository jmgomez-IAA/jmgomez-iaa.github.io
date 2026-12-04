---
title: "Cómo habla GRMON con una LEON3: espiando la AHB Debug UART con socat"
date: 2016-11-03
categories:
  - blog
tags:
  - gaisler
  - leon3
  - grlib
  - grmon
  - uart
  - socat
excerpt: "GRMON es el monitor de depuración de Gaisler para procesadores LEON. Cuando no hay JTAG ni SpaceWire a mano, se conecta por un simple puerto serie a la AHB Debug UART (AHBUART) del diseño GRLIB. Quería saber qué viaja exactamente por ese…"
---

> Escrito en 2026 a partir de mis notas de noviembre de 2016. GRMON 1.1.58 y GRLIB build 4109 eran las versiones de entonces; el protocolo de la AHB UART no ha cambiado.

GRMON es el monitor de depuración de Gaisler para procesadores LEON. Cuando no hay JTAG ni SpaceWire a mano, se conecta por un simple puerto serie a la **AHB Debug UART** (AHBUART) del diseño GRLIB. Quería saber qué viaja exactamente por ese cable, para poder leer y escribir memoria de la placa desde un programa propio sin depender de GRMON.

La idea: poner un "hombre en medio" entre GRMON y el puerto serie real que guarde en ficheros todo lo que pasa en cada sentido.

## Un puerto serie falso con socat

`socat` puede crear pseudo-terminales (`pty`) y unirlos con dispositivos reales. Con un solo comando se abre el puerto real, se crea un puerto virtual `/dev/ttyUSB1` para GRMON y se copia con `tee` cada dirección del tráfico a un fichero:

```shell
# Shell 1: puente entre el puerto real y uno virtual, guardando ambos sentidos
socat /dev/ttyUSB0,raw,echo=0 \
  SYSTEM:'tee input.bin | socat - "PTY,link=/dev/ttyUSB1,raw,echo=0,waitslave" | tee output.bin'

# Shell 2: GRMON usa el puerto virtual
grmon -uart /dev/ttyUSB1
```

- `raw,echo=0` es imprescindible: el puerto tiene que pasar los bytes tal cual, sin procesar finales de línea ni devolver eco.
- `waitslave` hace que socat espere a que alguien abra el pty antes de empezar.
- `input.bin` es lo que **responde la placa**; `output.bin` es lo que **envía GRMON**.

Para probar sin placa también sirve un par de pty unidos entre sí:

```shell
socat -d -d pty,link=/dev/ttyUSB0,raw,echo=0,b115200 pty,raw,echo=0,b115200
```

## Lo que se ve en el cable

GRMON arrancó con normalidad (detectó una LEON3FT a 25 MHz, dos GRSPW, MIL-STD-1553 y la controladora de memoria FT) y los ficheros se llenaron. El principio de `output.bin`:

```
55 55                    <- sincronización de baudios
80 80 00 00 14           <- leer 1 palabra en 0x80000014
80 ff ff ff f0           <- leer 1 palabra en 0xFFFFFFF0
87 ff ff f8 00           <- leer 8 palabras en 0xFFFFF800
87 ff ff f8 20           <- leer 8 palabras en 0xFFFFF820
...
```

Y la respuesta de la placa a la lectura de `0xFFFFFFF0` es `01 98 10 0D`: dispositivo `0x198` y build `0x100D` = 4109, exactamente lo que GRMON muestra como *Device ID* y *GRLIB build version*. A partir de ahí GRMON recorre la tabla *plug&play* de AHB (`0xFFFFF000`–`0xFFFFFFFF`) de 8 en 8 palabras para descubrir qué núcleos hay en el diseño.

## El protocolo

Con unas cuantas órdenes conocidas el formato queda claro. Por ejemplo, en GRMON:

```
grlib> wmem 0x40001000 0x12345678
grlib> mem 0x40001000
```

genera en el cable:

```
c0 40 00 10 00 12 34 56 78     <- escribir 1 palabra: 0x12345678 en 0x40001000
83 40 00 10 00                 <- leer 4 palabras desde 0x40001000
83 40 00 10 10                 <- leer 4 palabras desde 0x40001010
...
```

y la placa contesta con los datos, sin cabecera: `12 34 56 78 40 00 0a ec ...`.

Cada orden es:

| Byte | Contenido |
|---|---|
| 0 | `1 W L L L L L L`: bit 7 a 1, bit 6 = escritura (1) o lectura (0), bits 5–0 = número de palabras **menos uno** |
| 1–4 | Dirección AHB de 32 bits, *big-endian* |
| 5… | Solo en escrituras: las palabras de datos, *big-endian* |

Así, `0x80` lee una palabra, `0x87` lee ocho, `0xC0` escribe una y `0xCF` escribe dieciséis (en la captura, GRMON la usa para poner a cero bloques de memoria). Las lecturas devuelven `4·(L+1)` bytes y las escrituras no devuelven nada. Al abrir la conexión se envían dos `0x55` para que la UART detecte la velocidad.

## Reproducirlo desde código

Con eso escribí una clase C++ mínima que construye las órdenes:

```cpp
unsigned int UartCommand::build()
{
    // Cabecera: 0xC0 | n para escritura, 0x80 | n para lectura
    char header = (this->Write) ? (0xC0 | this->Length) : (0x80 | this->Length);
    this->cmd.push_back(header);

    // Dirección, byte más significativo primero
    char* addr = static_cast<char*>(static_cast<void*>(&this->Addr));
    this->cmd.push_back(addr[3]);
    this->cmd.push_back(addr[2]);
    this->cmd.push_back(addr[1]);
    this->cmd.push_back(addr[0]);

    // Datos, también big-endian
    for (auto& word : this->data) {
        char* b = static_cast<char*>(static_cast<void*>(&word));
        this->cmd.push_back(b[3]);
        this->cmd.push_back(b[2]);
        this->cmd.push_back(b[1]);
        this->cmd.push_back(b[0]);
    }
    return this->Length;
}
```

Si lo rehiciera hoy:

- El campo de longitud es **palabras − 1**: hay que guardar `data.size() - 1` en esos 6 bits, y limitar cada orden a 64 palabras.
- El orden de bytes no debería depender de reinterpretar la memoria del host; mejor desplazamientos (`(addr >> 24) & 0xFF`…), que funcionan igual en cualquier arquitectura.
- Para lecturas hay que esperar exactamente `4·(L+1)` bytes con un *timeout*, porque la placa no envía nada si la dirección no existe en el bus.

## Para qué sirve

Conocer el protocolo permite cargar datos o leer registros de una placa LEON desde un script de banco de pruebas, sin licencia de GRMON y sin interacción manual. Y la técnica de socat + `tee` sirve para espiar cualquier protocolo serie entre un programa y su dispositivo.
