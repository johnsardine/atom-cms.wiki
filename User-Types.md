Inside the autoloader

Default value:

	$this->user_types = array(
		array(
			'label' => __('None', 'admin'),
			'value' => '',
		)
	);
	
Adding two types, Normal and Partner

	$this->user_types = array(	
		array(
			'label' => __('Normal'),
			'value' => '', // The value is empty because it is the default and there is no need for a value in this case
		),
		array(
			'label' => __('Partner'),
			'value' => 'partner',
		)
	);
