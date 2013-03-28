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