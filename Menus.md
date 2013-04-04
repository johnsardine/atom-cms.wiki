	// Register menus
	register_nav_menu('general', __('General'));

	$main_nav = get_nav_menu('general');
	$main_nav = $main_nav['menu'];
	echo nav_builder(
		generate_permalinks($main_nav),
		array(
			'class' => 'main-navigation nav nav-dropdown fr',
			'match' => array(
				'id' => 'id',
				'label' => 'item_title',
				'children' => 'children'
			),
		)
	);