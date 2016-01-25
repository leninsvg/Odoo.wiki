`@api.multi`
`def name_get(self):`
`res = []`
`for asset in self:`
    `res.append((asset.id,`
                `str(asset.code) + '-' + str(asset.name)))`
`return res`