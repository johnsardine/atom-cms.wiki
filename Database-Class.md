	$get_events = DB::table('items')->where(array(
		'item_type_not' => 'attachment',
		'item_status' => 'published',
	))->orderBy('event_start', 'desc');
	// $result = $get_events->get();
	// $result = $get_events->paginate(10); // 10 per page
	
	foreach ($result as $row) {
		// echo $row->id; // use as object or as array
		// echo $row['id'];
	}
	
	// echo $result->pagination(); // Show pagination

## Old Methods

Acessed within controller via `$this->db->(method)` or everywhere via `atom()->db->(method)`

### Available methods

* [»](#query) `$this->db->query($sql_query)`
* [»](#single) `$this->db->table($table)`
* `$this->db->single(array( 'id' => 5, 'type' => 'black'), $table)`
* `$this->db->insert($table, $data)` // associative array ($table_field => $value)
* `$this->db->replace($table, $data)` // associative array ($table_field => $value)
* `$this->db->delete($table, $value, $field = 'id')`

<span id="query"></span>
## Regular Query

<pre>$this->db->query( $query );</pre>

<pre>// Example Query
$data['query'] = $this->db->query('SELECT * FROM `table`');</pre>

<pre>&lt;?php if ($query-&gt;num_rows()) { ?&gt;
&lt;ul&gt;
	&lt;?php foreach ($query-&gt;result() as $item) { ?&gt;
		&lt;li&gt;&lt;?php echo $item-&gt;item_name; ?&gt;&lt;/li&gt;
	&lt;?php } ?&gt;
&lt;/ul&gt;
&lt;?php } else { ?&gt;
	&lt;p&gt;no items&lt;/p&gt;
&lt;?php } ?&gt;
</pre>

<span id="single"></span>
## Query single object

<pre>$this->db->single( $condition (array), $table (unprefixed) );</pre>

<pre>// Example Query
$data['query'] = $this->db->single(array( 'id' => 1, 'status' => 'active'), 'articles');</pre>

<pre>&lt;?php if ($query) { ?&gt;
	vardump($query);
&lt;?php } else { ?&gt;
	&lt;p&gt;no match found&lt;/p&gt;
&lt;?php } ?&gt;
</pre>