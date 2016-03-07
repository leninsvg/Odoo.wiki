
## Onchange

Por medio de esta funcion se puede interactuar dinamicammente con la vista, y hacer un formulario dinamico. Su uso se lo realiza por medio de dos formas.

### @api.onchange

El siguiente ejemplo muestra su sintaxis de uso.

    @api.onchange('organizerAccount','code')
    def getCode(self):
        if self.organizerAccount:
            self.code=self.organizerAccount.code

Primeramente en el decorador se pasa los campos intuitivos, que quiere decir. Si alguno de estos campos es modificado en la vista la funcion onchange sera ejecutada. **@api.onchange('field','field')** En este caso cualquiera de los fields es ejecuatado en la vista la funcion onchange sera ejecutada.

Una ves que se ejecute la accion se puede realizar acciones como seteaar valore a una campo a calcular un campo dinamicamente.

### @api.multi