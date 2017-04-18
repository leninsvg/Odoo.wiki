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

**Odoo V8**

 `echo "deb http://nightly.odoo.com/8.0/nightly/deb/ ./" >> /etc/apt/sources.list`

 `apt-get update`

 `apt-get install odoo`

 `apt-get install -f`

**Odoo V7**

 `echo "deb http://nightly.odoo.com/7.0/nightly/deb/ ./" >> /etc/apt/sources.list`

 `apt-get update` 

 `apt-get install openerp`

 `apt-get install -f`

Si sale un error relacionado con el **dpkg-deb** Revisar:

http://wily001.blogspot.com/2010/10/solucion-para-el-subproceso-dpkg-deb.html 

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

 _En esta sección filtre Pydeb y instalelo_

2. Abra el Eclipse e ingresar  **Help > Install New Software**, y escriba http://download.eclipse.org/webtools/repository/indigo

 _En esta sección filtre XML y  seleccione para instalar **Eclipse XML Editors and Tools**_

3. Abra el Eclipse e ingrese a **Run > Run Configurations**.

 La siguiente imagen se apunta nuestro proyecto "OdooV8" y hacia el lugar del servidor de odoo. 

 ![Configuracion Eclipse](https://cloud.githubusercontent.com/assets/13632034/11957723/61aabff4-a891-11e5-92a6-648aa4be35e8.PNG)

 En esta imagen se tiene el comando para que se ejecute nuestro modulo.
 * **-r**  usuario para conectarse a PostgreSQL
 * **-w**  clave para conectarse a PostgreSQL
 * **--addons-path** direccion del proyecto. si este proyecto esta vacía dará un error, este proyecto deberá contener  como mínimo un modulo para su correcta ejecución
 * **-i** nombre del modulo a ser probado. ("Solo va en caso de haber implementado pruebas unitarias")

 ![Configuracion Eclipse 1](https://cloud.githubusercontent.com/assets/13632034/11957735/6dd610f8-a891-11e5-9bf7-b63719714a68.PNG)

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