Welcome to the Odoo wiki!

     <!-- Autor:Lenin Samaniego en prison_person_action-->
	<record id="action_prison_person_report_crs_all_unlimited" model="ir.actions.act_window">
      <field name="name">PPLs de CRS(Ilimitado)</field>
      <field name="type">ir.actions.act_window</field>
      <field name="res_model">prison.person</field>
      <field name="domain">[('mov_state','in',['draft','done']),('state','!=','free')]</field>
      <field name="view_type">form</field>
      <field name="context">{'bypass': 'bypass_boleta', 'needaction_menu_ref': 'prison_person.menu_prison_juridico_do_list'}</field>
      <field name="view_mode">tree</field>
      <field name="view_id" ref="view_prison_person_report_crs_tree_unlimited"/>
    </record>

    <menuitem action="action_prison_person_report_crs_all_unlimited"
	      id="menu_prison_person_report_crs_all_unlimited" string="PPLs de CRS (Ilimitado)"
	      parent="menu_prison_person_main_reports"
	      sequence="11"/>
     <!-- Fin -->

    <!-- Autor:Lenin Samaniego prison_person_view-->
    <record id="view_prison_person_report_crs_tree_unlimited" model="ir.ui.view">
      <field name="name">view.prison.person.report.crs.tree</field>
      <field name="model">prison.person</field>
      <field name="arch" type="xml">
		<tree string="Personas Privadas de Libertad" create="false" delete="false" edit="false">
		  <field name="center_id"/>
		  <field name="identificador"/>
		  <field name="name"/>
		  <field name="last_name"/>	      
		</tree>
      </field>
    </record>
    <!-- Fin -->
