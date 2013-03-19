## Actions

`add_action(:hook_name, :action_name, :action_parameter)`
	
- `:hook_name` (required) is the name of the hook that the function `:action_name` will be bound to
- `:action_name` (required) must be a valid function
- `:action_parameter` (optional) parameter that will be passed to function `:action_name` as the   second argument

`do_action(:hook_name, :hook_parameter)`

- `:hook_name` (required) is the name of the hook to be executed
- `:hook_parameter` (optional) parameter that will be passed to function `:action_name` as the first argument


### Simple action sample

	function hello_world() {
		echo 'Hello World';
	}
	add_action('sample_hook', 'hello_world');
	
	do_action('sample_hook'); // Will display: Hello World

### Sample Action with parameters

	function sample_action($action_args, $hook_args) { 
		var_dump($action_args); 
		var_dump($hook_args); 
	}
	// Bind an action to `sample_hook`
	add_action('sample_hook', 'sample_action', array( 'action_key' => 'action_value' )); 
	
	// Execute the actions bound to this hook
	do_action('sample_hook', array( 'hook_key' => 'hook_value' ));


## Filters

`add_filter(:hook_name, :filter_name, :filter_parameter)`
	
- `:hook_name` (required) is the name of the hook that the function `:filter_name` will be bound to
- `:filter_name` (required) must be a valid function
- `:filter_parameter` (optional) parameter that will be passed to function `:action_name` as the second argument

`do_filter(:hook_name, :filter_value)`

- `:hook_name` (required) is the name of the hook to be executed
- `:hook_value` (required) the value that will be passed as the first parameter to the functions bound to this filter. If this value is modified by a function, the next function will recieve the modified value and so on.

### Sample Filter

	function sample_filter($data) {
	    return strtoupper($data); // makes $data uppercase. Value must be returned
	}
	add_filter('demo_filter', 'sample_filter');

	echo do_filter('demo_filter', 'filter sample value'); // Will display: FILTER_ONE

### Sample filter with parameters

	function sample_filter($data, $filter_args) {
		var_dump($data);
		var_dump($filter_args);
	}
	add_filter('demo_filter', 'sample_filter', array('key' => 'value'));
	echo do_filter('demo_filter', 'filter sample value');