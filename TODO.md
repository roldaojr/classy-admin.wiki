# TODO

 - [ ] Add registration template
 - [ ] Não redicionar para URLs sem permissão
 - [ ] Usar django path para determinar tipo de ação
 - [ ] Mapeamento de ações para permissões
 - [ ] Implmentar view de detalhes
	* Usar crispy_forms layout
 - [ ] Organizar a obtenção do form_class (add_form_class/edit_form_class?)
	* Permitir form_class em admin sem sobrepor form_class da view
	* Usar do admin quando não tiver form_class na view
	* Passar o action para get_form_class
	* Permitir views genéricas para diferentes models
 - [ ] Mudar ação edit para change
 - [ ] Basic admin view
	* Dashboard
 - [ ] Permitir apps diferentes no mesmo submenu
 - [ ] Organizar router urls e template urls e menu
 - [ ] Gerador de menu
 - [ ] Integrar com django sites framework
	* Usar nome do site nos templates
 - [ ] Registrar user admin automaticamente
	* Registrar quando for usado o usuário padrão
 - [ ] Incluir test app
 - [ ] Melhor visual dos botões de ação