# Component Overview

The following describes each major component in Exhibit and how they tie together.

## DOM based creation

Two methods for creating every component are required, either from the DOM or from JS objects.  The JS object methods are fairly theoretical and are not used within Exhibit itself, but if you need to write an extension that doesn't or can't make its components DOM based, there is a way.  Do note, however, that many components use jQuery events to bind and trigger with, and jQuery requires the DOM to do so.

## Collections

Collections sit atop the database as a defined subset of items from within the database.  There is likely no need to know about implementing a collection, but its exposed API is extremely important for any other component.  Collections can mask much of the database operation but familiarity with the DB API is still necessary for writing collection-based extensions.  Facets and views and some widgets require collection knowledge.

## UI

## Facets

Exhibit Facets are primarily associated with Collections and UI.  They can make use of a Facet Cache to pregenerate an index evaluating the facet expression against the collection in the database.  This masks the need to know much about the database API, though some, usually dealing with object retrieval for a subject-property, is needed.   A Facet builds its own UI, interprets UI interaction for UI changes, interprets interaction for building facet restrictions, notifies its collection of any changes, and listens to the collection for any changes there.  In this sense, facets are inextricably tied to collections; in fact, a collection can act as a facet for another collection.

They implement four main methods for modifying the view: hasRestrictions, applyRestrictions, restrict, and clearAllRestrictions.  They implement one main method for taking instruction from the collection: update.

Collections and facets communicate in terms of Sets.  The collection begins with an initial set of items, and the facet begins with an initial set of valid values and a default set of selected values, empty by default, where applicable (search, eg, does not fit this paradigm). Changes to the facet add or remove from its selected value set, including the special case of missing values.  The facet can answer for which items match its own restriction, passing the Set of matching items back to the collection.  The collection takes all facet responses, then passes the Set of all matched items to all restrictions back to each facet, which update their UI accordingly.

Facets do state-changing actions through the History module to enable undo and redo features.  UI should register interactions through jQuery to capture actions and pass them through.

There are some helper functions, especially Facet Utilities, but because facets can range so widely - the ListFacet, TextSearchFacet, range-based facets - much of the heavy lifting must be written into the facet implementation.

## View Panel

The view panel provides UI for selecting a view.  It is associated with a collection.  There is likely little need to implement the view panel, and its one method of interaction is to switchView based on the index of the view.

## Views

## Lenses

## Coordinators

## Coders

Coders bin object values according to their schema, providing users a potentially helpful visual classification for related items.  Color, size, and icon are provided by default.

## Formatters

Formatters take in something from the database, perhaps a set, an item, or a value, and put out a string according to the type of value being passed in.

## Widgets
 
Widgets are a miscellaneous category having little in common other than placing something in or modifying the UI.  They may be associated with a collection, like the CollectionSummaryWidget, or the Scissors, or they may not have anything to do with data at all, like the logo widget.  All of the UI generation, interaction, and any functional heavy lifting will be the responsibility of the widget, though there are UI helpers and probably functional helpers depending on its use.
