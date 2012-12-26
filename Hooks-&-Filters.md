## Sample Hook

	function hello_world() {
		echo 'Hello World';
	}
	add_action('sample_hook', 'hello_world');
	
	do_action('sample_hook');
	
	// Outputs: Hello World