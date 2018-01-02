## Loading Scripts
### Using bundler
If you are using webpack or rollup. require or import without assign it like below
```js
require('tui-editor/dist/tui-editor-extChart');
```
or in es6 syntax
```js
import 'tui-editor/dist/tui-editor-extChart';
```
The bundlers with tree-shaking enabled will eliminate the extensions if you assign a variable which won't be used. 

### Using bower or direct download
Add script tag right after editor script.
```html
<script src="./bower_components/tui-editor/dist/tui-editor-Editor.js"></script>
<script src="./bower_components/tui-editor/dist/tui-editor-extChart.js"></script>
```
## Enable Extension
Once you have loaded extensions via bundler or script tag, you should let editor know to enable the extensions.
Give `exts` option an string array. Each of the string should be a valid extension name.
```js
var editor = new Editor({
    el: document.querySelector('#editSection'),
    initialEditType: 'markdown',
    previewStyle: 'vertical',
    height: '300px',
    exts: ['chart', 'uml']
});
```

## UML
You can draw many kind of UML Diagram using [plantUML](http://plantuml.com/).
![image](https://user-images.githubusercontent.com/1215767/34478730-e1e3a648-efe5-11e7-9b54-685d8bd20e67.png)
Load script `'tui-editor/dist/tui-editor-extChart'` and enable uml plugin by `exts: ['uml']`
see example [here](https://nhnent.github.io/tui.editor/api/latest/tutorial-example08-uml.html)

## Chart
You can draw chart from TSV, CSV data format using [tui-chart](nhnent.github.io/tui.chart/latest)

![image](https://user-images.githubusercontent.com/1215767/34478882-bb25bc48-efe6-11e7-83fd-2da47107133d.png)

The code block format looks like this.

![image](https://user-images.githubusercontent.com/1215767/34479026-a0823ed8-efe7-11e7-9eb0-0d95664f8bae.png)
* data & option block separated by one or more blank lines
* data block come first, TSV, CSV or White-Space Separated Values
* option block follows, each option is [tui-chart](nhnent.github.io/tui.chart/latest) option in dot notation.

## ScrollSync

## Table