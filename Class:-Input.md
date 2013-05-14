**Sample**

`Input::get()` // Returns $_GET
`Input::post()` // Returns $_POST

`Input::post('name', 'default')` // Returns $_POST['name'], if not set, returns default

`Input::post(array('name', 'first'), 'default')` // Returns $_POST['name']['first'], if not set, returns default

If using PHP > 5.4 you may write arrays with `[]`

`Input::post(['name', 'first'], 'default')` // Returns $_POST['name']['first'], if not set, returns default
