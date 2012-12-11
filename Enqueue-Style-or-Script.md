## Enqueue Style

**Code**

	enqueue_script('style-handle', 'style-path', 'style-version', (bool) in footer);

**Sample**

	enqueue_style('style', base_url('static/style.css'), '0.1');
	
## Enqueue Script

**Code**

	enqueue_script('script-handle', 'script-path', 'script-version', (bool) in footer);

**Sample**

	enqueue_script('flexslider', base_url('static/js/plugins/jquery.flexslider.js'), '2.1.1', true);