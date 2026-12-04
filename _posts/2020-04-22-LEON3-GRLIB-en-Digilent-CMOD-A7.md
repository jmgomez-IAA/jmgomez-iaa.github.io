---
title: "Un LEON3 en una Digilent CMOD A7: GRLIB en una FPGA de bolsillo"
date: 2020-04-22
categories:
  - blog
tags:
  - gaisler
  - leon3
  - grlib
  - grmon
  - fpga
  - vivado
excerpt: "En abril de 2020 quería un LEON3 para trabajar en casa sin depender de una placa de desarrollo grande. La Digilent CMOD A7-35T es una FPGA Artix-7 (XC7A35T) del tamaño de un chip DIP de 48 patillas, con USB, 512 KB de SRAM y una flash SPI.…"
---

> Escrito en 2026 a partir del README del proyecto y de mis notas de abril de 2020. Las versiones (GRLIB 2019.4, Vivado 2019.2, GRMON 3.2.2) son las de entonces. Si recupero más material del proyecto, ampliaré la entrada.

En abril de 2020 quería un LEON3 para trabajar en casa sin depender de una placa de desarrollo grande. La **Digilent CMOD A7-35T** es una FPGA Artix-7 (XC7A35T) del tamaño de un chip DIP de 48 patillas, con USB, 512 KB de SRAM y una flash SPI. Cabe un sistema LEON3 completo y se programa y depura con el mismo cable USB.

El objetivo: tener un SoC LEON3 de GRLIB funcionando en la placa y poder conectarme a él con GRMON.

## Lo necesario

- **GRLIB GPL** (`grlib-gpl-2019.4-b4246`): la biblioteca de IP cores de Gaisler con la que se construyen los SoC LEON.
- **[cajt/cmod-a7-35t_leon3](https://github.com/cajt/cmod-a7-35t_leon3)**: el soporte de la CMOD A7 para GRLIB (definición de placa y diseño de ejemplo), hecho por otra persona sobre GRLIB 2019.2.
- **Vivado 2019.2** (la edición gratuita soporta la XC7A35T). Lo instalé en Arch Linux siguiendo [esta entrada](/blog/Vivado-2019.2-archlinux/).
- **GRMON3 en versión de evaluación** (`grmon-eval-64-3.2.2`), el monitor de depuración de Gaisler. Instalación en [esta otra entrada](/blog/grmon3-eval-archlinux/).

## Procedimiento

El soporte de la placa se añade a la estructura de GRLIB: su carpeta `boards/digilent-cmoda7-xc7a35t` va a `boards/` y la del diseño a `designs/`. Como el port estaba hecho sobre GRLIB 2019.2 y yo usé la 2019.4, este paso es también la prueba de que el diseño sigue sintetizando con una versión más nueva.

Con Vivado en el `PATH`:

```shell
tar xf grlib-gpl-2019.4-b4246.tar.gz
# copiar boards/ y designs/ del repositorio de la CMOD A7 dentro de grlib-gpl-2019.4-b4246/
cd grlib-gpl-2019.4-b4246/designs/leon3-digilent-cmoda7-xc7a35t/
make vivado                  # síntesis, implementación y bitstream
make vivado-prog-fpga        # cargar el bitstream en la FPGA
```

El diseño de ejemplo también sabe grabar la flash (`make vivado-prog-flash`) con el bitstream y un programa *hello world* empaquetado con `mkprom2`, para que la placa arranque sola.

## La prueba: GRMON

La CMOD A7 lleva un FT2232H, que da dos puertos serie por el mismo USB: el primero es el JTAG con el que Vivado programa la FPGA y **el segundo es la UART de depuración (AHBUART)** del LEON3. En mi equipo aparecía como `/dev/ttyUSB1`:

```shell
grmon -u -uart /dev/ttyUSB1 -baud 230400
```

```
GRLIB build version: 4246
Detected frequency:  74.0 MHz

Component                            Vendor
LEON3 SPARC V8 Processor             Cobham Gaisler
AHB Debug UART                       Cobham Gaisler
AHB/APB Bridge                       Cobham Gaisler
LEON3 Debug Support Unit             Cobham Gaisler
LEON2 Memory Controller              European Space Agency
SPI Memory Controller                Cobham Gaisler
Generic UART                         Cobham Gaisler
Multi-processor Interrupt Ctrl.      Cobham Gaisler
Modular Timer Unit                   Cobham Gaisler
```

Y con `info sys`, los detalles del sistema:

| Componente | Lo que dice GRMON |
|---|---|
| LEON3 | 8 ventanas de registros, multiplicación y división V8, caché de instrucciones 2 × 8 KB y de datos 2 × 4 KB |
| Memoria | SRAM de 8 bits, 512 KB en `0x40000000`, a través del controlador de memoria LEON2 |
| Flash SPI | Mapeada en `0x00000000`–`0x00400000` (4 MB), lectura rápida con el comando `0x0B` |
| Periféricos | UART de aplicación, controlador de interrupciones y timer de 32 bits |

El build `4246` confirma que el bitstream es el generado con GRLIB 2019.4.

## Detalles de la placa a tener en cuenta

Del README del diseño original:

- El reset del sistema está en el botón **BTN0**.
- La SRAM es asíncrona con 8 ns de acceso, así que los estados de espera pueden ir al mínimo.
- La primera instrucción se lee de la flash SPI en el offset `0x220000`, compartida con el bitstream.
- Arrancar desde la flash SPI necesitaba un apaño: el generador de reset reinicia el sistema dos veces.
- La UART de aplicación sale por los pines PIO1 (RX) y PIO2 (TX).

## Por qué merece la pena

Con una placa pequeña y barata se tiene un LEON3 real, con la misma DSU, la misma AHBUART y las mismas herramientas (GRMON, BCC, RTEMS) que en una placa de vuelo, en algo que cabe en una protoboard. Para aprender GRLIB, probar software *bare-metal* o enseñar la arquitectura SPARC, es más que suficiente.
