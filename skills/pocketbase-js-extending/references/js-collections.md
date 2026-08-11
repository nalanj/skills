# Collection operations

> Source: https://pocketbase.io/docs/js-collections/ (PocketBase JSVM / "Extend with JavaScript" docs)

Collections are usually managed via the Dashboard interface, but there are some situations where you may want to create or edit a collection programmatically (usually as part of a [DB migration](/docs/js-migrations)). You can find all available Collection related operations and methods in <a href="/jsvm/modules/_app.html" target="_blank" rel="noopener noreferrer"><code>$app</code></a> and <a href="/jsvm/classes/Collection.html" target="_blank" rel="noopener noreferrer"><code>Collection</code></a> , but below are listed some of the most common ones:

<div class="toc">

</div>

### Fetch collections

##### Fetch single collection

All single collection retrieval methods throw an error if no collection is found.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`let collection = $app.findCollectionByNameOrId("example")`

</div>

##### Fetch multiple collections

All multiple collections retrieval methods return an empty array if no collections are found.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`let allCollections = $app.findAllCollections(/* optional types */)  // only specific types let authAndViewCollections = $app.findAllCollections("auth", "view")`

</div>

##### Custom collection query

In addition to the above query helpers, you can also create custom Collection queries using <a href="/jsvm/functions/_app.collectionQuery.html" target="_blank" rel="noopener noreferrer"><code>$app.collectionQuery()</code></a> method. It returns a SELECT DB builder that can be used with the same methods described in the [Database guide](/docs/js-database).

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`let collections = arrayOf(new Collection)  $app.collectionQuery().     andWhere($dbx.hashExp({"viewRule": null})).     orderBy("created DESC").     all(collections)`

</div>

### Field definitions

<div class="alert alert-info m-t-sm m-b-sm" svelte-h="svelte-3qwkgt">

<div class="icon">

</div>

<div class="content">

All collection fields *(with exception of the `JSONField`)* are non-nullable and use a zero-default for their respective type as fallback value when missing.

</div>

</div>

-   <a href="/jsvm/classes/BoolField.html" target="_blank" rel="noopener noreferrer"><code>new BoolField({ ... })</code></a>
-   <a href="/jsvm/classes/NumberField.html" target="_blank" rel="noopener noreferrer"><code>new NumberField({ ... })</code></a>
-   <a href="/jsvm/classes/TextField.html" target="_blank" rel="noopener noreferrer"><code>new TextField({ ... })</code></a>
-   <a href="/jsvm/classes/EmailField.html" target="_blank" rel="noopener noreferrer"><code>new EmailField({ ... })</code></a>
-   <a href="/jsvm/classes/URLField.html" target="_blank" rel="noopener noreferrer"><code>new URLField({ ... })</code></a>
-   <a href="/jsvm/classes/EditorField.html" target="_blank" rel="noopener noreferrer"><code>new EditorField({ ... })</code></a>
-   <a href="/jsvm/classes/DateField.html" target="_blank" rel="noopener noreferrer"><code>new DateField({ ... })</code></a>
-   <a href="/jsvm/classes/AutodateField.html" target="_blank" rel="noopener noreferrer"><code>new AutodateField({ ... })</code></a>
-   <a href="/jsvm/classes/SelectField.html" target="_blank" rel="noopener noreferrer"><code>new SelectField({ ... })</code></a>
-   <a href="/jsvm/classes/FileField.html" target="_blank" rel="noopener noreferrer"><code>new FileField({ ... })</code></a>
-   <a href="/jsvm/classes/RelationField.html" target="_blank" rel="noopener noreferrer"><code>new RelationField({ ... })</code></a>
-   <a href="/jsvm/classes/JSONField.html" target="_blank" rel="noopener noreferrer"><code>new JSONField({ ... })</code></a>
-   <a href="/jsvm/classes/GeoPointField.html" target="_blank" rel="noopener noreferrer"><code>new GeoPointField({ ... })</code></a>

### Create new collection

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// missing default options, system fields like id, email, etc. are initialized automatically // and will be merged with the provided configuration let collection = new Collection({     type:       "base", // base | auth | view     name:       "example",     listRule:   null,     viewRule:   "@request.auth.id != ''",     createRule: "",     updateRule: "@request.auth.id != ''",     deleteRule: null,     fields: [         {             name:     "title",             type:     "text",             required: true,             max: 10,         },         {             name:          "user",             type:          "relation",             required:      true,             maxSelect:     1,             collectionId:  "ae40239d2bc4477",             cascadeDelete: true,         },     ],     indexes: [         "CREATE UNIQUE INDEX idx_user ON example (user)"     ], })  // validate and persist // (use saveNoValidate to skip fields validation) $app.save(collection)`

</div>

### Update existing collection

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`let collection = $app.findCollectionByNameOrId("example")  // change the collection name collection.name = "example_update"  // add new editor field collection.fields.add(new EditorField({     name:     "description",     required: true, }))  // change existing field // (returns a pointer and direct modifications are allowed without the need of reinsert) let titleField = collection.fields.getByName("title") titleField.min = 10  // or: collection.indexes.push("CREATE INDEX idx_example_title ON example (title)") collection.addIndex("idx_example_title", false, "title", "")  // validate and persist // (use saveNoValidate to skip fields validation) $app.save(collection)`

</div>

### Delete collection

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`let collection = $app.findCollectionByNameOrId("example")  $app.delete(collection)`
