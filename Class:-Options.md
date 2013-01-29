## Get value

`$this->options->get(:key, :default, :lang)`

- `:key` - Option id key
- `:default` (optional) - Accepts string, integer, bool and array. If the option is not set in the DB, this value will be used
- `lang` - optional, if the option belongs to a language, it will e fetched based on the current language or in the passed argument

`$this->options->get('site_name')`

## Set value
	
- `:key` - Option id key
- `:value` - Accepts string, integer, bool and array
- `:lang` - optional, if empty, will be a global option, if set, will be a lang specific option

`$this->options->update(:key, :value, :lang)`

## Add an option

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