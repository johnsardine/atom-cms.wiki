## Options

Option::init();

**Get**

`Option::get(:key, :default, :lang);`

- `:key` - The option key
- `:default` (*optional*) Provides a default value in case the option is not defined
- `:lang` (*optional*) Return the option from the selected language. If no language is provided and the option exists in multiple languages, the option of the current language will be returned.

**Set**

`Option::set(:key, :value, :lang)`

- `:key` - The option key
- `:value` (*string*|*array*) The value to be stored
- `:lang` (*optional*) Sets the option language

**Update**

`Option::update(:key, :value, :lang)`

- `:key` - The option key
- `:value` (*string*|*array*) The value to be stored
- `:lang` (*optional*) Updates the option from the selected language. If no language is provided and the option has multiple languages, it will update the one from the current language

## Needs review - Add an option

	$options->add_option(array(
		'key' => 'text',
		'label' => 'Text',
		'type' => 'text',
		'default' => 'this is the default value'
	));
	
	// Stores a JSON array with the selected values ( ["one","three"] )
	$options->add_option(array(
		'key' => 'check',
		'label' => 'Check',
		'type' => 'check',
		'options' => array(
			'one' => 'Label One',
			'two' => 'Label Two',
			'three' => 'Label Three',
		),
		'default' => array(
			'one', // Will display "one" already checked
			'three' // Will display "three" already checked
		)
	));
	
	// Stores the selected value ( one )
	$options->add_option(array(
		'key' => 'radio',
		'label' => 'Check',
		'type' => 'radio',
		'options' => array(
			'one' => 'Label One',
			'two' => 'Label Two',
		),
		'default' => 'one' // Will display "one" already checked
	));