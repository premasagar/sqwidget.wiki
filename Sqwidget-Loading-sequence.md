This is a quick description of the loading and execution sequence of Sqwidget and widgets in a single page.

Loading and execution happens in the following order:

1. `sqwidget.js` loads. It can be loaded asynchronously if required.
1. Sqwidget object added to the global namespace.
1. Sqwidget looks for jQuery and loads it from google cdn if not already loaded.
1. If the global config setting `automatic` is `true`, then sqwidget searches for any widgets in the page. These are identified by looking for any `<div data-sqwidget="..."></div>` elements in the page.  Note, if not set to automatic, see below for how to make things start.
1. Sqwidget reads `src:` attributes from `data-sqwidget` attributes in embed divs.
1. Sqwidget loads widget source files
1. Style elements extracted from sources and added to the page head
1. Controller scripts extracted from sources
1. Templates (sub-templates) extracted from each widget source source
1. Controller scripts executed -- allowing registration of plugin dependencies using widget.config({});
1. template dependencies are registerd and loading starts
1. template controller registration is done (widget.ready, widget.loading, widget.error are registered)
1. if widget.loading defined, then this is executed, or if there is a template with id='loading' that is loaded into the whole widget
When all dependencies are loaded for a particular widget:
1. `widget.ready()` is run
