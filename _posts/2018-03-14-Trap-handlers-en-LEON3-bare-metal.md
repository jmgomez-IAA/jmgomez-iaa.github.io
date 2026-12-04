---
title: "Trap handlers en LEON3 bare-metal: por qué una función C no basta"
date: 2018-03-14
categories:
  - blog
tags:
  - gaisler
  - leon3
  - sparc
  - bcc
  - grmon
excerpt: "En un programa bare-metal (sin sistema operativo) sobre LEON3 quería capturar un trap concreto, la división entera por cero, y simplemente contar cuántas veces ocurría. Parece tan fácil como instalar una función C en la tabla de traps. No…"
---

> Escrito en 2026 a partir de mis notas sobre LEON3, recopiladas en marzo de 2018. El compilador era el antiguo `sparc-elf-gcc` 4.4.2 de BCC; con BCC2 los nombres de las funciones cambian, pero la arquitectura SPARC V8 es la misma.

En un programa *bare-metal* (sin sistema operativo) sobre LEON3 quería capturar un trap concreto, la división entera por cero, y simplemente contar cuántas veces ocurría. Parece tan fácil como instalar una función C en la tabla de traps. No lo es, y entender por qué obliga a mirar cómo funciona un trap en SPARC.

## Que GRMON no se pare en cada trap

Lo primero: por defecto la unidad de depuración (DSU) detiene el procesador en cuanto salta un trap de error, así que el manejador nunca llega a ejecutarse con GRMON conectado. Hay que arrancar GRMON con:

- `-nb`: no parar en los traps de error.
- `-swnb`: no parar en los traps software (`ta`).

## ¿Qué trae un "hello world"?

Antes de tocar nada, conviene ver qué enlaza la biblioteca de BCC. Un `printf("Hello world!\n")` ya incluye toda la gestión de traps:

```shell
sparc-elf-gcc -g -O2 -Wl,-M -qsvt hello.c -o hello &> hello.lst
sparc-elf-objdump -d -S hello > hello.dis
```

`-Wl,-M` imprime el mapa del enlazador: buscando, por ejemplo, `catch_interrupt.o` se ve qué fichero lo arrastra (la línea anterior) y de qué parte de `libleonbare.a` viene cada manejador. `-qsvt` selecciona el modo *single vector trapping* (SVT), con una tabla de traps compacta; `mkprom` tiene la opción equivalente al generar la imagen de arranque.

## El primer intento

```c
volatile int trap_counter = 0;

void default_trap_handler(void)
{
    trap_counter++;
}

int main(void)
{
    svtloleveltrapinstall(0x2a, default_trap_handler); // 0x2A = división por cero
    /* ... provocar una división entera por cero ... */
}
```

En GRMON, con un *breakpoint* en el manejador:

```
grlib> break default_trap_handler
grlib> run
breakpoint 1 default_trap_handler (0x40025f30)
grlib> step 100
40025f30 1b10015d sethi %hi(0x40057400), %o5
40025f34 c2036234 ld [%o5 + 0x234], %g1
40025f38 82006001 add %g1, 1, %g1
40025f3c 81c3e008 retl
40025f40 c2236234 st %g1, [%o5 + 0x234]
80808088 ffffbffe unknown opcode: 0xffffbffe
```

El contador se incrementa bien, pero después del `retl` el procesador salta a `0x80808088`, una dirección sin código, y se pierde.

## Por qué

Un manejador "de bajo nivel" se ejecuta **directamente desde la tabla de traps**, no como una llamada a función:

- Al entrar en un trap, SPARC rota la ventana de registros, desactiva los traps (`ET = 0`) y guarda el contador de programa en `%l1` y el siguiente en `%l2`.
- Una función C *leaf* compilada con optimización termina con `retl`, que salta a `%o7 + 8`. Pero aquí nadie ha hecho un `call`: `%o7` contiene lo que hubiera en esa ventana, y ese valor es basura.
- Para volver de un trap hay que usar `rett`, que restaura la ventana y vuelve a activar los traps.

Así que la función que se instala con las rutinas de bajo nivel tiene que estar escrita en ensamblador, o ser un pequeño envoltorio en ensamblador que llame a la función C y luego vuelva con `rett`:

```asm
    ! Envoltorio mínimo: llama al manejador C y vuelve saltando
    ! la instrucción que provocó el trap.
    .global div0_trap
div0_trap:
    ! %l1 = PC de la instrucción que causó el trap, %l2 = nPC
    ! (en un caso real hay que comprobar que hay ventana libre
    !  y salvar %g1-%g7 y %psr antes de llamar a código C)
    call  default_trap_handler
     nop
    jmp   %l2          ! continuar en la instrucción siguiente
     rett %l2 + 4
```

Para volver a ejecutar la instrucción que falló (por ejemplo, tras corregir la causa) se usa `jmp %l1; rett %l2`. Para la división por cero, hay que saltarla, como arriba.

## Lo que me llevo

- En SPARC, un trap no es una llamada a función. La pista era clara: el `retl` del final.
- Si solo se necesita reaccionar a interrupciones, BCC ofrece funciones de alto nivel (`catch_interrupt`) que ya incluyen el envoltorio y llaman a una función C normal. Las rutinas `*loleveltrapinstall` son para cuando se quiere el control total, y exigen ensamblador.
- La referencia imprescindible es el manual de la arquitectura SPARC V8, capítulo de traps, junto con el manual de BCC de Gaisler.
