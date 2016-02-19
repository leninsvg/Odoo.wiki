
Para realizar o insertar de un valor por defecto se utiliza un create y un return por medio del cual se retorna los valores por defecto.

**Decoradores**

    @api.multi

### Create

Por medio de esta funcion se puede instanciar un objeto de manera que pueda ser guardado en BDD. En el siguiente ejemplo se visualizara con mayor claridad:

    auxItem=self.env['gol.item.apportionment'].create({
                        'idItemApportionment':auxId,
                        'centerCost':auxIdCenterCost,
                        'value':auxValue})

Como se observa la funcion create depende del env ya que nesesita de un objeto al cual asignar valores por defecto

### Return

Esta palabra reservada permite retornar valores a BDD. para su uso utilizare el siguiente ejemplo:

    @api.multi
    def insertarItems(self,auxId,auxValue,auxIdCenterCost):
        values = {}
        auxItem=self.env['gol.item.apportionment'].create({
                        'idItemApportionment':auxId,
                        'centerCost':auxIdCenterCost,
                        'value':auxValue})
        values['idItemApportionment']=auxItem.idItemApportionment
        values['centerCost']=auxItem.centerCost
        values['value']=auxItem.value       
        return {'value': values}

Como se observa el return depende del value:

value: en el value van los datos a ser registrados en la BDD

### Cargar valores por defecto desde una campo a otro si tienen el mismo tipo de objeto.

    @api.multi
    def onchange_account_id(self,account_id):       
        #Intento 3 Funcionando --- :)
        values = {}
        domain = {}
        if account_id:
            auxAccount=self.env['account.account'].browse(account_id)
            auxApportionment=self.env['gol.apportionment'].browse(auxAccount.apportionment)           
            values['apportionment']=auxApportionment.id
        return {'value': values, 'domain':domain}

En este ejemplo insertamos valores en el campo apportionment. Para lo cual:

1. Cargamos los valores que queremos insertar

    `auxAccount=self.env['account.account'].browse(account_id)`
    `auxApportionment=self.env['gol.apportionment'].browse(auxAccount.apportionment)`

2. Asignamos a nuestro campo los valores cargados

    `values['apportionment']=auxApportionment.id`

3. Retornamos el resultado a la BDD

    `return {'value': values, 'domain':domain}`

### Cargar valores por defecto desde una campo a otro si son de objetos diferentes.

Este caso es mas complicado ya que se tiene que crear el otro objeto. Para explciarlo de una manera mejor utilizare el siguiente ejemplo:

    @api.multi
    def onchange_account_id(self,account_id):       
        #Intento 3 Funcionando --- :)
        values = {}
        domain = {}
        if account_id:
            auxAccount=self.env['account.account'].browse(account_id)
            auxApportionment=self.env['gol.apportionment'].browse(auxAccount.apportionment)            
            auxItemCenterCost=self.env['gol.item.center.cost'].search([['idItemCenterCost', '=', auxAccount.apportionment.id]])
        #Intento 2       
            auxAuxItemApportionment=self.env['gol.aux.item.apportionment'].create({})              
            for item in auxItemCenterCost:       
                self.insertarItems(auxAuxItemApportionment.id, item.value, item.centerCost.id)           

values['auxItemApportionment']=auxAuxItemApportionment.id                
        return {'value': values, 'domain':domain}

    @api.multi
    def insertarItems(self,auxId,auxValue,auxIdCenterCost):
        values = {}
        domain = {}
        auxItem=self.env['gol.item.apportionment'].create({
                        'idItemApportionment':auxId,
                        'centerCost':auxIdCenterCost,
                        'value':auxValue})
        values['idItemApportionment']=auxItem.idItemApportionment
        values['centerCost']=auxItem.centerCost
        values['value']=auxItem.value       
        return {'value': values, 'domain':domain}

1. Cargamos los valores a insertar

      `auxAccount=self.env['account.account'].browse(account_id)`
      `auxApportionment=self.env['gol.apportionment'].browse(auxAccount.apportionment)`
      `auxItemCenterCost=self.env['gol.item.center.cost'].search([['idItemCenterCost', '=',auxAccount.apportionment.id]])`

 En mi caso voya insertar varios valores asi que tengo que cargar todo esto

2. Creamos los objetos o armamos una estructura que nos permita la creacion del objeto:

 Con esto creo un objeto

    `auxAuxItemApportionment=self.env['gol.aux.item.apportionment'].create({})`

 Con la siguiente funcion definimos la creacion e insercion de datos en un objeto, Para en la cual defino parametros que paso. Esto se da ya que el objeto a ser creado contiene otro objeto el cual tengo que llenar

    @api.multi
    def insertarItems(self,auxId,auxValue,auxIdCenterCost):
        values = {}
        domain = {}
        auxItem=self.env['gol.item.apportionment'].create({
                        'idItemApportionment':auxId,
                        'centerCost':auxIdCenterCost,
                        'value':auxValue})
        values['idItemApportionment']=auxItem.idItemApportionment
        values['centerCost']=auxItem.centerCost
        values['value']=auxItem.value       
        return {'value': values, 'domain':domain}

3. Creamos el objeto
 Ejemplo:
    auxAuxItemApportionment=self.env['gol.aux.item.apportionment'].create({})

4. Seteamos valores por defecto a los campos del objeto
 Ejemplo:

    for item in auxItemCenterCost:       
        self.insertarItems(auxAuxItemApportionment.id, item.value, item.centerCost.id)                       `
    values['auxItemApportionment']=auxAuxItemApportionment.id

5. Retornamos los registros a la BDD

 Ejemplo:

    return {'value': values, 'domain':domain}
