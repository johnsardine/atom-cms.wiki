	has_item_image(:item_id, :field);
	
returns `true` or `false`

	get_item_image(:item_id, :size, :field);

	returns array(
		'src' => :src,
		'width' => :width,
		'height' => :height,
		'basename' => :basename'
	)
	
or if false, returns empty array

## Featured Image specific (:field = featured_image)

	has_featured_image(:item_id);
	
returns `true` or `false`

	get_featured_image(:item_id, :size);

	returns array(
		'src' => :src,
		'width' => :width,
		'height' => :height,
		'basename' => :basename'
	)
	
or if false, returns empty array