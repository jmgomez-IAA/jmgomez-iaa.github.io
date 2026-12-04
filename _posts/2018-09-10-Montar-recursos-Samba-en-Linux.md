---
title: "Descubrir y montar recursos Samba en Linux"
date: 2018-09-10
categories:
  - blog
tags:
  - sysadmin
  - network
  - tools
excerpt: "Cómo listar las carpetas que comparte una máquina por SMB con nmap y montarlas en Linux con mount.cifs."
---

**Entrada de 2018.** Las versiones de las herramientas y algunos pasos pueden haber cambiado desde entonces.
{: .notice--warning}

*Notas recuperadas de mi antigua web personal.*

## Ver qué comparte una máquina

El script `smb-enum-shares` de nmap lista los recursos compartidos de un equipo por SMB:

```bash
nmap -sU -sS --script smb-enum-shares.nse -p U:137,T:139 <ip_del_servidor>
```

## Montar un recurso

Según la [wiki de Arch Linux](https://wiki.archlinux.org/title/Samba#Manual_mounting), con el paquete de utilidades CIFS instalado (`cifs-utils`):

```bash
sudo mkdir /mnt/mountpoint
sudo mount -t cifs //SERVIDOR/recurso /mnt/mountpoint \
  -o username=usuario,workgroup=grupo,iocharset=utf8,uid=usuario,gid=grupo
```

Si no se indica `password=`, `mount.cifs` la pide por consola. Es mejor que escribirla en la línea de órdenes, donde queda en el historial; para montajes habituales se puede usar un fichero de credenciales con permisos restringidos (`credentials=/ruta/al/fichero`).

Para mantener una carpeta local sincronizada con un recurso Samba en un solo sentido, me sirvió [esta entrada de Philipp Klaus](https://blog.philippklaus.de/2014/10/connecting-to-samba-shares-on-linux-one-way-sync).
