	<?php
	
	atom()->load->helper('pagination', true);
	
	$pagination_config['total_rows'] = $list_items_total->num_rows();
	$pagination_config['per_page'] = $per_page;
	$pagination_config['page'] = $page;
	
	$pagination = new Pagination();
	$pagination->initialize($config);
	
	echo $pagination->create_links();
	
	?>