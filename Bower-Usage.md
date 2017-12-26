### Install
```sh
bower install --save tui-editor
```

### Editor
#### Dependencies
ToastUI Editor requires jquery, codemirror, squire-rte, markdownit, toMark, highlightjs and tui-code-snippet as dependencies to work.
```html
<head>
...
<script src="../bower_components/jquery/dist/jquery.js"></script>
<script src='../bower_components/markdown-it/dist/markdown-it.js'></script>
<script src="../bower_components/toMark/dist/toMark.js"></script>
<script src="../bower_components/tui-code-snippet/dist/tui-code-snippet.js"></script>
<script src="../bower_components/codemirror/lib/codemirror.js"></script>
<script src="../bower_components/highlightjs/highlight.pack.js"></script>
<script src="../bower_components/squire-rte/build/squire-raw.js"></script>
<script src="../bower_components/tui-editor/dist/tui-editor-Editor.js"></script>
<link rel="stylesheet" href="../bower_components/codemirror/lib/codemirror.css">
<link rel="stylesheet" href="../bower_components/highlightjs/styles/github.css">
<link rel="stylesheet" href="../bower_components/tui-editor/dist/tui-editor.css">
<link rel="stylesheet" href="../bower_components/tui-editor/dist/tui-editor-contents.css">
...
</head>
```

#### HTML
Plance a `<div></div>` where you want ToastUI Editor rendered.
```html
<body>
...
<div id="editSection"></div>
...
</body>
```

#### javascript
Initialize editor with options you want. Find out more options in [here](https://nhnent.github.io/tui.editor/api/latest/ToastUIEditor.html#ToastUIEditor)
```javascript
  var editor = new tui.Editor({
    el: document.querySelector('#editSection'),
    initialEditType: 'markdown',
    previewStyle: 'vertical',
    height: '300px'
  });
```
or you can use jquery plugin.
```javascript
$('#editSection').tuiEditor({
  initialEditType: 'markdown',
  previewStyle: 'vertical',
  height: '300px'
});
```

#### options
* **height**: editor's height. px in string or auto ex) `300px` | `auto`
* **initialValue**: editor's initial value.
* **initialEditType**: initial editor type `markdown` | `wysiwyg`
* **previewType**: markdown editor's preview style `tab` | `vertical`

Find out more options [here](https://nhnent.github.io/tui.editor/api/latest/ToastUIEditor.html#ToastUIEditor)

### Viewer
**Beware** ToastUI Editor respects *CommonMark* and *GFM*. So **you may not need a viewer** if you don't use extensions. Please consider to use [markdownit](https://github.com/markdown-it/markdown-it) as a viewer.

Check out [here](https://github.com/nhnent/tui.editor/blob/production/demo/demo-plantuml-viewOnly.html) to learn about ToastUI Editor Viewer if you want extensions.
