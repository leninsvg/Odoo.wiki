por medio del _rec_name se especifica el nombre que aparese un una relacion de many2one

     _rec_name='field'

Por medio de la siguiente funcion se puede modificar este valor del _rec_name a un valor compuesto por varios campos

    @api.multi
    def name_get(self):
        res = []
        for asset in self:
            res.append((asset.id,
                        str(asset.field) + '-' + str(asset.field1)))
        return res
