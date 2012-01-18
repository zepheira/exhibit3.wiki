Events are the best way to hook into Exhibit.  Events are based on jQuery, so you should be loading jQuery and assuming it exists when you write code bound to the hooks.  Exhibit won't load jQuery if it's already detected in the page.

## Locales 

All events are triggered on the document element.

`registerLocalization.exhibit` is triggered when enough of the system has loaded that it can deal with loading locales.  Exhibit listens to itself for this, but it is likely a low usage event.  This event sends an `Exhibit.Registry` as its only argument (a static component registry).

`registerLocales.exhibit` is triggered when the system is ready for locales to be registered (to tell the system they exist, loading is reserved for locales that match the user environment).  Locale loading (after registering) must complete before Exhibit can be run.  Exhibit listens to itself for this, but it is likely a low usage event.

`beforeLocalesRegistered.exhibit` is triggered by Exhibit's manifest of locales (`locales/manifest.js`) before registering any locales.  Hooking to this should provide sufficient time to register your own locale.  Exhibit does not listen for this at all.

`localesRegistered.exhibit` is triggered by Exhibit's manifest of locales after all have been registered.  Exhibit listens to itself for this to move to the locale selection phase.

`localeSet.exhibit` is triggered when the most appropriate locale has been chosen, but not loaded.  Exhibit listens for this to move into the locale loading phase.

`localeLoaded.exhibit` is triggered after the scripts defining a locale have been loaded (e.g., all have been fetched from the network).  Likely a low usage event.  Exhibit listens to itself for this.

## Pre-initialization / loading

All events are on the document object.

`loadExtensions.exhibit`

`scriptsLoaded.exhibit` is triggered after `localeLoaded.exhibit` is fired, clearing the way to start running Exhibit.  Exhibit listens to itself for this.

`registerStaticComponents.exhibit` is triggered to register importers, exporters, and localization (_so far_) with the system.  Any type of component that does not receive user interaction and essentially does not change regardless of data or browsing session can be loaded as a static component.  This event sends an `Exhibit.Registry` as its only argument.  Exhibit listens to itself for this to start registering static components.

`registerExporters.exhibit` is triggered during component registration to register exporters.  Add an exporter by listening for this event on document.  Exhibit listens to itself for this when registering its own native exporters.

`registerImporters.exhibit` is triggered during component registration to register exporters.  Add an importer by listening for this event on document.  Exhibit listens to itself for this when registering its own native exporters.

`registerJSONPImporters.exhibit`

`delayCreation.exhibit`

`delayFinished.exhibit`

## Initialazation

`registerComponents.exhibit` is triggered to register dynamic components that rely on the configuration, data, and browsing and possibly need to have state tracked in the history system.  This event sends an `Exhibit.Registry` as its only argument.  Exhibit listens to itself for this event in several places, like facets, views, etc.

`registerFacets.exhibit`

`exhibitConfigured.exhibit` is triggered when the Exhibit instance configuration (usually from DOM) is done.  This event sends an `Exhibit._Impl` as its only argument.  Exhibit listens to itself to start initializing the bookmark and history systems.

## UI / Dialogs

`error.exhibit`

`modelessCreated.exhibit` is triggered on the element by a child dialog whenever a modeless dialog is opened in the UI.  Exhibit listens to itself for this to register parent-child dialog relationships.

`modalSuperseded.exhibit` is triggered on the document whenever a modal dialog is opened in the UI, taking the focus from any other modal dialog.  Exhibit listens to itself for this to remove focus.

`cancelModeless.exhibit` is triggered when a document.body click is recorded and found to not be within the bounds of a modeless dialog, which will close that dialog.  Handlers bound to this event should unbind themselves as they conclude their handling phase.  Clicks within the dialog descendant of another modeless dialog will not close the parent dialog.

`cancelModal.exhibit` is triggered when a modal dialog is intentionally closed.  Exhibit listens to itself  for this to move any earlier modal dialog to the top of the focus.

`cancelAllModeless.exhibit` is triggered on document to close all modeless dialogs.  Exhibit listens to itself for this to close all modeless dialogs.

A modal dialog will bind a handler to all clicks on the document.body to prevent their firing anything on any other element, unbinding when the dialog is closed.

## Widget

`registerGeneratedContentExport.exhibit` _tentative_ Views should listen for this and respond with a function the Export widget can call to display the generated HTML contained in the view back to the user in the export dialog.  This event sends a `Function` as its only argument; the function takes the view's export function as its argument.  The `ToolboxWidget` sends for this event, views listen for it.

## Collections

All events are triggered on the document object, but this may change.  They make more sense being on the collection item.

`onItemsChanged.exhibit`

`onRootItemsChanged.exhibit`

## History

`importReady.exhibit` is sent by a component when it can take in the current history's state for itself.  The History utility will tell each component what to import when a state change is triggered, but not every component is immediately ready.  Exhibit listens to itself for this, especially in views.

## Database

All events are triggered on the document object.

`onBeforeLoadingTypes.exhibit`

`onAfterLoadingTypes.exhibit`

`onBeforeLoadingProperties.exhibit`

`onAfterLoadingProperties.exhibit`

`onBeforeLoadingItems.exhibit`

`onAfterLoadingItems.exhibit`

`onBeforeRemovingAllStatements.exhibit`

`onAfterRemovingAllStatements.exhibit`
