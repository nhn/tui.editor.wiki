## Set up

You need load all dependencies and CSS file to use Editor.
에디터를 정상적으로 사용하기 위해서는 디펜던시를 가지고 있는 자바스크립트들과 css들도 같이 로드가 되어야합니다.

javascript files

- jquery/dist/jquery.js
- tui-code-snippet/code-snippet.js
- marked/lib/marked.js
- toMark/dist/toMark.js
- codemirror/lib/codemirror.js
- highlightjs/highlight.pack.js
- squire-rte/build/squire.js
- tui-editor/dist/tui-editor.min.js

css files

- codemirror/lib/codemirror.css
- highlightjs/styles/github.css
- tui-editor/dist/tui-editor.css
- tui-editor/dist/tui-editor-contents.css

`tui-editor.contents.css` is define content's style of WYSIWYG Editor and Markdown Preview. It applied both WYSIWYG Editor and Markdown Preview.
You can modify tui-editor.contents.css what you want. That applied too ViewOnly mode's contents style.

tui-editor.contents.css는 wysiwyg에디터나 마크다운 Preview에서 보여지는 컨텐츠의 스타일입니다.
필요한 대로 서비스 별로 수정 할 수 있으며 viewOnly모드에서 에디터 컨텐츠를 보여줄때도 같은 스타일이 적용됩니다.

``` html
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title>DEMO</title>
    <script src="bower_components/jquery/dist/jquery.js"></script>
    <script src="bower_components/tui-code-snippet/code-snippet.js"></script>
    <script src="bower_components/marked/lib/marked.js"></script>
    <script src="bower_components/toMark/dist/toMark.js"></script>
    <script src="bower_components/codemirror/lib/codemirror.js"></script>
    <script src="bower_components/highlightjs/highlight.pack.js"></script>
    <script src="bower_components/Squire/build/squire-raw.js"></script>
    <script src="bower_components/tui-editor/dist/tui-editor.min.js"></script>
    <link rel="stylesheet" href="bower_components/codemirror/lib/codemirror.css">
    <link rel="stylesheet" href="bower_components/highlightjs/styles/github.css">
    <link rel="stylesheet" href="bower_components/tui-editor/dist/tui-editor.css">
    <link rel="stylesheet" href="bower_components/tui-editor/dist/tui-editor-contents.css">
</head>
<body>
<div id="editSection"></div>
<script>
    $('#editSection').tuiEditor({
        initialEditType: 'markdown',
        previewStyle: 'vertical',
        height: 300
    });
</script>
</body>
</html>
```

Create TUI Editor instance with jQuery plugin style or use tui.Editor.factory method.
제이쿼리 플러그인 스타일로 에디터를 생성 할 수 있지만 네임스페이스를 통해 직접 생성도 가능합니다.

``` javascript
var editor = tui.Editor.factory({
    el: $('#editSection'),
    initialEditType: 'markdown',
    previewStyle: 'vertical',
    height: 300
});
```

## Options

* viewOnly: {boolean}
    * Create Editor with ViewOnly mode when parameter equals true. render Markdown to HTML  true가 넘겨지면 렌더링만 가능한 뷰모드로 에디터를 생성합니다. 마크다운을 html로 렌더링합니다.
* initialEditType: 'markdown' || 'wysiwyg'
    * Initialize Editor with 'markdown' or 'wysiwyg' mode   'markdown'과 'wysiwyg'둘중 하나를 선택해서 에디터를 시작합니다.
* previewStyle: 'tab' || 'vertical'
    * In markdown case, displaying style option for preview pane and edit pane tab-style or vertical split mode    마크다운의 경우 preview pane과 edit pane을 2단으로 보여줄지 tab형식으로 보여줄지를 정하는 옵션입니다.
* height: {number} || 'auto'
    * Set fixed height of content area   에디팅영역의 기본 높이를 결정합니다.
    * 'auto' means expand editor height content relatively  'auto'인 경우 컨텐츠에 따라서 에디터가 늘어납니다.
* events: {object}
    * Bind event listener to Editor internal event   에디터에서 발생하는 이벤트에 리스너를 바인드 합니다.
    * You can checkout `Event` part to `Event` details 이벤트 관련정보는 이벤트 파트 확인
* exts: [string]
    * define your extensions with array 사용할 익스텐션들을 배열로 지정합니다.
    * built-in extensions
        * scrollFollow: In Markdown Editor, for auto scroll preview pane at current editing area   마크다운 에디터에서 프리뷰영역이 에디팅 영역의 스크롤을 따라갑니다..
        * colorSyntax: for use syntax coloring 컬러를 사용할수 있게합니다.
* hooks: {object}
    * register hook functions for bind Editor and your service   에디터 내부와 서비스와 연동할때 필요한 훅 함수들을 등록합니다.
    * addImageBlobHook : upload image file to server with file blob (Base64 encoded)    파일 blob을 이용해 이미지를 서버에 업로드합니다.(이미지 서버 연동 파트 확인)

## Upload image to image server 이미지 서버 연동
You can use `addImageBlobHook` with file blob for upload image file to image server.
Checkout some detail for image server for 'Handling the upload process for a file' part [Here](https://developer.mozilla.org/en/docs/Using_files_from_web_applications)

addImageBlobHook을 이용해서 이미지 파일을 blob으로 전달받아서 연동합니다.
블롭을 통한 이미지 서버 연동은 [여기](https://developer.mozilla.org/en/docs/Using_files_from_web_applications)의 Handling the upload process for a file파트를 참조해주세요

``` javascript
    hooks: {
        'addImageBlobHook': function(blob, callback) {
            //run callback after server  이미지 블롭을 이용해 서버 연동 후 콜백실행
            //callback('이미지URL');
        }
    }
```
