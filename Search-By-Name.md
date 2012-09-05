## Bare-bones example

A very basic example of it's use is the [bare-bones example Search by Name page](https://github.com/citation-style-editor/csl-editor/blob/master/pages/exampleSearchByName.html).

## Reference implementation

See the relevant files in the reference implementation for a more complete example:

- [searchByName/index.php](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/searchByName/index.php)
- [src/searchByNamePage.js](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/src/searchByNamePage.js)

## Full configuration options example

_Identical options to Search By Example_

```javascript
	var searchByName = new CSLEDIT_SearchByName($('#mainContainer'), {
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