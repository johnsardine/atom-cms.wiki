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

	$label->addValue(new LabelValue('Mouse', 'en_US'));
	$label->addValue(new LabelValue('Rato', 'pt_PT'));