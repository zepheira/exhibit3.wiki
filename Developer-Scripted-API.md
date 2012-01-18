# Developer Scripted API

This documents APIs developers can use when writing new components for Exhibit 3.0 Scripted.

## Registry

The Exhibit Registry keeps track of all loaded components in a centralized place.  There are two main instances, one for static components that do not depend on Exhibit initializing, and one for initialized components that do depend on Exhibit initializing.

Static:

* Exporters
* Importers
* Localizations

Initialized:

* Views
* View Panels
* Facets
* Control Panels
* Coders

A registry is comprised of registered components with a hash of instances of each component.  Exporters and importers are hashed according to their MIME-type, others by a unique identifying key.

_in progress_

## Exporters

An Exhibit Exporter can take the existing selection of items and write in the desired output format.  New exporters should register with a particular MIME-type and provide a label for the exporter, along with at least three methods: `wrap`, to wrap the entire output (e.g., RDF/XML needs the entire graph to be wrapped in an `RDF` tag), `wrapOne`, to wrap one item in the output (e.g., comma-separated values should end with a newline `\n`), and `exportOne`, to reformulate data associated with one item out of the database and format it (e.g., tab-separated values being queried and placed in the correct tab-separated order).

### Constructor

```
Exhibit.Exporter(key, label, wrap, wrapOne, exportOne, [exportMany])
```

`type` can be any identifier; the MIME-type, when available, is a good choice.

`exportMany` is by default composed of `wrap`, `wrapOne`, and `exportOne` but can be overridden if the method of doing so should not rely on those three methods.

`wrap` should be a `function(string, database, [extra])` where the content, database, and any extra arguments in an array returning a properly formatted string.

`wrapOne` should be a `function(string, isFirst, isLast)` taking one item's content and two booleans for whether it's the first or last item in the set returning a properly formatted string.

`exportOne` should be a `function(itemID, database, [extra])` taking one item's identifier and its containing database, and any extra arguments in an array returning a properly formatted string.

`exportMany`, if provided, should be a `function(set, database, [extra])` taking an Exhibit.Set of identifiers, their containing database, and any extra arguments in an array returning the entire properly formatted content.

The constructor automatically registers the exporter with the Exhibit Registry.

### Example

```
var tsvWrap = function(contents, database) {
    return contents;
};
var tsvWrapOne = function(contents, first, last) {
    return contents + "\n";
};
var tsvExportOne = function(itemID, database) {
    // query database into item
    var vals = [];
    for (prop in item) {
        if (item.hasOwnProperty(prop)) {
            vals.push(item[prop]);
        }
    }
    return vals.join("\t");
};
My.Exporters.TSV = Exhibit.Exporter('text/tab-separated-values', 'Tab Separated Values Exporter',
    tsvWrap, tsvWrapOne, tsvExportOne);
```

## Importers

An Exhibit Importer processes data and passes back an object appropriate for loading into the database.

### Constructor

```
Exhibit.Importer(mimeType, loadType, process)
```

Where `loadType` is one of `get`, `jsonp`, or `babel`.  The `get` option will perform a basic XHR GET for a plain text document.

`process` should be a `function(string)` returning an object appropriate for the `Exhibit.Database.loadData` method.

## Facets

An Exhibit Facet restricts the viewable data set to only those items matching the facet expression and those viable values.  Facets are duck-typed and should provide the following methods:

* `create(configuration, containerElmt, uiContext)` returns Exhibit.Facet
* `createFromDOM(configElmt, containerElmt, uiContext)` returns Exhibit.Facet
* `configure(facet, configuration)`
* `dispose()`
* `hasRestrictions()` returns boolean
* `clearAllRestrictions()` returns Object
* `applyRestrictions(restrictions)`
* `setSelection(value, selected)`
* `setSelectMissing(selected)`
* `restrict(items)` returns Exhibit.Set
* `update(items)`
* `onUncollapse()`
* `initializeUI()`
* `filter(value, label, selectOnly)`

## Formatters

A formatter takes in a specific type of value and converts it to a string form appropriate for user viewing.

* `format(value, appender)` - The value is formatted and passed to appender, which manages coercing the formatted string into an output form.
* `formatText(value)` returning string

or

* `formatList(values, count, valueType, appender)` - Takes an Exhibit.Set of values and, depending on the valueType, passes them to the appender.

## Views

## Coders

An Exhibit Coder takes values and assigns them representations in a view (e.g., a color in a map).

* `create(configuration, uiContext)`
* `createFromDOM(configElmt, uiContext)`
* `dispose()`
* `translate(key, flags)` returns - Whatever the mapping, the coder returns the appropriate one for the value.
* `translateSet(keys, flags)` returns - Whatever the mapping, the coder returns the appropriate one given all the values are colocated (e.g., several items at one point on a map).
* `getOthersLabel()` returning a string
* `getMissingLabel()` returning a string
* `getMixedLabel()` returning a string

Additionally, depending on what the coder codes for, there are get{Others,Missing,Mixed}[Coding] methods.

## Widgets

An Exhibit Widget is a UI element on the page that is run off of the Exhibit templating language.  There is little that widgets share in common.

* `create(configuration, containerElmt, uiContext)`
* `initializeUI()`
* `dispose()`
