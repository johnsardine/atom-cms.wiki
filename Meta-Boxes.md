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

	$this->meta_boxes[] = array(
	    'title'  => __('For contact and home'),
	    'for'  => array('page'),
	    'priority' => 1,
	    'show_in' => array(
	    	'template' => array('template-contact', 'template-home'),
	    ),
	    'fields' => array(

	    	//field
	    	array(
	    		'key'  => 'home_only',
	    		'label'  => 'My First Field',
	    		'type'  => 'text',
	    		'default' => '',
	    		'desc'  => 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.'
	    	),
	    	//field
	    	
		    //field
		    array(
		    	'key'  => 'multiple_products',
		    	'label'  => __('Products'),
		    	'type'  => 'select',
		    	'attributes' => array(
		    		'multiple' => 'true'
		    	),
		    	'default' => '',
		    	'options' => item_array(array(
		    		'item_type' => 'product'
		    	)),
		    ),
		    //field

	    )
	);
