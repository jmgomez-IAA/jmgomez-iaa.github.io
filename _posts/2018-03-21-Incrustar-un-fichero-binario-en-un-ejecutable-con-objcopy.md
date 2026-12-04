---
title: "Incrustar un fichero binario en un ejecutable con objcopy"
date: 2018-03-21
categories:
  - blog
tags:
  - gaisler
  - gcc
  - binutils
  - sparc
  - leon3
excerpt: "En un sistema embebido sin sistema de ficheros a veces hay que llevar datos dentro del propio programa: una tabla de calibración, una imagen de PROM para cargar en otro dispositivo, un fichero de prueba. Convertirlo a mano en un array de C…"
---

> Escrito en 2026 a partir de mis notas de 2018. Los ejemplos usan el compilador `sparc-elf` de BCC, pero la técnica es la misma con cualquier `objcopy` de GNU binutils.

En un sistema embebido sin sistema de ficheros a veces hay que llevar datos dentro del propio programa: una tabla de calibración, una imagen de PROM para cargar en otro dispositivo, un fichero de prueba. Convertirlo a mano en un array de C funciona, pero es incómodo de mantener. `objcopy` puede convertir **cualquier fichero** directamente en un objeto enlazable.

## El fichero de datos como objeto

```shell
sparc-elf-objcopy -B sparc -I binary -O elf32-sparc prom_data.bin prom_data.o
```

- `-I binary`: el fichero de entrada no tiene formato; se toma byte a byte.
- `-O elf32-sparc` y `-B sparc`: el objeto de salida tiene que ser del mismo formato y arquitectura que el resto del programa, o el enlazador lo rechazará.

El objeto resultante contiene los datos en la sección `.data` y define tres símbolos, cuyo nombre se forma a partir del nombre del fichero (con los puntos y barras cambiados por `_`):

```shell
$ sparc-elf-nm prom_data.o
000000d8 D _binary_prom_data_bin_end
000000d8 A _binary_prom_data_bin_size
00000000 D _binary_prom_data_bin_start
```

## Usarlo desde C

```c
#include <stdio.h>
#include <stddef.h>

extern char _binary_prom_data_bin_start;
extern char _binary_prom_data_bin_size;

const char*  data = &_binary_prom_data_bin_start;
const size_t size = (size_t)((void*) &_binary_prom_data_bin_size);

int main(void)
{
    printf("FileSize 0x%x\n", (unsigned) size);
    for (size_t i = 0; i < size; ++i)
        printf("0x%02x\n", (unsigned char) data[i]);
    return 0;
}
```

El detalle curioso está en `_size`: es un símbolo **absoluto** (la `A` de `nm`), su *valor* es el tamaño, no una dirección donde esté guardado. Por eso se toma su dirección y se convierte a entero, en lugar de leerlo.

Una forma más robusta, que no depende de ese truco, es usar los símbolos de inicio y fin:

```c
extern const unsigned char _binary_prom_data_bin_start[];
extern const unsigned char _binary_prom_data_bin_end[];

size_t size = _binary_prom_data_bin_end - _binary_prom_data_bin_start;
```

## Compilar y enlazar

```shell
sparc-elf-gcc -c example.c -o example.o
sparc-elf-gcc -o example.elf example.o prom_data.o
```

Y en un Makefile, una regla genérica evita repetirlo para cada fichero:

```make
%.o: %.bin
	$(OBJCOPY) -B sparc -I binary -O elf32-sparc $< $@
```

## Notas

- Los datos acaban en `.data`, que en un sistema con PROM se copia a RAM al arrancar. Si son grandes y solo de lectura, conviene moverlos a `.rodata` para que se queden en PROM: `--rename-section .data=.rodata,alloc,load,readonly,data,contents`.
- Con GCC moderno hay alternativas: la directiva de ensamblador `.incbin` y, desde C23, `#embed`. `objcopy` sigue siendo útil porque no necesita tocar el código fuente ni depender de la versión del compilador.
