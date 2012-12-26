## Sample Hook

	function hello_world() {
		echo 'Hello World';
	}
	add_action('sample_hook', 'hello_world');
	
	do_action('sample_hook');
	
	// Outputs: Hello World

## Sample Filter

	function filter_one() {
	    return 'filter_one';
	}
	add_filter('demo_filter', 'filter_one');
	
	// returns: filter_one

	function filter_two($data) {
	    return strtoupper($data);
	}
	add_filter('demo_filter', 'filter_two');
	
	// makes "filter_one" uppercase

	echo do_filter('demo_filter');
	
	// echoes: FILTER_ONE