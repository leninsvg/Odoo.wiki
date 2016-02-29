### Bug Factura-Saldo(Due Amount) en 0 Odoo

Esto se debe al orden de instalacion. En el cual se debe de instalar en el siguiente orden:

 1. Modulo Gestion de Ventas
 2. Modulo Contabilidad y Finanzas

### ProgrammingError: relation "account_invoice_report" does not exist

En caso de tener un error similar al siguiente 

		Traceback (most recent call last):
		  File "/usr/lib/python2.7/dist-packages/openerp/http.py", line 537, in _handle_exception
			return super(JsonRequest, self)._handle_exception(exception)
		  File "/usr/lib/python2.7/dist-packages/openerp/http.py", line 574, in dispatch
			result = self._call_function(**self.params)
		  File "/usr/lib/python2.7/dist-packages/openerp/http.py", line 310, in _call_function
			return checked_call(self.db, *args, **kwargs)
		  File "/usr/lib/python2.7/dist-packages/openerp/service/model.py", line 118, in wrapper
			return f(dbname, *args, **kwargs)
		  File "/usr/lib/python2.7/dist-packages/openerp/http.py", line 307, in checked_call
			return self.endpoint(*a, **kw)
		  File "/usr/lib/python2.7/dist-packages/openerp/http.py", line 803, in __call__
			return self.method(*args, **kw)
		  File "/usr/lib/python2.7/dist-packages/openerp/http.py", line 403, in response_wrap
			response = f(*args, **kw)
		  File "/usr/lib/python2.7/dist-packages/openerp/addons/web/controllers/main.py", line 944, in call_kw
			return self._call_kw(model, method, args, kwargs)
		  File "/usr/lib/python2.7/dist-packages/openerp/addons/web/controllers/main.py", line 936, in _call_kw
			return getattr(request.registry.get(model), method)(request.cr, request.uid, *args, **kwargs)
		  File "/usr/lib/python2.7/dist-packages/openerp/api.py", line 268, in wrapper
			return old_api(self, *args, **kwargs)
		  File "/usr/lib/python2.7/dist-packages/openerp/models.py", line 3145, in read
			result = BaseModel.read(records, fields, load=load)
		  File "/usr/lib/python2.7/dist-packages/openerp/api.py", line 266, in wrapper
			return new_api(self, *args, **kwargs)
		  File "/usr/lib/python2.7/dist-packages/openerp/models.py", line 3180, in read
			self._read_from_database(stored, inherited)
		  File "/usr/lib/python2.7/dist-packages/openerp/api.py", line 266, in wrapper
			return new_api(self, *args, **kwargs)
		  File "/usr/lib/python2.7/dist-packages/openerp/models.py", line 3367, in _read_from_database
			res2 = self._columns[f].get(cr, self._model, ids, f, user, context=context, values=result)
		  File "/usr/lib/python2.7/dist-packages/openerp/osv/fields.py", line 1463, in get
			result = self._fnct(obj, cr, uid, ids, name, self._arg, context)
		  File "/usr/lib/python2.7/dist-packages/openerp/addons/account/partner.py", line 281, in _invoice_total
			cr.execute(query, where_clause_params + [user_currency_id])
		  File "/usr/lib/python2.7/dist-packages/openerp/sql_db.py", line 158, in wrapper
			return f(self, *args, **kwargs)
		  File "/usr/lib/python2.7/dist-packages/openerp/sql_db.py", line 234, in execute
			res = self._obj.execute(query, params)
		ProgrammingError: relation "account_invoice_report" does not exist
		LINE 11:                         FROM account_invoice_report account_...
											  ^

Aqui esta el link de Solucion

https://bugs.launchpad.net/openerp-mexico-localization/+bug/799560