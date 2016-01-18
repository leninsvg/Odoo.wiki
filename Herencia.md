`<record model="ir.ui.view" id="nombre_modelo_inherit">
            <field name="name">nombre.modelo.inherit</field>

            <!-- El objeto debe ser el del padre ya que vamos a heredar la vista de este ejemplo: res.company -->
            <field name="model">objeto heredado</field>
            <field name="type">form</field>
            <!-- Aqui se debe referenciar el formulario que se va a heredar ejemplo: base.view_company_form -->
            <field name="inherit_id" ref="carpeta_que_almacena_el_modelo.id_del_la_vista" />
            <field name="arch" type="xml">
                <field name="elemento_en_la_vista" position="after">
                    <field name="nuevo_elemento_a_insertar"/>
                </field>
                <!-- Con atributes modificamos las propiedasdes de elementos existentes en la vista -->
                <page string="pagina en la vista" position="attributes">
                           <attribute name='invisible'>1</attribute> 
                </page>
            </field>
        </record>`


### Herencia   Extendiendo la Funcionalidad de las Aplicaciones Existentes
https://github.com/Bachaco-ve/formacion-bachaco/blob/master/capitulo_iii_herencia.md