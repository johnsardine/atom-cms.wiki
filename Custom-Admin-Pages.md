	class TailorPage_:pagename extends TailorPage {
		public $page_title = 'Page group';
		public $page_sub_title = 'Page title';
		public function content() {
			echo 'page content';
		}
	}
	
access via /admin/:pagename