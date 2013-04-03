## Register

	$this->fields->register(':fields-id', ':fields (array)', ':options (array)');

### Example	
	$this->fields->register(':fields-id',
	array(
	    array(    	
			'key' => 'item_title',
			'type' => 'text',
			'label' => 'Title',
			'placeholder' => '',
			'default' => '',
			'options' => array(),
			'value' => '',
			'class' => array(),
			'attributes' => array(
				'data-something' => 'value'
			),
	    ),
	    array(
	    	'key' => 'thumbnail',
	    	'type' => 'thumbnail',
	    	'value' => '{{thumbnail.src}}',
	    	'label' => 'Thumbnail',
	    	'default' => '',
	    ),
	    array(
	    	'key' => 'item_content',
	    	'type' => 'textarea',
	    	'label' => 'Description',
	    	'default' => '',
	    ),
	),
	array(
	    'wrapper' => array(
	    	'element' => 'li',
	    	'class' => array(
	    		'item-manager-item'
	    	),
	    	'attributes' => array(
	    		'data-id' => '{{id}}'
	    	)
	    ),
	    'global_attributes' => array(
	    	'data-id' => '{{id}}',
	    	'data-ajax-update' => '{:key:}', // links to $field['key'] inside the code
	    ), // These attributes may be dynamic, using keys that will be replaced by the application upon procesing
		'show_handle' => true, // true : false controls visibility of the dragging handle, if true adds a div next to the handle that will contain all fields
		'show_options' => true, // true : false controls visibility of the options in the group
		'show_name' => true, // true : false if true shows the attribute name in the form element
		'show_label' => false, // true : false if false, hides the label and the label value goes to placeholder if this is empty
		'is_group' => true, // true : false if is group of fields, if true will add another array level with the fields
		'class_prefix' => 'item-manager', // Prefix for the classes in the fields, if empty defaults to registered if
		'id' => '', // Is prepopulated in Fields::register()
		'name' => '', // Group form name, if used inside meta, will be replaced upon processing
		'group_index' => null, // Group index, controls the index to be added in the fields when is group, if is group and nothing is passed, will generate a small token
	));

## Load

### Generic load

	$template = $this->fields->load(':fields-id');

### Load changing values

	$template = $this->fields->load(':fields-id', array(
		'show_name' => true,
		'show_label' => true,
		'show_handle' => false,
	));

### Return mustache template
	
	$template->mustache()

### Check if exists (bool)

	$this->fields->exists(':fields-id');