## Install
TUI Editor 소스파일 및 dependency를 올바르게 관리하려면 [Bower](https://bower.io/)를 통해 다운로드해야 합니다.

참고 : [다운로드 및 설치](https://github.com/nhnent/tui.editor#downloadinstall)

## Set up

에디터를 정상적으로 사용하기 위해서는 디펜던시를 가지고 있는 자바스크립트들과 css들도 같이 로드가 되어야합니다.

javascript files

- jquery/dist/jquery.js
- tui-code-snippet/code-snippet.js
- markdown-it/dist/markdown-it.js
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

tui-editor.contents.css는 wysiwyg에디터나 마크다운 Preview에서 보여지는 컨텐츠의 스타일입니다.
필요한 대로 서비스 별로 수정 할 수 있으며 viewOnly모드에서 에디터 컨텐츠를 보여줄때도 같은 스타일이 적용됩니다.

``` html
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title>DEMO</title>
    <script src="bower_components/jquery/dist/jquery.js"></script>
    <script src="bower_components/tui-code-snippet/dist/tui-code-snippet.js"></script>
    <script src="bower_components/markdown-it/dist/markdown-it.js"></script>
    <script src="bower_components/to-mark/dist/to-mark.js"></script>
    <script src="bower_components/codemirror/lib/codemirror.js"></script>
    <script src="bower_components/highlightjs/highlight.pack.js"></script>
    <script src="bower_components/squire-rte/build/squire-raw.js"></script>
    <script src="bower_components/tui-editor/dist/tui-editor-Editor-all.min.js"></script>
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

제이쿼리 플러그인 스타일로 에디터를 생성 할 수 있지만 네임스페이스를 통해 직접 생성도 가능합니다.
``` javascript
var editor = tui.Editor.factory({
    el: document.getElementById('editSection'),
    initialEditType: 'markdown',
    previewStyle: 'vertical',
    height: 300
});
```

## Options

* viewOnly: {boolean}
    * true가 넘겨지면 렌더링만 가능한 뷰모드로 에디터를 생성합니다. 마크다운을 html로 렌더링합니다.
* initialEditType: 'markdown' || 'wysiwyg'
    * 'markdown'과 'wysiwyg'둘중 하나를 선택해서 에디터를 시작합니다.
* previewStyle: 'tab' || 'vertical'
    * 마크다운의 경우 preview pane과 edit pane을 2단으로 보여줄지 tab형식으로 보여줄지를 정하는 옵션입니다.
* height: {number} || 'auto'
    * 에디팅영역의 기본 높이를 결정합니다.
    * 'auto'인 경우 컨텐츠에 따라서 에디터가 늘어납니다.
* events: {object}
    * 에디터에서 발생하는 이벤트에 리스너를 바인드 합니다.
    * 이벤트 관련정보는 [이벤트 파트](#events) 확인
* exts: [string]
    * 사용할 익스텐션들을 배열로 지정합니다.
    * built-in extensions
        * scrollFollow: 마크다운 에디터에서 프리뷰영역이 에디팅 영역의 스크롤을 따라갑니다..
        * colorSyntax: 컬러를 사용할수 있게합니다.
* hooks: {object}
    * 에디터 내부와 서비스와 연동할때 필요한 훅 함수들을 등록합니다.
    * previewBeforeHook: 미리 보기를 표시하기 전에 후크 URL에 미리 보기를 제출합니다.
    * addImageBlobHook : 파일 blob을 이용해 이미지를 서버에 업로드합니다.(이미지 서버 연동 파트 확인)
* language: {string}, defualt: 'en_US'
	* 사용할 랭귀지셋을 선택합니다.
	* 기본 지원 언어
		* Korean('ko_KR')
		* English('en_US')
		* Chinese('zh_CH')
		* Japanese('ja_JP')
                * Nederlands('nl_NL')
	* 인터페이스를 통해 랭귀지를 추가하거나 확장할 수 있습니다.(하단 API파트 참조)

## 이미지 서버 연동
addImageBlobHook을 이용해서 이미지 파일을 blob으로 전달받아서 연동합니다.
블롭을 통한 이미지 서버 연동은 [여기](https://developer.mozilla.org/en/docs/Using_files_from_web_applications)의 Handling the upload process for a file파트를 참조해주세요
``` javascript
    hooks: {
        'addImageBlobHook': function(blob, callback) {
            //이미지 블롭을 이용해 서버 연동 후 콜백실행
            //callback('이미지URL');
        }
    }
```

## API
``` javascript
editor.setValue('# Hello');
editor.on('focus', handler);
editor.off('focus');

//Using jQuery plugin interface
$('#editSection').tuiEditor('setValue', '# Hello');
$('#editSection').tuiEditor('on', 'focus');
$('#editSection').tuiEditor('off', 'focus');
```
* focus: 에디터에 포커스를 줍니다.
* hide: 에디터를 숨깁니다.
* show: 에디터를 보입니다.
* getValue: 입력된 마크다운 컨텐트를 가져옵니다.
* setValue: 에디터에 마크다운 컨텐트를 셋팅합니다.
* changeMode: 에디터의 타입을 변경한다("wysiwyg", "markdown")
* contentHeight: 에디터의 컨텐트 영역의 높이값을 인자로 넘겨 지정하거나 현재의 높이값을 반환합니다
* moveCursorToEnd: 에디터 컨텐츠의 맨끝으로 스크롤및 커서 이동합니다.
* moveCursorToStart: 에디터 컨텐츠의 맨 처음으로 스크롤및 커서 이동합니다.
* on: 이벤트핸들러와 핸들러평션을 파라메터로 넘겨 에디터 내부이벤트를 바인드 할수있습니다.
    * jQuery의 이벤트 네임스페이스와 동일하게 적용할수 있어 추후 특정 이벤트핸들러만 삭제할수있습니다(ex. change.dooray)
* off : 이벤트 핸들러를 제거합니다. 네임스페이스로 특정 이벤트 핸들러만 삭제할수있습니다
    * `editor.off("change")`: 모든 change이벤트 제거
    * `editor.off("change.dooray")`: dooray라는 네임스페이스가 있는 change이벤트만 제거
    * `editor.off(".dooray")`: 모든 이벤트의 ".dooray"네임스페이스를 가진 핸들러제거
* remove: 에디터를 제거합니다
* i18n.setLang: 랭귀지를 추가하거나 기존 내용의 일부를 변경합니다.
	* `editor.i18n.setLang('en_US', {'Headings': 'Titles'})`
	* 랭귀지셋 목록은 [examples](https://github.com/nhnent/tui.editor/tree/master/src/js/langs)을 참고하세요


## Events

* change: 에디터의 컨텐츠가 변경되면 발생
* changeMode: 에디터 모드가 변경되는 발생
* stateChange: 커서상의 위치에 해당하는 컨텐츠의 종류가 변경되면 발생(bold, italic)
* keyMap: 에디터상에서 입력되는 키조합관련 이벤트('SHIFT+CTRL+A' 이런식의 키입력 데이터를 얻을수 있습니다.)
* removeEditor: 에디터의 remove 메소드가 실행될때 발생
* click
* keydown, keyup
* focus
* blur
* show
* hide

## 커스텀 렌더러의 적용

Markdown-it의 기본 HTML 렌더링과 다르게 렌더링 하고 싶다면, 에디터의 Markdown renderer인 `tui.Editor.markdownItRenderer`를 이용해서 확장할 수 있습니다.


1. `tui.Editor.markdownitHighlight.ruler`의 property를 이용해서 rendering rule을 바꾸거나 전, 후 처리로 등록할 수 있습니다.
    - [참고 : markdown-it.ruler](https://markdown-it.github.io/markdown-it/#Ruler)
2. `tui.Editor.markdownitHighlight.use()`에 만든 인자를 넘겨서 사용자 plugin을 추가할 수 있습니다.

``` js
const table = function(state, startLine, endLine, silent) {
    // your renderer codes here
};

const taskList = function(markdownit) {
    // your plugin codes here
};

tui.Editor.markdownitHighlight.ruler.at('table', table, [......]);  //replace rule which has name property of 'table'

tui.Editor.markdownitHighlight.use(taskList); 
```

