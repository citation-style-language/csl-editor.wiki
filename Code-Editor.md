## Bare-bones example

A very basic example of it's use is the [bare-bones example Code Editor page](https://github.com/citation-style-editor/csl-editor/blob/master/pages/exampleCodeEditor.html).

## Reference implementation

See the relevant files in the reference implementation for a more complete example:

- [codeEditor/index.php](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/codeEditor/index.php)
- [src/codeEditorPage.js](https://github.com/citation-style-editor/csl-editor-demo-site/blob/master/src/codeEditorPage.js)

## Full configuration options example

```javascript
	var codeEditor = new CSLEDIT_CodeEditor('#codeEditorContainer', {
		initialCslCode : '<style>this style is not valid!</style>',
		onChange : function (cslCode) {
			// do something after each change
		}
	});
```

## Interacting with it once it's running

```javascript
	require(['src/dataInstance'], function (CSLEDIT_data) {
		// Get the current csl code:
		var cslCode = CSLEDIT_data.getCslCode();
		alert('CSL code: ' + cslCode);

		// Get the current style name
		var title = CSLEDIT_data.getNodesFromPath("style/info/title")[0].textValue;
		alert('Style Title: ' + title);
	});
```