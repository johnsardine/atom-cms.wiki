Paste this function inside the autoloader.php

	// Next and previous item
	add_filter('cms_view_data', function($data) {
	
		$item = $data['item'];
	
		if ( in_array($item->item_type, array('events')) ) {
	
			$item_prev = Item::published('item_type', $item->item_type)->where('item_date_gmt', 'less_or', $item->item_date_gmt)->where('id', 'not', $item->id)->orderBy('item_date_gmt', 'desc')->first();
	
			$data['nav_item_prev'] = $item_prev;
	
			$item_next = Item::published('item_type', $item->item_type)->where('item_date_gmt', 'more_or', $item->item_date_gmt)->where('id', 'not', $item->id)->orderBy('item_date_gmt', 'asc')->first();
	
			$data['nav_item_next'] = $item_next;
	
		}
	
		return $data;
	
	});