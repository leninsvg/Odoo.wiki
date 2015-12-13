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


5. Detenemos temporalmente el servicio de Odoo V8

 `sudo update-rc.d odoo disable`

 `sudo /etc/init.d/odoo stop`

6. Creación del usuario para la base de datos odoo con clave odoo

 ` sudo su postgres`

 `createuser -d -S -R odoo`

 `psql -c "ALTER USER odoo WITH PASSWORD 'odoo';"`

## Configuración del Eclipse

### Pasos

#### Instalación PyDeb y XML

1. Abra el Eclipse e ingresar  **Help > Install New Software**, y escriba http://pydev.org/updates

2. Abra el Eclipse e ingresar  **Help > Install New Software**, y escriba http://download.eclipse.org/webtools/repository/indigo
Continue con el proceso de instalación del plugin
Instalar el módulo Web Tools para incluir editor para archivos XML

Ingresar a la opción del menú Help > Install New Software
En el cuadro de dialogo diligenciar Work with: con el valor http://download.eclipse.org/webtools/repository/indigo y presionar la tecla enter
Seleccionar en la lista que aparece seleccione para instalar Eclipse XML Editors and Tools, se ha probado con la versión 3.3.2, pero cualquier versión reciente debe funcionar.
Continue con el proceso de instalación del plugin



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