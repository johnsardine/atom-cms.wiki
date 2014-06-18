## Navigation bar (ul)
	
	// Manual menu
	$main_nav = get_nav_menu('header');
	$main_nav = $main_nav['menu'];
	
	// Auto tree
	$main_nav = get_item_tree('0', 'page');
	
	// Custom content
	$main_nav[] = array(
		'content' => '<form action="'.base_url('pesquisa').'"><input type="text" placeholder="'.__('Search').'" name="s" value="'.sanitize(get('s')).'" class="site-search-field" /><button type="submit" class="site-search-icon"></button></form>',
		'class' => 'site-search'
	);
	
	// Show nav
	echo nav_builder(
	
		// Generate permalinks
		generate_permalinks($main_nav),
		
		// Possible parameters
		array(
			'level' => 0,
			
			// Match fields (if is manual menu, remove)
			'match' => array(
				'id' => 'id',
				'label' => 'label',
				'href' => 'href',
				'class' => 'class',
				'content' => 'content',
				'children' => 'children'
			),
			
			'class' => 'main-navigation nav nav-dropdown fr',
			
			'label_limit' => null,
			'level_limit' => null,
			
			'link_before' => null,
			'link_after' => null,
		)
	);


## Breadcrumbs

	breadcrumbs(array(
		'id' => $item->id,
		'class' => 'breadcrumb',
		'separator' => ' > ',
		'label_limit' => null,
	));
	
New method, allows breadcrumbs to terms

	$breadcrumbs = new Breadcrumbs(
		( !empty($query_term) ) ? $query_term : $item,
		array(
			'class' => 'breadcrumb',
			'item_type' => ',
			'separator' => ' <span class="breadcrumb-separator">></span> ',
		)
	);
	
	echo $breadcrumbs;