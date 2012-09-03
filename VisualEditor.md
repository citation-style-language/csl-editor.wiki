# Visual Editor

This is by far the most complicated page of the four.

## Important modules

`CSLEDIT_VisualEditor`

`CSLEDIT_controller`


`CSLEDIT_data`


`CSLEDIT_schema`




- Within the webpage, execute this code:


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

				// access the current style contents using:
				// var code = cslEditor.getCslCode();
			},
			// override the default initial style of APA with this:
			//initialCslCode : "<style>this style is not valid!</style>",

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
