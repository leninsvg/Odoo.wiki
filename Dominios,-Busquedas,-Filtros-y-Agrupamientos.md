### Filtrar Valores desde la vista de un formulario

Para el filtro de valores desde una vista se debe estableser el dominio, no importa si se trata de una campo Many2one en este tipo de busqueda se podra acceder filtrar los campos del field many2one
 
     <field name="accountingAccount" domain="[('type','=','movement')]"/>

Como se puede apreciar aqui se esta filtrando a las cuentas de tipo movimiento para que sean desplegadas en la vista


https://github.com/idu-bogota/curso-taller-openerp/tree/odoo-v8/lecciones/05