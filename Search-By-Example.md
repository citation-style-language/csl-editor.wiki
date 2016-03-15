## Bare-bones example

A basic example of it's use is the [bare-bones example Search by Example page](https://github.com/citation-style-editor/csl-editor/blob/master/pages/exampleSearchByExample.html).

## Reference implementation

See the relevant files in the reference implementation for a more complete example:

- [searchByExample/index.html](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/searchByExample/index.html)
- [src/searchByExamplePage.js](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/src/searchByExamplePage.js)

## Full configuration options example

_Identical options to Search By Name_

```javascript
	var searchByExample = new CSLEDIT_SearchByExample($('#mainContainer'), {
		// If this isn't present - the "Edit" buttons won't appear
		editStyle_func : function (styleId) {
			// do something with the styleId
		},

		// If this isn't present, the "View Code" buttons won't appear
		viewCode_func :	function (styleId) {
			// do something with the styleId
		},

		// If this isn't present, the "Install" buttons won't appear
		installStyle_func : function (styleId) {
			// do something with the styleId
		}
	});
```