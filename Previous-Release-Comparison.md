The following table compares feature gaps between Exhibit 3.0 and the previous release, Exhibit 2.2.0.  This list will be updated as gaps are addressed.

Some of the features are marked as "no plans to implement" which suggests interested parties may want to develop and deploy them as Exhibit 3.0 extensions.  They are likely to be too niche to include in the core of Exhibit 3.0, but discussion is welcome.

## General

The expression language remains the same.

The Exhibit attribute-based configuration has changed for HTML5.  A compatibility mode remains for Exhibits in XHTML files.  HTML5 does not support XML namespaces, providing a new custom attribute mode in its stead.  Moving from Exhibit 2.2.0 in XHTML to Exhibit 3.0 in HTML5 requires changing all attributes prefixed with `ex:` to be prefixed with `data-ex-` instead.  In addition, all capital letters within the attribute name should be converted to a hyphen and lower case, e.g., `ex:itemTypes` becomes `data-ex-item-types`.  The HTML5 data attribute API treats capitalization differently during document processing and when attribute access occurs, necessitating the change to hyphenation.

Anything used in a `rel` attribute has changed from using the `/` character to the `-` character.  The `/` usage is deprecated; it will still work now but will not in the future.  This mostly pertains to `<link rel="exhibit-data" ...>`.

