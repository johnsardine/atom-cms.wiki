Acessed within controller via `$this->db->(method)` or everywhere via `atom()->db->(method)`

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