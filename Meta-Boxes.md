<?php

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

## Show metabox in certain conditions (templates)

	$this->meta_boxes[] = array(
	    'title'  => __('For contact and home'),
	    'for'  => array('page'),
	    'priority' => 1,
	    'show_in' => array(
	    	'template' => array('template-contact', 'template-home'),
	    ),
	    'hide_in' => array(
	    	'template' => array('template-name'),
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

## Width fields manager

	$this->meta_boxes[] = array(
	    'title'  => __('Custom data manager'),
	    'for'  => array('page'),
	    'priority' => 1,
	    'fields' => array(

	    	// Data field
	    	array(
	    		'key' => 'slides',
	    		'label' => 'Slides data',
	    		'type' => 'fields',
	    		'options' => array(
	    			'fields' => 'custom-fields-manager'
	    		)
	    	),
	    	// Data field

	    )
	);
		
	$this->fields->register('custom-fields-manager',
	    array(
	        array(
	        	'key' => 'title',
	        	'type' => 'text',
	        	'label' => 'Title',
	        	'default' => '',
	        ),
	        array(
	        	'key' => 'content',
	        	'type' => 'textarea',
	        	'label' => 'Description',
	        	'default' => '',
	        ),
	    ),
	    array(
	        'wrapper' => array(
	        	'element' => 'li',
	        	'class' => array('item-manager-item'),
	        	'attributes' => array('data-id' => '{{id}}')
	        ),
	        'class_prefix' => 'item-manager',
	        'show_handle' => true,
	        'show_options' => true,
	        'show_name' => true,
	        'show_label' => false,
	        'is_group' => true,
	        'name' => 'my_awesome_field',
	        'global_attributes' => array(
	        //	'data-id' => '{{id}}',
	        //	'data-ajax-update' => '{:key:}',
	        )
	    )
	);