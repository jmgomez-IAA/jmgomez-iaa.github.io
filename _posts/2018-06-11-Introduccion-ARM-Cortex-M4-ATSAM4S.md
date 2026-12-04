---
title: "Introducción a ARM Cortex-M4 (ATSAM4S) I: los compiladores"
date: 2018-06-11
categories:
  - blog
tags:
  - arm
  - cortex-m4
  - atsam4s
  - gcc
  - bare-metal
excerpt: "Esta serie es una introducción a los microcontroladores ATSAM4S de Microchip (antes Atmel), con núcleo ARM Cortex-M4, para empezar a programarlos sin usar ASF (Advanced Software Framework), solo con el compilador y las herramientas de GNU."
---

> Entrada de junio de 2018, recuperada de mi primer blog. He corregido el formato y traducido algunos párrafos; las versiones de las herramientas son las de entonces.

Esta serie es una introducción a los microcontroladores ATSAM4S de Microchip (antes Atmel), con núcleo ARM Cortex-M4, para empezar a programarlos **sin usar ASF** (Advanced Software Framework), solo con el compilador y las herramientas de GNU.

# Compiladores

En general existen dos familias de compiladores GNU para ARM, que se diferencian por su campo de aplicación:

1. [GNU Toolchain for Embedded Processors](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm) (`arm-none-eabi`)
   - Desarrollo *bare-metal*.
   - Para las familias Cortex-R y Cortex-M.
   - GCC, binutils, GDB y newlib.
   - Distribuido gratuitamente por Arm, con soporte de la comunidad.

2. [GNU Toolchain for Cortex-A de Linaro](https://www.linaro.org/downloads/) (`arm-linux-gnueabi`)
   - Desarrollo de aplicaciones y del kernel de Linux.
   - Para la familia Cortex-A.
   - Actualizaciones mensuales de QEMU, GDB y varias versiones de GCC.
   - Distribuido gratuitamente por Linaro, con soporte de la comunidad.

No debemos emplear el compilador *bare-metal* para construir aplicaciones GNU/Linux, porque los ejecutables no funcionarán en otro sitio que no sea *bare-metal*. Tampoco debemos emplear el de Linaro para Cortex-A para hacer aplicaciones *bare-metal*.

# Instalar el compilador

Por ahora vamos a centrar nuestro trabajo en el mundo *bare-metal*, así que necesitamos la GNU Toolchain for Embedded Processors. Por comodidad usaremos compiladores ya construidos, y hay varias opciones.

## GNU MCU Eclipse ARM Embedded GCC

El proyecto [GNU MCU Eclipse](https://gnu-mcu-eclipse.github.io/toolchain/arm/install/) (hoy *xPack*) distribuye el compilador para GNU/Linux como un `.tgz`. Aunque está construido en CentOS, funciona en la mayoría de distribuciones; hay que elegir el fichero de 64 o de 32 bits según la máquina.

Basta con descomprimirlo en `${HOME}/opt` (es la ruta en la que los plug-ins de Eclipse lo buscan automáticamente) y quitarle los permisos de escritura para no modificarlo por accidente:

```shell
mkdir -p "${HOME}"/opt
cd "${HOME}"/opt
tar xf ~/Downloads/gnu-mcu-eclipse-arm-none-eabi-gcc-7.2.1-1.1-20180401-0515-centos64.tgz
chmod -R -w "${HOME}"/opt/gnu-mcu-eclipse/arm-none-eabi-gcc/7.2.1-1.1-20180401-0515
```

Comprobamos que funciona:

```shell
$ "${HOME}"/opt/gnu-mcu-eclipse/arm-none-eabi-gcc/7.2.1-1.1-20180401-0515/bin/arm-none-eabi-gcc --version
arm-none-eabi-gcc (GNU MCU Eclipse ARM Embedded GCC, 64-bit)
```

E incluimos el compilador en el `PATH`:

```shell
export PATH=${PATH}:${HOME}/opt/gnu-mcu-eclipse/arm-none-eabi-gcc/7.2.1-1.1-20180401-0515/bin
```

## GNU ARM Embedded Toolchain

La distribución oficial de Arm. Podemos descargar una versión precompilada o construirla a partir del código fuente desde la [página de descargas](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads):

```shell
tar xjf gcc-arm-none-eabi-7-2017-q4-major-linux.tar.bz2
```

## GNU ARM Embedded Toolchain de Microchip

No deja de ser una versión de la de GNU, empaquetada por Microchip junto con sus herramientas para AVR y ARM ([AVR and ARM toolchains](http://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-%28c-compilers%29)).

En la [siguiente entrada](/blog/HelloWorld-en-ARM-Cortex-M4-ATSAM4S/) compilamos y grabamos el primer programa.
