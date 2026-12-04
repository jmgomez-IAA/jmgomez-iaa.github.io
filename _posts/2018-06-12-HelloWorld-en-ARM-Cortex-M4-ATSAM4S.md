---
title: "Introducción a ARM Cortex-M4 (ATSAM4S) II: el primer programa"
date: 2018-06-12
categories:
  - blog
tags:
  - arm
  - cortex-m4
  - atsam4s
  - gcc
  - bare-metal
  - edbg
excerpt: "En esta segunda entrada de la serie vamos a compilar nuestro primer programa y grabarlo en la placa."
---

> Entrada de junio de 2018, recuperada de mi primer blog. He corregido el formato y un par de órdenes, y traducido algunos párrafos.

En esta segunda entrada de la [serie](/blog/Introduccion-ARM-Cortex-M4-ATSAM4S/) vamos a compilar nuestro primer programa y grabarlo en la placa.

# Hello Arm World!!!

Por lo general, el primer programa suele ser un *Hello World!!!*. En el caso de los sistemas empotrados no disponemos de una pantalla donde mostrar este mensajito, así que vamos a empezar con un programa que se queda en un bucle infinito.

Nos preparamos nuestro directorio habitual de trabajo:

```shell
mkdir -p ex0/src/system/start/ ex0/bin
cd ex0
touch Makefile
touch src/system/start/ex0.cpp
```

## El código fuente

Editamos `ex0.cpp` con nuestro editor favorito:

```cpp
extern "C"
void exit(int v)
{
    while (true) {}
}

int main(int argc, const char** argv)
{
    static_cast<void>(argc);
    static_cast<void>(argv);

    while (true) {};
    return 0;
}
```

## Compilando

Compilamos el código fuente y generamos el código objeto:

```shell
arm-none-eabi-g++ -mcpu=cortex-m4 -mthumb -O2 -std=c++11 -I. -c src/system/start/ex0.cpp -o bin/ex0.o
```

Para enlazar hace falta un *linker script*, que dice en qué direcciones va cada sección de código y datos y define algunos símbolos que pueden necesitar los fuentes. Siguiendo nuestra política de hechos consumados, y el clásico "ya lo arreglaré si falla", vamos a lanzar el enlazador a ver qué ocurre, usando el *linker script* por defecto, la stdlib y todo lo que traiga por defecto:

```shell
arm-none-eabi-g++ -mcpu=cortex-m4 -mthumb bin/ex0.o -o bin/ex0.elf
```

Esto parece un **Win!!!**

Bueno, dado que todo ha ido tan tremendamente bien, vamos a emplear unos minutos en analizar nuestro *Hello World*. En primer lugar miramos la ocupación:

```shell
$ arm-none-eabi-size bin/ex0.elf
   text    data     bss     dec     hex filename
    520      12      28     560     230 bin/ex0.elf
```

Si miramos el datasheet del SAM4S, veremos que el SAM4SD32 dispone de 2 × 1024 KB de memoria flash y 160 KB de SRAM. Sintámonos orgullosos de estar dentro de los límites. __Bueno, nuestro programa no hace nada, tampoco es para estar orgullosos.__

`arm-none-eabi-nm` nos dice los nombres de los símbolos dentro de nuestro ejecutable:

```shell
$ arm-none-eabi-nm bin/ex0.elf
00018230 B __bss_end__
00018230 B _bss_end__
00018214 B __bss_start
00018214 B __bss_start__
00018214 b completed.6485
00018210 D __data_start
00008010 t deregister_tm_clones
...
```

## El código de arranque

Otra parte fundamental del programa es el código de arranque. No basta con ensamblar un puñado de instrucciones y lanzarlas a la memoria del procesador esperando que todo funcione. No, chicos, esto es el __Bare Metal World!!!__

Toda aplicación debe incluir un código de arranque, generalmente escrito en ensamblador, que se encargue de inicializar el hardware:

- Escribir la tabla de interrupciones en la zona de memoria reservada para ella.
- Establecer el puntero de pila para cada modo de ejecución.
- Poner a 0 la sección `.bss`.
- Llamar a los constructores de los objetos globales (`static`).
- Llamar a la función `main`.

Si no hemos excluido la biblioteca estándar, puede que el compilador ya haya metido parte de ese código por nosotros. Para comprobarlo, desensamblamos el ejecutable:

```shell
arm-none-eabi-objdump -D -S bin/ex0.elf > ex0.list
```

¿Y todo este código? Si yo solo había puesto `while (true) {}`...

## El linker script

El *linker script* por defecto no sabe nada de nuestro micro: fijaos en las direcciones de `nm`, que empiezan en `0x8000`, mientras que la flash del SAM4S empieza en `0x00400000` y la SRAM en `0x20000000`. Así que el programa enlaza, pero no arrancaría en la placa. Para eso hace falta un *linker script* propio con el mapa de memoria del SAM4S y el código de arranque con la tabla de vectores. Las opciones de compilación para ARM están en el [manual de GCC](https://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html).

## Escribir la flash

Primero, ¿cómo se graba un Cortex-M? SWD y JTAG son interfaces hardware entre el depurador y el chip, y permiten leer y escribir cualquier dirección del mapa de memoria a través del núcleo ARM. Pero la flash **no es parte del núcleo**: la controla un periférico propio de cada fabricante. Por eso el programa del PC (OpenOCD, edbg…) tiene que conocer cada chip para manejar los registros de ese controlador de flash como si fueran memoria.

Al conectar la placa, `dmesg` nos dice qué depurador lleva:

```
usb 1-5: New USB device found, idVendor=03eb, idProduct=2111
usb 1-5: Product: EDBG CMSIS-DAP
usb 1-5: Manufacturer: Atmel Corp.
```

En la [documentación de Microchip](https://www.microchip.com/webdoc/protocoldocs/ch01s02.html) vemos que el PID `0x2111` corresponde a un EDBG:

| Herramienta | USB PID | Soporta | Notas |
|---|---|---|---|
| EDBG | 0x2111 | Solo el micro de Atmel montado en esa placa; el puerto COM virtual y el Data Gateway Interface varían según el kit | El de las placas Xplained Pro |

Ahora ya sabemos qué hardware tenemos. ¿Cómo lo programamos? Hay tela de documentación, pero parece que la mejor solución es [edbg](https://github.com/ataradov/edbg), una herramienta de línea de órdenes para los depuradores CMSIS-DAP de Atmel:

```shell
sudo yum install systemd-devel
git clone https://github.com/ataradov/edbg
cd edbg
make all

edbg -b -t list        # muestra los micros soportados
```

edbg graba binarios planos, así que convertimos el ELF y lo grabamos:

```shell
arm-none-eabi-objcopy -O binary bin/ex0.elf bin/ex0.bin
sudo edbg -bpv -t atmel_cm4 -f bin/ex0.bin
```

```
Debugger: ATMEL EDBG CMSIS-DAP ... 01.1A.00FB (S)
Clock frequency: 16.0 MHz
Target: SAM4SD32C (Rev A)
Programming............................................ done.
Verification........................................... done.
```

¡Y listo! La grabación y la verificación funcionan. Que el programa arranque de verdad ya depende del *linker script* y del código de arranque del apartado anterior.
