---
title: "Recuperar un disco dañado con ddrescue"
date: 2018-08-05
categories:
  - blog
tags:
  - sysadmin
  - tools
excerpt: "Notas para sacar una imagen de un disco con sectores dañados con GNU ddrescue y montar después la partición desde la imagen."
---

**Entrada de 2018.** Las versiones de las herramientas y algunos pasos pueden haber cambiado desde entonces.
{: .notice--warning}

*Notas recuperadas de mi antigua web personal.*

Cuando un disco empieza a fallar, la regla es no trabajar sobre él: se saca una imagen completa a otro disco y todo lo demás (comprobar el sistema de ficheros, recuperar archivos) se hace sobre la imagen. Para eso uso [GNU ddrescue](https://www.gnu.org/software/ddrescue/), que copia primero las zonas legibles y vuelve después a las dañadas.

Buenas referencias: la [guía de recuperación de datos de Ubuntu](https://help.ubuntu.com/community/DataRecovery) y la antigua ForensicsWiki (hoy en [forensics.wiki](https://forensics.wiki/)).

## Sacar la imagen

```bash
sudo ddrescue -r 3 /dev/sda /media/usbdrive/image /media/usbdrive/logfile
```

- `-r 3` reintenta tres veces los sectores con errores.
- `logfile` (el *mapfile*) guarda qué zonas se han copiado ya. Si la copia se interrumpe, al relanzar el mismo comando continúa donde lo dejó.

Si la imagen ya existe y queremos rellenar solo lo que falta, se puede repetir con `-C` (*complete-only*), que no amplía la imagen más allá de lo ya registrado en el mapfile:

```bash
sudo ddrescue -r 3 -C /dev/sda /media/usbdrive/image /media/usbdrive/logfile
```

## Montar la partición desde la imagen

La imagen es del disco entero, así que para montar una partición hay que indicar dónde empieza. En los discos con MBR antiguos, la primera partición empieza en el sector 63; con sectores de 512 bytes, el desplazamiento es 63 × 512 = 32256 bytes:

```bash
sudo mount -t ntfs -o ro,loop,offset=32256 image /mnt
```

El desplazamiento real de cada partición se puede ver con `fdisk -l image` (sector de inicio × tamaño de sector). Montar en solo lectura (`ro`) evita modificar la imagen por accidente.
