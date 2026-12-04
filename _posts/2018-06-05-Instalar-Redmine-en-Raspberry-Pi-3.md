---
title: "Instalar Redmine en una Raspberry Pi 3"
date: 2018-06-05
categories:
  - blog
tags:
  - redmine
  - raspberrypi
  - sysadmin
excerpt: "Instalación de Redmine con MariaDB, Apache y Passenger en una Raspberry Pi 3 con Raspbian, y primeros pasos en la aplicación."
---

**Entrada de 2018.** Las versiones de las herramientas y algunos pasos pueden haber cambiado desde entonces.
{: .notice--warning}

*Recuperada de mi antigua web personal. Hoy montaría Redmine en contenedores, como cuento en [Configurar Redmine con podman en Fedora](/blog/DevOps-Configurar-Redmine-con-podman-en-fedora/).*

[Redmine](https://www.redmine.org) es una aplicación web de gestión de proyectos: seguimiento de incidencias, calendario, diagramas de Gantt, wiki, foro, visor del repositorio de control de versiones, flujos de trabajo por roles e integración con el correo. Está escrita en Ruby on Rails y es software libre (GPLv2).

En esta entrada la instalo en una Raspberry Pi 3 con Raspbian 9, usando los paquetes de la distribución (Redmine 3.3), MariaDB como base de datos y Apache con Passenger como servidor web.

## Instalación

```bash
~]$ sudo apt-get install apache2 mysql-server
~]$ sudo apt-get install redmine redmine-mysql
...
Setting up ruby-rails (2:4.2.7.1-1) ...
Setting up redmine (3.3.1-4) ...
```

El instalador pregunta si queremos configurar la base de datos a mano o dejar que lo haga él; elegimos la configuración automática. Cuando pide el tipo de base de datos, seleccionamos MySQL y le damos una contraseña para el usuario de Redmine.

Después instalamos el módulo Passenger para Apache:

```bash
~]$ sudo apt-get install libapache2-mod-passenger
```

## Comprobar la base de datos

Primero comprobamos que se han creado el usuario y la base de datos con sus tablas. Es probable que no conozcamos la contraseña de root de MariaDB, así que entramos con `sudo`:

```text
~]$ sudo mysql --user=root
MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| redmine_default    |
+--------------------+

MariaDB [(none)]> select User from mysql.user;
+------------------+
| User             |
+------------------+
| redmine/instance |
| root             |
+------------------+

MariaDB [(none)]> show tables from redmine_default;
+-------------------------------------+
| Tables_in_redmine_default           |
+-------------------------------------+
| attachments                         |
| auth_sources                        |
| boards                              |
...
| wikis                               |
| workflows                           |
+-------------------------------------+
55 rows in set (0.00 sec)
```

La instalación ha creado la base de datos `redmine_default`, el usuario `redmine/instance` y las tablas que usa Redmine. Las credenciales de acceso quedan en `/usr/share/redmine/config/database.yml`:

```yaml
production:
  adapter: mysql2
  database: redmine_default
  host: localhost
  port: 3306
  username: redmine/instance
  password: ********
  encoding: utf8
```

## Probar con el servidor de desarrollo

Antes de integrarlo con Apache, podemos comprobar que la aplicación arranca con WEBrick, el servidor de pruebas de Rails. Desde `/usr/share/redmine`:

```bash
~]$ sudo gem install bundler
~]$ sudo bundle exec ruby bin/rails server -b <ip_del_equipo> -e production
=> Booting WEBrick
=> Rails 4.2.7.1 application starting in production on http://<ip_del_equipo>:3000
[2018-06-05 15:02:56] INFO  WEBrick 1.3.1
[2018-06-05 15:02:56] INFO  ruby 2.3.3 (2016-11-21) [arm-linux-gnueabihf]
```

Con el servidor en marcha, abrimos `http://<ip_del_equipo>:3000` en el navegador y debería aparecer la portada de Redmine. Con `Ctrl+C` lo paramos y seguimos.

Si instalamos Redmine desde las fuentes en lugar de con el paquete, antes habría que instalar las gemas, generar el token secreto y preparar la base de datos:

```bash
bundle install --without development test
bundle exec rake generate_secret_token
RAILS_ENV=production bundle exec rake db:migrate
RAILS_ENV=production bundle exec rake redmine:load_default_data
```

## Publicarlo con Apache

Apache se ejecuta como `www-data`, así que le damos permisos sobre los directorios que Redmine necesita escribir:

```bash
cd /usr/share/redmine
sudo chown -R www-data files log tmp public/plugin_assets
sudo chmod -R 755 files log tmp public/plugin_assets
sudo chown www-data:www-data Gemfile.lock
```

Enlazamos la parte pública de Redmine en el directorio web y creamos un sitio para él:

```bash
~]$ sudo ln -s /usr/share/redmine/public /var/www/html/redmine
~]$ sudo chown -R www-data:www-data /var/www/html/redmine
~]$ sudo nano /etc/apache2/sites-available/redmine.conf
~]$ sudo a2dissite 000-default.conf
~]$ sudo a2ensite redmine
```

Para evitar errores de permisos, Passenger también debe ejecutarse como `www-data`. Lo indicamos en `/etc/apache2/mods-available/passenger.conf`:

```apache
<IfModule mod_passenger.c>
  PassengerRoot /usr/lib/ruby/vendor_ruby/phusion_passenger/locations.ini
  PassengerDefaultRuby /usr/bin/ruby
  PassengerUser www-data
</IfModule>
```

Recargamos Apache y comprobamos que Passenger está en marcha:

```text
~]$ sudo systemctl reload apache2
~]$ systemctl status apache2
● apache2.service - The Apache HTTP Server
   Active: active (running) since Tue 2018-06-05 15:23:41 UTC; 6s ago
   CGroup: /system.slice/apache2.service
           ├─19890 /usr/sbin/apache2 -k start
           ├─19892 Passenger watchdog
           ├─19899 Passenger core
           └─19913 Passenger ust-router
```

Redmine queda accesible en `http://<ip_del_equipo>/redmine`.

## Primeros pasos

Las credenciales por defecto son usuario `admin` y contraseña `admin`; lo primero que pide la aplicación al entrar es cambiar esa contraseña.

En la barra superior están las pestañas *Inicio*, *Mi página*, *Proyectos* y *Administración*. Desde *Administración → Usuarios → Nuevo usuario* creamos una cuenta personal para no trabajar con la de administrador en el día a día.