Updated, native browser JSON libraries are now used.  These implement a much stricter implementation of the JSON specification.  A one off extension to [upgrade JSON](https://github.com/zepheira/exhibit3/issues/37) was added to the selection of Exhibit extensions.  Otherwise, you may need to run your existing Exhibit JSON through [JSONlint](http://jsonlint.com/) to re-qualify it for use with Exhibit 3.0.

Loading extensions should now be done using a `<link>` element instead of a `<script>` to allow Exhibit to load them in the right order.  For example, loading maps should be done with `<link rel="exhibit-extension" href="path/to/map/map-extension.js">`.

A new component, the control panel, was added to Exhibit 3.0 to contain Exhibit-wide widgets, like the new bookmarking widget.

You no longer need a `__history__.html` file to accompany your Exhibit files.

## Views

<table>
<thead>
  <tr>
   <th>Exhibit 2.2.0 feature</th>
   <th>Exhibit 3.0 status</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Tile</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Tabular</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Thumbnail</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Timeline Extension</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Map Extension</td>
    <td>Partially implemented<sup>1,2</sup></td>
  </tr>
  <tr>
    <td>Chart Extension</td>
    <td>Not yet implemented</td>
  </tr>
  <tr>
    <td>Timeplot Extension</td>
    <td>Not yet implemented</td>
  </tr>
  <tr>
    <td>Calendar Extension</td>
    <td>Not yet implemented</td>
  </tr>
  <tr>
    <td>Editing</td>
    <td>Hooks provided, view not yet implemented</td>
  </tr>
</tbody>
</table>

(1) The Map Extension no longer incorporates the OpenLayers or VirtualEarth, now Bing Maps, providers.  Interested parties should be able to review the Google Maps v2 and v3 provider scripts to see how to include a mapping provider.  Consider using MapQuest as a default tile service for OpenLayers.

(2) The Map Extension is designed to minimize dependence on the [SIMILE Painter](http://simile.mit.edu/repository/painter/trunk/) map [icon-generating service](http://service.simile-widgets.org/painter/).  However, using icons that would load images from a host remote to the page using Exhibit will require using Painter due to browser security.  For instance, if you were aiming to load images from Wikipedia into the map icons on your personally hosted Exhibit of architecture, you must either download and host the building images next to your Exhibit or settle for relying on the Painter service.  (The only case this isn't true is if the image host allows [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) requests from your host, but due to the way this fails if CORS is disallowed, it hasn't been integrated.)

## Facets

<table>
<thead>
  <tr>
   <th>Exhibit 2.2.0 feature</th>
   <th>Exhibit 3.0 status</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>List</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Cloud</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Text Search</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Numeric Range</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Alphabetic Range</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Hierarchical</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Slider</td>
    <td>See below<sup>1</sup></td>
  </tr>
  <tr>
    <td>Image</td>
    <td>No plans to implement</td>
  </tr>
</tbody>
</table>

(1) The Slider Facet can probably be better implemented using new elements available in HTML 5.  The pre-HTML 5 version may be made available as a backwards compatibility headed towards deprecation.  This will not take place during the initial phases of Exhibit 3.0 development.

## Exporters

<table>
<thead>
  <tr>
   <th>Exhibit 2.2.0 feature</th>
   <th>Exhibit 3.0 status</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Exhibit JSON</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>RDF/XML</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Semantic MediaWiki</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Tab-Separated Values</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>BibTeX</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Facet Selection URL</td>
    <td>Obsoleted by bookmarking system</td>
  </tr>
</tbody>
</table>

## Importers

<table>
<thead>
  <tr>
   <th>Exhibit 2.2.0 feature</th>
   <th>Exhibit 3.0 status</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Exhibit JSON</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Google Spreadsheet</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Generic JSONP Framework</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Babel-based<sup>1</sup></td>
    <td>Fully implemented<sup>2</sup></td>
  </tr>
  <tr>
    <td>Generic JSON Framework</td>
    <td>No plans to implement</td>
  </tr>
  <tr>
    <td>Generic XML Framework</td>
    <td>No plans to implement</td>
  </tr>
  <tr>
    <td>Generic HTML Table Framework</td>
    <td>No plans to implement<sup>3</sup></td>
  </tr>
  <tr>
    <td>RDFa</td>
    <td>No plans to implement<sup>4</sup></td>
  </tr>
</tbody>
</table>

(1) Babel-based importers include  BibTeX, Excel spreadsheet, Exhibit JSON, Exhibit page, JPEG, N3, RDF/XML, Tab-Separated Values.

(2) While fully implemented, users must now supply a Babel installation URL to their Exhibit in order to take advantage of Babel's import web service.  NB, public Babel services formerly provided by previous SIMILE project member organizations may be turned off in the future.

(3) The Exhibit 2.2.0 Generic HTML Table Framework for importing relied on an XPath content extractor built into Babel and faces the same Babel caveats for successfully running it.

(4) The RDFa importer loaded an externally hosted script from within itself.  This qualifies it for being an extension instead.

## Widgets

<table>
<thead>
  <tr>
   <th>Exhibit 2.2.0 feature</th>
   <th>Exhibit 3.0 status</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Toolbox</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Exhibit Logo</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Resizable Element</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Options</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Collection Summary</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Legend</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>Legend Gradient</td>
    <td>Fully implemented <sup>1</sup></td>
  </tr>
  <tr>
    <td>Bookmark</td>
    <td>New to Exhibit 3.0</td>
  </tr>
  <tr>
    <td>History Reset Development Tool</td>
    <td>New to Exhibit 3.0</td>
  </tr>
</tbody>
</table>

(1) NB to developers, the Legend Gradient widget should be rewritten.

## Localization

The localization system has changed significantly.  All locales require a new key-value set to work.  While all localizations have been converted to the new system, some new keys were introduced that could use some translation, and some of the old keys were never properly translated before.  While those cases will still display in English, please let us know if you can help provide a translation.

<table>
<thead>
  <tr>
   <th>Exhibit 2.2.0 locale</th>
   <th>Exhibit 3.0 status</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>English (en)</td>
    <td>Fully implemented</td>
  </tr>
  <tr>
    <td>French (fr)</td>
    <td>Fully converted</td>
  </tr>
  <tr>
    <td>German (de)</td>
    <td>Fully converted</td>
  </tr>
  <tr>
    <td>Spanish (es)</td>
    <td>Fully converted</td>
  </tr>
  <tr>
    <td>Dutch (nl)</td>
    <td>Fully converted</td>
  </tr>
  <tr>
    <td>Norwegian (no)</td>
    <td>Fully converted</td>
  </tr>
  <tr>
    <td>Swedish (sv)</td>
    <td>Fully converted</td>
  </tr>
</tbody>
</table>

More coming.
