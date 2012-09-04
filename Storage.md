## Data storage

All user data and settings are stored within the browser on the user's local machine, so the server can be completely stateless.

The `src/storage` module wraps [localStorage](https://developer.mozilla.org/en-US/docs/DOM/Storage#localStorage) to provide persistent storage for the editor. The different pages use the storage as follows:

**Search by Name** and **Search by Example**
- Not used in the core library, although the [reference implementation](https://github.com/citation-style-editor/csl-editor-demo-site) uses it when the `Edit` button is pressed to store the CSL style before opening the Visual Editor page.

**Visual Editor**
- The CSL style
- The example citations
- An alternative CSL schema (experimental: you can set an alternative schema on the [settings page] (https://github.com/citation-style-editor/csl-editor/blob/master/pages/settings.html))
- The state of the layout panes

**Code Editor**
- The CSL style
- The example citations

You can view and reset the current local storage from the [settings page](https://github.com/citation-style-editor/csl-editor/blob/master/pages/settings.html).
