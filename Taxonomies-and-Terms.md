## to-do

- Ao criar um termo na taxonomia X, se a label/slug ja existe, nao adiciona novo, nao queremos cá termos duplicados
- Se o termo a ser adicionado a taxonomia X ja existe mas o pai deste novo termo é diferente do pai do que ja existe, deve permitir a mesma label e um novo slug tipo y-1 e adicionar como filho.

- Criar funcao no Item() para associar multiplos dando hipotesse de limpar os existentes, tipo $item->assignMultipleTerms(array $terms = array(), bool $append = true)


- Juntar meta aos atributos normais, ao fazer save, detectar os atributos de sistema e guardar os mesmos e os de meta


## Registering a taxonomy

	new Taxonomy(:taxonomy_key, array(
		'label' => :label_singular,
		'label_plural' => :label_plural,
		'associated_to' => array(:item_type)
	));
	
or
	
	Taxonomy::register(:taxonomy_key, array(
		'label' => :label_singular,
		'label_plural' => :label_plural,
		'associated_to' => array(:item_type)
	));
	
### Available parameters

- `label` - (string) - The label of the taxonomy (single). eg. Category
- `label_plural` - (string) - The label of the taxonomy (plural). eg. Categories
- `associated_to` - (array) - an array of item types to which the taxonomy will be associated to. eg. `array('article')`.
- `main_of` - (array) - an array of item types to which the taxonomy will be considered the main taxonomy. eg. `array('article')`. This is important for the use of taxonomy/terms in the  permalink of an item.
- `slug`- (array/string) - a string that indicates how the taxonomy should be represented in an url. If a string is provided, it will be used for all languages, for example, /category/wood/. If an array is provided, it must contain as a key, the language, and as a value, the string, for example `array( 'en' => 'category', 'pt' => 'categoria' )`.
- `type` - (string) - default: taxonomy - Specifyes a sub type for the taxonomy, for example, a shop product attribute could have a type of product-attribute and could be separated in terms of interface
	
## Accessing a previously registered taxonomy

	$taxonomy = Taxonomy::get('demo')

Will return a `Taxonomy()` object

If no taxonomy exists, will return `null`

## Checking if a taxonomy exists

	Taxonomy::exists('demo')
	
## Adding a term to a taxonomy

	$term = new Term();
	$term->label = 'On the fly';

	$taxonomy->addTerm($term);

## Accessing the terms of a taxonomy

	Terms::from('category');

## Updating a term

	Terms::from('category')['other']->label = 'Bam, changed yeah';
	Terms::from('category')['other']->save();
	
## Add Child Term

	$term_rnb = new Term();
	$term_rnb->label = 'R&B';
	$term_rnb->childOf(Term::get('music'));

or	

	$term_music = Term::get('music');
	$term_music->addChild(new Term(array( 'label' => 'R&B' )));

## Get all terms from taxonomy

	Taxonomy::get(:taxonomy)->allTerms();

## Get used terms from taxonomy

	Taxonomy::get(:taxonomy)->terms();

## Get taxonomies associated to :item_type

	Taxonomy::associatedTo(:item_type)
	returns array

## Get taxonomies associated to an item

	Item::get(1)->taxonomies();
	
## Get terms associated to an item

	Item::get(1)->allTerms();
	
## Get terms associated to an item taxonomy

	Item::get(1)->taxonomyTerms(Taxonomy::get('category'))->get();
	Item::get(1)->taxonomyTerms('category')->get();
	
## Get items associated to a term

	Item::fromTerm(Term::get(:term))->get()
	Item::publishedFromTerm(Term::get(:term))->get()
	
## Get taxonomies inside loop if items (sample)

	$items = Item::published()->where('item_type', :item_type)->paginate(10);
	foreach ($items as $row) {
		echo sprintf('<h1>%s</h1>', $row->item_title);
	
		foreach ($row->taxonomies() as $taxonomy) {
	
			$terms = $row->taxonomyTerms($taxonomy);
			if (count($terms)) {
				echo sprintf('<strong>%s</strong>', $taxonomy->label);
				echo '<ul>';
				foreach ( $terms as $term ) {
					echo sprintf('￼<li>%s</li>', $term->label);
				}
				echo '</ul>';
			}
		}
	}
	
## Get all taxonomies

	Taxonomy::all();
	
## Get main taxonomy of item type

	Taxonomy::mainOf(:item_type)
	
## Get terms present in items from a certain query
	
$item_query must be an instance of a query.

It will grab the items present in the query and return a query with the terms present in the items.

	$taxonomy->inItems( $item_query );	
	
	Examples:
	
	$colors = Taxonomy::get('color');
	$colors_terms = $colors->inItems( $items );
	$colors_terms = $colors_terms->get();

## Associate an item to a term

	$item->assignTerm($term);
	
or
	
	$term->assignTo($item);
	
## Disassociate an item from a term

	$item->unassignTerm($term);
	
or
	
	$term->unassignFrom($item);

## Disassociate an item from all terms

	$item->unassignAllTerms();
	
## Disassociate an item from all terms from a specific taxonomy

	$item->unassignAllTermsFrom(Taxonomy $taxonomy);

## Grab a query and filter it by certain terms

Accepts an array of term objects or slugs.

Will add to a query, the necessary code to filter by the chosen terms.

	$item_query->fromTerms( $terms )
	
	Examples:
	
	$query_filters = array (
		'clothing',
		'spandex',
		array (
			'black',
			'blue',
			'white',
		),
	);
	
	// This will find the items that have a term called clothing, another one called spandex and another one either black, blue or white
	
	$items->fromTerms($query_filters);
	