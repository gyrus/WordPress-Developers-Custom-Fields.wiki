Sometimes you want to pass data to queries that is only available at runtime. For instance, you might want a field to be populated with posts, via the `options_query` parameter, that are selected according to a another custom field which contains post IDs.

* **[OBJECT_ID]** Replaced with the ID of the object currently being edited
* **[TERM_IDS]** Replaced with the IDs of terms from the specified taxonomy that are associated with the current object. It's assumed that this will be used as the value for the `terms` parameter within the `tax_query` parameter; the taxonomy will be read from that array.

So, `options_query` might be defined for a field like this:

	'options_query' => array(
		'posts_per_page' => -1,
		'post_type' => 'article',
		'meta_key' => slt_cf_field_key('article_issue'),
		'meta_value' => '[OBJECT_ID]'
	)

This field would be populated by all articles (a custom post type) where the `article_issue` field (indicating which issue the article is assigned to) is set to the ID of the issue currently being edited.