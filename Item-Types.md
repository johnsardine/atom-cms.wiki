## Add Item Type

	$item_options = array(
		'label_singular' => __('Article'),
		'label_plural'  => __('Articles'),
		'supports'   => array('editor', 'meta', 'slug', 'hierarchy', 'options', 'template', 'ordering')
	);
	add_item_type('infrastructure', $item_options);

## Add Support For

'editor', 'meta', 'slug', 'hierarchy', 'options', 'template', 'ordering'