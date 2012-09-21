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

Most of this is boilerplate needed for RequireJS, the interesting line is this:

```javascript
	var cslEditor = new CSLEDIT_VisualEditor('#visualEditorContainer', { /* options go here */ });
```

This sets up the Visual Editor within the `#visualEditorContainer` div. See the 'Full configuration options' example below to see all possible options.

The Visual Editor uses persistent storage in the browser to retain state, see [[Storage]].

## Bare-bones example

A very basic example of it's use is the [bare-bones example Visual Editor page](https://github.com/citation-style-editor/csl-editor/blob/master/pages/exampleVisualEditor.html).

## Reference implementation

See the relevant files in the reference implementation for a more complete example:

- [visualEditor/index.php](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/visualEditor/index.php)
- [src/visualEditorPage.js](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/src/visualEditorPage.js)

## Full configuration options example

Here's an example containing the complete list of options for the Visual Editor.

```javascript
	var cslEditor = new CSLEDIT.VisualEditor("#visualEditorContainer", {
		// The name and function of the load style menu item
		loadCSLName : "Load Style from Ref Manager",
		loadCSLFunc : function () {
			alert("Loading a blank CSL style");
			cslEditor.setCslCode("<style><info /><citation><layout /></citation><bibliography><layout /></bibliography></style>");
		},

		// The name and function of the save/export style menu item
		saveCSLName : "Save Style to Ref Manager",
		saveCSLFunc : function (cslCode) {
			alert("Save function not implemented");
		},

		// Name and function of the load from URL menu item
		loadStyleFromUrlName : "Load Style From URL",
		loadStyleFromUrlFunc : function () {
			alert("Load from URL not implemented");
		},

		// this is called after every style edit
		onChange : function () {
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

## Interacting with the editor after instantiation

_Tip: wait until it's loaded before doing anything, you can tell this by adding an `onLoaded` callback in the constructor options_

### Simple API

This is a currently limited set of the following helper functions:

```javascript
	function setCslCode(cslCode)
```
This changes the CSL style code to `cslCode`.

If the return value contains `error` then an error occured - inspect the `error` object contents for more information.

```javascript
	function getCslCode()
```
This gets the current CSL style code.

```javascript
	function getStyleName()
	function getStyleId()
	function setStyleId(styleId)
```
Pretty self explanatory.

```javascript
	function conformStyleToRepoConventions()
```
This checks if the style title, style ID, and rel=self link are consistent with the convention used for new styles in the [CSL styles repo](https://github.com/citation-style-language/styles).

If they are not consistent, it will prompt the user to change them.

If the style name matches an already existing style, it will prompt the user to continue.

The return value will be false if the user doesn't wish to continue after prompting, true otherwise.

### The internal API

To use the internal API functions, you need to require the appropriate module(s) first.

Here are a couple of examples, they will work if you load the Visual Editor page and paste into the Chrome's Developer Tools console. Please browse the source code to learn more, there are plenty of comments to help you there.

#### Reading the style contents

```javascript
// note: src/dataInstance -> CSLEDIT_data is the only exception to 
//       the convention that the variable name always matches the 
//       module source code name, mainly because src/Data.js and 
//       src/data.js are the same file on windows
require(['src/dataInstance'], function (CSLEDIT_data) {
	// display the list of style authors and contrubutors
	var styleInfoAuthors = CSLEDIT_data.getNodesFromPath('style/info/author');

	$.each(styleInfoAuthors, function (i, authorNode) {
		// the style/author node contains child nodes with textValues

		$.each(authorNode.children, function (i, authorChildNode) {
			// authorChildNode.name can be one of
			// - name
			// - email
			// - uri
			console.log("author " + authorChildNode.name + ": " + authorChildNode.textValue);
		});
	});

	// get all text nodes within the root of a macro node
	var textNodesInMacro = CSLEDIT_data.getNodesFromPath("style/macro/text");

	$.each(textNodesInMacro, function (i, node) {
		console.log("text node " + i + " has cslId: " + node.cslId);
	});
});
```

#### Changing the style

**IMPORTANT:** All style changes must go through `src/controller` if the Visual Editor UI is running.

```javascript
require(['src/controller'], function (CSLEDIT_controller) {
	// There are only 5 possible commands to alter a style:

	// - addNode
	// - removeNode
	// - amendNode
	// - moveNode
	// - setCslCode

	// Use CSLEDIT_controller.exec(commandName, argumentList) to issue commands

	// See the corresponding function definition in 'src/Data' for the arguments in argumentList

	// add an empty macro node
	CSLEDIT_controller.exec("addNode", [0, "last", {name: "macro"}]);

	// add a contributor to the 'style/info' node
	var styleInfoNode = CSLEDIT_data.getNodesFromPath('style/info')[0];
	CSLEDIT_controller.exec('addNode', [styleInfoNode.cslId, "last", {
		name : "contributor",
		attributes : [],
		children : [
			{
				name : "name",
				textValue : name,
				attributes : [],
				children : []
			},
			{
				name : "uri",
				textValue : "<?php echo $_SESSION['profile_url'];?>",
				attributes : [],
				children : []
			}
		]
		}
	]);

	// To undo the last command
	CSLEDIT_controller.undo();

	// To redo the command you just undid
	CSLEDIT_controller.redo();
});
```

#### Changing the example citations

Here's some code demonstrating how to alter the example inline citations.

```javascript
require(['src/exampleCitations'], function (CSLEDIT_exampleCitations) {
	// let's see the JSON data for first reference in example citation 0
	var referenceIndexes = CSLEDIT_exampleCitations.getReferenceIndexesForCitation(0);

	console.log("Citation 0 contains the following references:");
	$.each(referenceIndexes, function (i, referenceIndex) {
		var referenceData = CSLEDIT_exampleCitations.getReferences()[referenceIndexes[0]];
		console.log("reference " + i + " is " + JSON.stringify(referenceData)); 
	});

	// this resets the exampleCitations to the default ones
	// (either the ones in src/exampleData, or the ones specified in the CSLEDIT_VisualEditor options)
	CSLEDIT_exampleCitations.resetToDefault();

	// takes same input as the exampleReferences constructor option
	CSLEDIT_exampleCitations.setReferences([
		{
			title : "reference 1"
		},
		{
			title : "reference 2"
		}
	]);

	// Let's make citation 0 contain reference 0 only
	CSLEDIT_exampleCitations.setReferenceIndexesForCitation(0, [0]);

	// Let's make citation 1 contain references 0 and 1
	CSLEDIT_exampleCitations.setReferenceIndexesForCitation(1, [0, 1]);

	// Add a new reference to citation 2 (the 3rd one)
	CSLEDIT_exampleCitations.addReference(
		// argument 1 is a csl-data.json object
		// (see https://github.com/citation-style-language/schema/blob/master/csl-data.json)
		{
			title : "New reference",
			type: "article-journal"
		},
		// argument 2 (optional) is the index of the citation you want to add to
		2
	);
});
```

