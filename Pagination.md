	atom()->load->helper('pagination', true);
	
	$pagination_config['total_rows'] = $list_items_total->num_rows();
	$pagination_config['per_page'] = $per_page;
	$pagination_config['page'] = $page;
	
	$pagination = new Pagination();
	$pagination->initialize($pagination_config);
	
	echo $pagination->create_links();

## Css for default code

	.pagination {
	    padding: 0;
	}
	.pagination li {
	    display: inline;
	    list-style: none;
	    margin-right: 5px;
	}
	.pagination a {
	    display: inline-block;
	    padding: 0 .5em;
	    border: 1px solid;
	}
	.pagination a:hover {
	    border-color: #aaa;
	    background: #ccc;
	    text-decoration: none;
	}
	.pp-num {}
	.pp-prev {}
	.pp-next {}
	.pp-first {}
	.pp-last {}
	.pp-current {}
	.pp-current a {
	    color: #fff;
	    border-color: #242424;
	    background: #666;
	}
