Las validaciones son funciones que se realizan antes del metodo create() de una clase en odoo.

Existen dos tipos de validaciones:

**_sql_constraints**

**@api.constrains**

### _sql_constraints

Como su nombre lo indica permiten ocupar métodos de SQL para realizar validaciones a nuestro código. A continuación se realiza una validación en la cual se impide el acceso de registros duplicados.

    _sql_constraints = [('unique_name',
                         'unique(name)',
                         'El tipo de identificación registrado con ese nombre ya existe, ingrese uno nuevo'),]

La sintaxis para realizar una validación es la siguiente:

       _sql_constraints = [('Name','operation(fieldName)','Mesage'),]

**Name**= se especifica el nombre que se quiera dar a la validación.

**Operation**= se especifica la operación que en el caso del ejemplo es unique con el caul vamos a validar que no se inserten registros duplicados.

**fielName**= campo a ser validado

**Mesage**= Mensage en caso del error


https://github.com/idu-bogota/curso-taller-openerp/tree/odoo-v8/lecciones/04