### Available fields

* info
* separator
* text
* largetext
* textarea
* editor
* radio
* check
* select
* color 

## Adding an options page

    $options = array();
    $options[] = array(
        'key' => 'sample_option',
        'label' => 'Sample option label',
        'type' => 'text',
        'limit' => 10,
        'options' => array(
            'value' => 'label',
            'value2' => 'label2',
        ),
        'after' => 'Some text after this field. Can be html',
        'callback' => function($type, $key, $value) {
        	// Callback function, if you use get_option(); here, 
        	// the value returned will be the previous value so
        	// you can use it within this callback function,
        	// the $value is the value that will be updated after this function is ran 
        },
        'translate' => true
    );

    $options_labels = array(
        'page_title' => 'Page Title'
    );
    add_option_page('type', $options, $options_labels);


## Fields

#### Info

	array(
		'key' => 'desc',
		'label' => 'Info Field',
		'type' => 'info',
		'desc' => '<p>Lorem ipsum dolor sit amet, consectetur adipisicing usmod tempor incididunt ut labore et dolore magna aliqua. Ut eniam, quis nostrud exercitation ullamco laboris nisi ut ommodo consequat. Duis aute irure dolor in reprehenderit in  esse cillum dolore eu fugiat nulla pariatur. Excepteur sint tat non proident, sunt in culpa qui officia deserunt mollit orum.</p>'
	)

---	



	//field
	array(
		'key'  => 'first_field',
		'label'  => 'My First Field',
		'type'  => 'text',
		'default' => '',
		'desc'  => 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.'
	),
	//field

	//field
	array(
		'key'  => 'large_text',
		'label'  => 'My Large Field',
		'type'  => 'largetext',
		'default' => '',
		'desc'  => 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.'
	),
	//field

	//field
	array(
		'key'  => 'second_field',
		'label'  => 'My Second Field',
		'type'  => 'textarea',
		'default' => '',
		'desc'  => 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.'
	),
	//field

	//field
	array(
		'key'  => 'radios',
		'label'  => 'Radios',
		'type'  => 'radio',
		'default' => '',
		'desc'  => 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.',
		'options' => array(
			'opt_1' => 'Option One',
			'opt_2' => 'Option Two',
		)
	),
	//field

	//field
	array(
		'key'  => 'select_element',
		'label'  => 'Select Stuff',
		'type'  => 'select',
		'default' => '',
		'desc'  => 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.',
		'options' => array(
			'select_1' => 'Option One',
			'select_2' => 'Option Two',
		)
	),
	//field

	//field
	array(
		'key'  => 'tastes',
		'label'  => 'Gosta De',
		'type'  => 'check',
		'default' => '',
		'desc'  => 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.',
		'options' => array(
			'ck_1' => 'Cenouras',
			'ck_2' => 'Alface',
			'ck_3' => 'Sopa',
		)
	),
	//field

	//field
	array(
		'key'  => 'color',
		'label'  => 'Select Color',
		'type'  => 'color',
		'default' => '',
		'desc'  => 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.',
	),
	//field

	//field
	array(
		'key'  => 'featured_image',
		'label'  => 'Cover Image',
		'type'  => 'image',
		'default' => ''
	),
	//field
	
---
	
### Modify general options
	
	// Modify General Options
	add_action('admin_init', function() {
	
		$general_options = &core()->option_pages['general'];
		$general_fields = &$general_options['fields'];
	
		$general_fields[] = array(
			'key'  => 'telefone_footer',
			'label'  => __('Telefone - zona Footer'),
			'type'  => 'text',
			'desc' => ''
		);
	
	});