---
title: "Cobertura de código de un software de vuelo en RTEMS 4.10 sobre LEON3"
date: 2013-12-16
categories:
  - blog
tags:
  - gaisler
  - rtems
  - leon3
  - sparc
  - gcov
  - testing
excerpt: "En software de vuelo no basta con que las pruebas pasen: hay que demostrar qué parte del código ejecutan. En 2013 necesitábamos medir la cobertura del software de un instrumento que corría sobre RTEMS 4.10 en un procesador LEON3. Probé dos…"
---

> Escrito en 2026 a partir de mis notas de diciembre de 2013. RTEMS 4.10, GCC 4.4.7 y TSIM son versiones antiguas; las herramientas de cobertura de RTEMS han cambiado desde entonces, pero las ideas siguen valiendo.

En software de vuelo no basta con que las pruebas pasen: hay que demostrar qué parte del código ejecutan. En 2013 necesitábamos medir la cobertura del software de un instrumento que corría sobre RTEMS 4.10 en un procesador LEON3. Probé dos caminos: **gcov** con el código instrumentado y **covoar**, la herramienta del proyecto RTEMS que mide cobertura sobre el binario sin modificarlo.

## Camino 1: gcov y lcov con un compilador cruzado

gcov funciona igual en un objetivo embebido que en un PC, con dos diferencias: hay que usar el **gcov del compilador cruzado** y los ficheros de datos se generan en la placa o en el simulador.

Se compila y enlaza con las opciones de gcov:

```make
CFLAGS  += -fprofile-arcs -ftest-coverage
LDFLAGS += -fprofile-arcs -lgcov
```

Cada objeto produce un `.gcno` (el grafo del programa) al compilar y, tras ejecutar las pruebas, un `.gcda` con los contadores. Con los dos en el mismo directorio, lcov genera el informe en HTML:

```shell
# poner los contadores a cero antes de una campaña
lcov --zerocounters --directory src/

# línea base: todo el código, aunque no se haya ejecutado
lcov --capture --initial --directory src/ \
     --output-file base.info --gcov-tool sparc-rtems4.10-gcov

# después de ejecutar las pruebas
lcov --capture --directory src/ \
     --output-file coverage.info --gcov-tool sparc-rtems4.10-gcov

genhtml --highlight --legend --output-directory out/ coverage.info
```

**El error más típico:** si lcov llama al gcov del sistema en lugar del cruzado, cada fichero termina con un *segmentation fault*:

```
Processing file: src/Manager/TC/TC_Manager.gcno
sh: line 1: 12161 Segmentation fault      gcov TC_Manager.c
```

La solución es pasar siempre `--gcov-tool sparc-rtems4.10-gcov`. Yo acabé cambiando el enlace `/usr/bin/gcov` para que apuntara al gcov de SPARC, y conviene apuntarse que se ha hecho, porque rompe gcov para el código nativo.

La pega de este método es que **el código medido no es el que vuela**: la instrumentación añade contadores, cambia tiempos y tamaños, y obliga a sacar los `.gcda` del objetivo.

## Camino 2: covoar, cobertura sin instrumentar

El proyecto RTEMS desarrolló sus propias herramientas (`rtems-testing/rtems-coverage`) para medir la cobertura del propio núcleo. En lugar de instrumentar, ejecutan el binario normal en un simulador que registra qué instrucciones se ejecutan (TSIM en el caso de LEON3), y luego **covoar** cruza esa traza con el desensamblado y los símbolos para decir qué instrucciones, ramas y funciones no se han ejecutado.

Los pasos:

1. **Lista de símbolos a analizar.** Un script recorre los objetos y extrae las funciones con `nm`:

   ```shell
   for obj in $(find . -name "*.o"); do
     sparc-rtems4.10-nm --format=sysv $obj | grep "FUNC|" | \
       cut -d'|' -f1 | sed -e 's/ *$//' -e "s,$, ${obj},"
   done > sfs.syms
   ```

2. **Configuración de covoar:**

   ```
   format              = TSIM
   target              = sparc-rtems4.10
   explanations        = rtems-coverage/Explanations.txt
   symbolsFile         = sfs.syms
   outputDirectory     = sfs-O2PD-20131216-1053
   coverageExtension   = ralf.cov
   gcnosFile           = sfs.gcnos
   executableExtension = exe
   projectName         = RTEMS 4.10
   ```

3. **Ejecutar las pruebas en TSIM** guardando la traza de cobertura de cada ejecutable, y después:

   ```shell
   covoar -v -C config init.exe
   ```

El fichero de *explanations* es lo más útil para una revisión: permite justificar por escrito el código que no se puede ejecutar en pruebas (rutas de error hardware, protecciones defensivas), y el informe lo muestra junto a cada hueco.

## El BSP también cuenta

Para que el análisis del núcleo tenga sentido, el BSP de LEON3 se compila con algunas opciones que el proyecto RTEMS recomendaba para cobertura:

- `NDEBUG=1`: sin *asserts*.
- `RTEMS_DO_NOT_INLINE_THREAD_ENABLE_DISPATCH=1` y `RTEMS_DO_NOT_INLINE_CORE_MUTEX_SEIZE=1`: sin *inlining* en esas rutas, que multiplicaba las ramas a cubrir.
- `RTEMS_DO_NOT_UNROLL_THREADQ_ENQUEUE_PRIORITY=1`: sin desenrollar ese bucle, que creaba varias secciones críticas.

```shell
./build_bsp sparc leon3      # script de rtems-testing; deja el BSP en b-leon3/
```

## Lo que aprendí

- La cobertura sobre binario (covoar) mide **el ejecutable real**, que es lo que interesa en vuelo. gcov es más cómodo para el día a día del desarrollador.
- Las optimizaciones del compilador cambian mucho el resultado: una misma línea de C puede generar ramas que no existen en el código fuente. Conviene fijar el nivel de optimización de las pruebas de cobertura y documentarlo (de ahí el `O2` en el nombre del directorio de salida).
- Merece la pena automatizar todo desde el principio: limpiar contadores, ejecutar, capturar y generar el informe con un solo script, y guardar cada informe con fecha.
