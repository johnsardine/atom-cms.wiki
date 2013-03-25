Custom controllers can be created to extend your application.

Example:

`demo.php` - in `/controllers/demo.php`

	<?php 
	class Demo extends Controller {
	
		function __construct()
		{
			// Inherits parent proprieties
			parent::__construct();
		}
	
	
		function index()
		{
			var_dump('Hello');
		}
		
		function sample()
		{
			var_dump('Hello');
		}
	
	}

And can be accessed by going to http://:website/demo/sample/

Controllers can also exist in an organized folder structure.

Example:

`demo.php` - in `/controllers/documentation/demo.php`

	<?php 
	class Documentation_Demo extends Controller {
	
		function __construct()
		{
			// Inherits parent proprieties
			parent::__construct();
		}
	
	
		function index()
		{
			var_dump('Hello');
		}
		
		function sample()
		{
			var_dump('Hello');
		}
	
	}

And can be accessed by going to http://:website/documentation/demo/sample/