# Indice

### 1. [Instalación Odoo V8](https://github.com/Leningsv/Odoo/wiki/Instalaci%C3%B3n-OdooV8)

### 2. [Herencia](https://github.com/Leningsv/Odoo/wiki/Herencia---Extendiendo-la-Funcionalidad-de-las-Aplicaciones-Existentes)

## Instalación Odoo V8

### Pasos

1. Descargar el instalar ubuntu http://mirror.espoch.edu.ec/ubuntu-releases/14.04.3/ubuntu-14.04.3-server-amd64.iso

2. Digite los siguientes comandos para actualizar la versión del Ubuntu.

 `sudo apt-get update`

 `sudo apt-get upgrade`

3. Comandos para la instalación del **Eclipse**

 `sudo apt-get install eclipse pgadmin3`

4. Comandos para la instalación del **Odoo**

 `sudo su`

 `mkdir /var/lib/odoo`

 `wget -O - https://nightly.odoo.com/odoo.key | apt-key add -`

 `echo "deb http://nightly.odoo.com/8.0/nightly/deb/ ./" >> /etc/apt/sources.list`

 `apt-get update`

 `apt-get install odoo`

 `apt-get install -f`

## Bibliografia

Implementación del Odoo con Eclipse y Templates
Instalar y configurar Eclipse para trabajar con OpenERP
http://angelmoya.es/blog/openerp/instalar-y-configurar-eclipse-para-trabajar-con-openerp/

Curso-Taller Odoo v8.0
https://github.com/idu-bogota/curso-taller-openerp

Libro Odoo(Openerp)
https://doc.odoo.com/es/book/


Documentación Odoo V8
https://www.odoo.com/documentation/8.0/


https://www.dropbox.com/home/TECSINFO_SI/Instaladores


Cómo escribir una prueba unitaria
https://github.com/odoo-ecuador/odoo-ecuador/wiki/Pruebas-Unitarias

http://192.168.10.8/redmine/projects/odoo_prd/wiki/_Requisitos_de_Instalaci%C3%B3n_Odoo_


How to setup Odoo 9 and Odoo 8 development Envirnoment

https://waqarafridi.wordpress.com/2015/01/22/how-to-setup-odoo-8-development-envirnoment/