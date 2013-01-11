	<?php
	
	atom()->load->helper('pagination', true);
	
	$config['total_rows'] = $list_items_total->num_rows();
	$config['per_page'] = $per_page;
	$config['page'] = $page;
	
	$pagination = new Pagination();
	$pagination->initialize($config);
	
	echo $pagination->create_links();
	
	?>