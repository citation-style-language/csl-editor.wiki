# Visual Editor

This is by far the most complicated page of the four.

## How to use

This is the most basic javascript needed to use the Visual Editor.

```javascript
		require.config({
			baseUrl: "..", // should be the path to cslEditorLib/
			urlArgs : "bust=$GIT_COMMIT"
		});
		requirejs(['src/config'], function (config) {
			require(['src/VisualEditor'], function (CSLEDIT_VisualEditor) {
				var cslEditor = new CSLEDIT_VisualEditor('#visualEditorContainer', { /* options go here */ });
			});
		});
```

Most of this is essential boilerplate code needed for RequireJS, the interesting bit is this:

```javascript
			require(['src/VisualEditor'], function (CSLEDIT_VisualEditor) {
				var cslEditor = new CSLEDIT_VisualEditor('#visualEditorContainer', { /* options go here */ });
			});
```

This instantiates a `CSLEDIT_VisualEditor`, the arguments are:

1. The CSS selector of the div that you want the editor to go inside, it's CSS must specify a minimum width and height which it will expand to fill.
2. Options to customise the editor, [see here for all possible options](MISSING).

## Bare-bones example

A very basic example of it's use is the [bare-bones example Visual Editor page](https://github.com/citation-style-editor/csl-editor/blob/master/pages/exampleVisualEditor.html).

## Reference implementation

See the relevant files in the reference implementation for a more complete example:

- [visualEditor/index.php](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/visualEditor/index.php)
- [src/visualEditorPage.js](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/src/visualEditorPage.js)

## Configuration Options

Here's an example containing the complete list of options for the Visual Editor.

```javascript
	var cslEditor = new CSLEDIT.VisualEditor("#visualEditorContainer", {
		// The name of the load style menu item
		loadCSLName : "Load Style from Ref Manager",

		// Your function to load a CSL file into the editor
		loadCSLFunc : function () {
			alert("Loading a blank CSL style");
			cslEditor.setCslCode("<style><info /><citation><layout /></citation><bibliography><layout /></bibliography></style>");
		},

		// The name of the save/export style menu item
		saveCSLName : "Save Style to Ref Manager",

		// Your function to save/export a style out of the editor
		saveCSLFunc : function (cslCode) {
			alert("Save function not implemented");
		},

		onChange : function () {
			// this is called after every style edit.

			// you can access the current style contents using:
			var code = cslEditor.getCslCode();
		},
		
		// override the default initial style of APA with this:
		initialCslCode : "<style>this style is not valid!</style>",

		// each example reference follows the csl-data.json schema, but doesn't require the 'id' propery
		// (see https://github.com/citation-style-language/schema/blob/master/csl-data.json)
		exampleReferences : [
			{type:"article", title:"Article Title", author:"An Author", date:"2010"},
			{type:"book", title:"Book Title", author:"Another Author", date:"2000"}
		],

		// a list of the references to appear in each citation
		exampleCitations : [[0,1], [1]],

		onLoaded : function () {
			// do stuff after the UI has finished initializing
		}
	});
```


## Important modules

`CSLEDIT_VisualEditor`

`CSLEDIT_controller`

`CSLEDIT_data`


`CSLEDIT_schema`


