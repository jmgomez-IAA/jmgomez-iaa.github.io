---
title: "pyGRMON: configurar el router GR718B desde Python por su UART"
date: 2020-02-27
categories:
  - blog
tags:
  - gaisler
  - grmon
  - gr718b
  - spacewire
  - uart
  - python
excerpt: "En 2016 espié con socat lo que GRMON envía por la AHB Debug UART de una LEON3 y vi que el protocolo es muy sencillo. En 2020, preparando las pruebas del router SpaceWire GR718B de Cobham Gaisler, me hizo falta justo eso: el GR718B tiene…"
---

> Escrito en 2026 a partir de mi repositorio *pyGRMON* de febrero de 2020, que ya he retirado. Era un puñado de scripts de banco de pruebas; aquí queda lo que tenía de interesante.

En 2016 [espié con socat lo que GRMON envía por la AHB Debug UART](/blog/Espiando-la-AHB-UART-de-GRMON-con-socat/) de una LEON3 y vi que el protocolo es muy sencillo. En 2020, preparando las pruebas del router SpaceWire **GR718B** de Cobham Gaisler, me hizo falta justo eso: el GR718B tiene una UART con el mismo tipo de maestro AHB, y desde ella se accede a todos sus registros de configuración. En vez de lanzar GRMON a mano para cada prueba, escribí unos scripts de Python que hablan directamente con esa UART.

## El protocolo, en dos líneas

Es el de la entrada de 2016:

- Al abrir el puerto (115200 8N1) se envía `0x55` para que la UART ajuste la velocidad.
- Cada orden es un byte de control (`0x80 | n` para leer, `0xC0 | n` para escribir, con `n` = palabras − 1), la dirección AHB de 32 bits y, si es escritura, los datos. Todo *big-endian*.

Por ejemplo, para leer el registro de versión del router (`RTR.VER`, en `0xFFF20A08`):

```python
import serial, time

ser = serial.Serial('/dev/ttyUSB1', 115200)   # 8N1 por defecto
ser.write(b'\x55')                            # sincronizar la velocidad
time.sleep(2)

ser.write(b'\x80\xFF\xF2\x0A\x08')            # leer 1 palabra en 0xFFF20A08
print(ser.read(4).hex())                      # '0103000X'
```

La respuesta se lee campo a campo: versión mayor `0x01`, menor `0x03`, parche `0x00` y, en los 4 bits bajos, el número de instancia, que se fija con pines GPIO.

## Los scripts

El repositorio tenía tres tipos de cosas:

- **Pruebas sueltas** con las órdenes escritas a mano en bytes: leer la versión, habilitar un puerto SpaceWire, leer el estado de los puertos y configurar el **puerto SIST** del GR718B, un generador y comprobador de paquetes integrado (dirección, semilla, longitud, registros de error y contadores).
- **Una secuencia completa**, `grmon_sist_to_spw1.py`: resetear el SIST y el router, habilitar el puerto SpaceWire 1 y enviar un paquete de prueba desde el SIST hacia ese puerto. Cada paso llevaba al lado, como comentario, la orden de GRMON equivalente (`wmem 0xfff20a00 0x9002c183`…).
- **Un intérprete de scripts de GRMON**, `interpret_grmon_batch.py`. Era lo más útil: lee un fichero con órdenes `wmem` y `mem` (las mismas que se escriben en GRMON o en sus scripts TCL), las traduce a bytes y las envía por la UART:

```python
def parse_cmd(line):
    if line.startswith('#'):
        return
    if line.startswith('wmem'):
        _, addr, val = line.split()
        ser.write(b'\xC0' + bytes.fromhex(addr[2:]) + bytes.fromhex(val[2:]))
    elif line.startswith('mem'):
        _, addr = line.split()
        ser.write(b'\x80' + bytes.fromhex(addr[2:]))
        print(addr, ser.read(4).hex())
```

```shell
python3 interpret_grmon_batch.py -i /dev/ttyUSB1 -s test_file.tcl
```

Así, una secuencia de configuración probada a mano en GRMON se podía repetir en el banco de pruebas sin GRMON, sin licencia y sin teclear nada. Completaba el conjunto un pequeño *logger* que mostraba en hexadecimal todo lo que llegaba por otro puerto serie, y los diagramas de secuencia de cada prueba en PlantUML.

## Lo que no hacía

Era una herramienta de banco, no un GRMON:

- `mem` en GRMON lee varias palabras; mi intérprete leía solo una.
- No había *timeout* ni comprobación de errores: si la dirección no existía, el script se quedaba esperando.
- Las esperas entre órdenes eran `sleep` fijos (10 ms entre órdenes, 100 ms tras la sincronización), ajustados a ojo.
- Solo entendía `wmem` y `mem`; nada de cargar programas, *breakpoints* ni información del bus *plug & play*.

Como scripts tienen poco recorrido, pero la idea de fondo sigue en pie: una versión libre de lo esencial de GRMON (leer y escribir memoria, escanear el *plug & play* de GRLIB, cargar un ELF) sobre esta UART es un proyecto pendiente.
