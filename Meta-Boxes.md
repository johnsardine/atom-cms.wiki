## Item manager in metabox

	$this->meta_boxes[] = array(
	    'title'	=> __('Gallery Options'),
	    'for'  => array('gallery'),
	    'fields' => array(
	
	    	//field
	    	array(
	    		'key'	=> 'gallery_images',
	    		'label'  => 'Gallery Images',
	    		'type'	 => 'items',
	    		'default' => '',
	    		'options' => array(
	    			'item_type' => 'attachment'
	    		)
	    	),
	    	//field
	    )
	);