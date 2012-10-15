## Adding an options page

***

    $options = array();
    $options[] = array(
        'key' => 'sample_option',
        'label' => 'Sample option label',
        'type' => 'text',
        'after' => 'Some text after this field. Can be html',
        'callback' => function($type, $key, $value) {
        	// Callback function, if you use get_option(); here, 
        	// the value returned will be the previous value so
        	// you can use it within this callback function,
        	// the $value is the value that will be updated after this function is ran 
        }
    );

    $options_labels = array(
        'page_title' => 'Page Title'
    );
    add_option_page('type', $options, $options_labels);