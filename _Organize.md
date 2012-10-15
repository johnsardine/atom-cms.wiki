<p>This is the documentation, here you will find how to shape this framework to your needs.</p>

<ul>
	<li><a href="#introduction" title="">Introduction</a></li>
	<li><a href="#create-page" title="">Creating a "page" (class/method)</a></li>
	<li><a href="#views" title="">Views</a>
		<ul>
			<li><a href="#load-view" title="">Loading a View</a></li>
			<li><a href="#data-to-view" title="">Passing data to a view</a></li>
		</ul>
	</li>
	<li><a href="#load-model" title="">Loading a Model</a></li>
	<li><a href="#load-plugin" title="">Loading a Plugin</a></li>
</ul>

<section>
<h1 id="introduction" class="sticky-title">Introduction</h1>

<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
</section>

<section>
<h1 id="controllers" class="sticky-title">Controllers</h1>

<h2 id="new-controller" class="sticky-title">Creating a controller</h2>

<h4>Creating a controller called <code>example</code> that will be viewed in <code>http://yoursite/<strong>example</strong>/</code></h4>

<p>Create a file inside <code>application/controllers</code> with the name <code>example.php</code></p>

<p>Inside, place the following code (inside <code>&lt;?php ?&gt;</code> tags obviously)</p>

<pre>class <code>Example</code> extends Controller {

	// The method loaded by default is <code>index()</code>
	function index() {

		// Load models, views, custom code, etc.

	}

}</pre>
</section>

<section>
<h1 id="views" class="sticky-title">Views</h1>

<h2 id="load-view" class="sticky-title">Loading a view</h2>

<pre>class Example extends Controller {

	function index() {
		<code>$this->load->view('example');</code>
	}

}</pre>

<p>The file name "example" (with or without .php extension), must be inside of application/views</p>

<h2 id="data-to-view" class="sticky-title">Passing data to a view</h2>

<pre>
// Inside the controller example.php
class Example extends Controller {

	function index() {
		<code>$data['page_title'] = 'Example Page Title';</code>
		<code>$this->load->view('example', $data);</code>
	}

}

// Inside the view example.php
&lt;?php echo $<code>page_title</code>; ?&gt;
// Outputs "Example Page Title"
</pre>
</section>

<h2 id="load-model" class="sticky-title">Loading a Model</h2>

<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat <code>cupidatat</code> non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

<h2 id="load-plugin" class="sticky-title">Loading a Plugin</h2>

<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>

<section>
<h1 id="class-database" class="sticky-title">Database Class</h1>

<h2 id="class-database" class="sticky-title">Regular Query</h2>

<pre>$this->db->query( $query );</pre>

<pre>// Example Query
$data['<code>query</code>'] = <code>$this->db->query('SELECT * FROM `table`');</code></pre>

<pre>&lt;?php if (<code>$query-&gt;num_rows()</code> &gt; 0) { ?&gt;
&lt;ul&gt;
	&lt;?php foreach (<code>$query-&gt;result()</code> as <code>$item</code>) { ?&gt;
		&lt;li&gt;&lt;?php echo <code>$item-&gt;item_name;</code> ?&gt;&lt;/li&gt;
	&lt;?php } ?&gt;
&lt;/ul&gt;
&lt;?php } else { ?&gt;
	&lt;p&gt;no items&lt;/p&gt;
&lt;?php } ?&gt;
</pre>

<h2 id="class-database" class="sticky-title">Query single object</h2>

<pre>$this->db->single( $condition (array), $table (unprefixed) );</pre>

<pre>// Example Query
$data['<code>query</code>'] = <code>$this->db->single(array( 'id' => 1, 'status' => 'active'), 'articles');</code></pre>

<pre>&lt;?php if (<code>$query</code>) { ?&gt;
	vardump($query);
&lt;?php } else { ?&gt;
	&lt;p&gt;no match found&lt;/p&gt;
&lt;?php } ?&gt;
</pre>
</section>