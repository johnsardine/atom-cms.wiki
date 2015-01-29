## Set return lang code

Sets the default language to be returned when no language is specified

	Label::setReturnLangCode( :lang_code );

ex.

	Label::setReturnLangCode( core()->curr_lang ); // en_US
	
## Create new label

	$label = Label::register( :key );	
	
- `key` - label key (string)

ex:

	$label = Label::register('confirm');


## Add value to label

**addValue** accepts a `LabelValue` object.

	$label->addValue(new LabelValue( :value , :lang_code ));

- `value` - the label value/translation (string)
- `lang_code` - the language code (string)

ex.

	$label->addValue(new LabelValue('Confirm', 'en_US'));
	$label->addValue(new LabelValue('Confirmar', 'pt_PT'));

## Saving the label

	$label->save();

## Returning a value

	Label::get( :key );
	
ex.

	$label = Label::get('confirm');
	
The variable `$label` will hold a Label object.

### getValue()

This method accepts one optional argument

	getValue( :lang_code )
	
By specifying the `lang_code`, the asked translaion will be returned in the form of a `LabelValue` object.

You can then access the propriety `value` of such object.

If `lang_code` is not provided, the value will be returned based on the current language.

### getValues()

This method will return an array with all the existing values.

### Most common scenario

The most common scenario is using the labels on the frontend related to the current language.

This can be done in the following way.

	echo Label::get( :key );
	
Normally this would return the `Label` object, but since we are outputting the value, the class will have its `__toString` method called which takes care of the correct output value.
	
This will then output the value belonging to that key based on the current language.


## Specify default labels

	Label::createByDefault(new Label(array(
		'key' => 'copyright',
		'description' => '%1$s = Home Url <br>%2$s = Site name.',
		'ui_type' => 'editor',
	)));
	
This will create the specified label upon project creation, once it is in the database, the db version will be used