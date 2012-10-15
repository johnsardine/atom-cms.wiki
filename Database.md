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