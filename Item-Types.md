## Add Item Type

	$item_options = array(
		'label_singular' => __('Article'),
		'label_plural'  => __('Articles'),
		'supports'   => array('editor', 'meta', 'slug', 'hierarchy', 'options', 'template', 'ordering')
	);
	add_item_type('infrastructure', $item_options);

## Item type with item manager

	$item_options = array(
		'label_singular' => __('Gallery'),
		'label_plural'  => __('Galleries'),
		'supports'   => array('editor', 'item-manager', 'meta', 'ordering'),
		'options' => array(
			'item_type' => 'attachment'
		)
	);

## Add Support For

'editor', 'meta', 'slug', 'hierarchy', 'options', 'template', 'ordering'