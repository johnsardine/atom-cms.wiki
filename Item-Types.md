## Add Item Type

	$item_options = array(
		'label_singular' => __('Article'),
		'label_plural'  => __('Articles'),
		'supports'   => array('editor', 'meta', 'slug', 'hierarchy', 'options', 'template', 'ordering')
	);
	add_item_type('page', $item_options);

## Item type with item manager

	$item_options = array(
		'label_singular' => __('Gallery'),
		'label_plural'  => __('Galleries'),
		'supports'   => array('editor', 'item-manager', 'meta', 'ordering'),
		'options' => array(
			'item_type' => 'attachment'
		),
		'public' => false // prevents this item type from being called on the front
	);
	add_item_type('gallery', $item_options);

## Blog with custom menu label representing the group

	$item_options = array(
	    'label_singular' => __('Article'),
	    'label_plural'  => __('Articles'),
	    'menu_label' => __('Blog'),
	    'supports' => array('editor', 'meta', 'slug', 'options'),
	);
	add_item_type('article', $item_options);

## Add Support For

* `editor`
* `meta`
* `slug`
* `hierarchy`
* `options`
* `template`
* `ordering`

Menu specific (just for reference)

* `menus_interface`


## Check item support

	item_supports($feature, $item_type)


## Ignore and maintain parent

Usefull for item types that are comments, where an item paren t is set upon commenting and shuld be maintained when updating

		'options' => array(
			'ignore_parent' => true
		)

## New class (needs organization, just for reference for now)

### Register

	ItemType::register($item_type, $options);
	
### Get

	$product_item_type = ItemType::get('product')

### Feature support

#### Add

	$product_item_type->addSupportFor('editor')
	
	or add multiple
	
	$product_item_type->addSupportFor(array('title', 'editor'))
	
#### Remove

	$product_item_type->removeSupportFor('editor')
	
	or remove multiple
	
	$product_item_type->removeSupportFor(array('title', 'editor'))

#### Check

	$product_item_type->supports('editor')
	
	or if has a combination of multiple
	
	$product_item_type->supports(array('title', 'editor'))
	
	This will tell if the item type supports title and editor
	
#### Get all supported features

	$product_item_type->supports()