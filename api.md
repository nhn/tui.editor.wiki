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
* moveCursorToEnd: 에디터 컨텐츠의 맨끝으로 스크롤및 커서이동한다.
* moveCursorToStart: 에디터 컨텐츠의 맨 처음으로 스크롤및 커서이동한다.
* on: 이벤트핸들러와 핸들러평션을 파라메터로 넘겨 에디터 내부이벤트를 바인드 할수있습니다.
    * jQuery의 이벤트 네임스페이스와 동일하게 적용할수 있어 추후 특정 이벤트핸들러만 삭제할수있습니다(ex. change.dooray)
* off : 이벤트 핸들러를 제거합니다. 네임스페이스로 특정 이벤트 핸들러만 삭제할수있습니다
    * `editor.off("change")`: 모든 change이벤트 제거
    * `editor.off("change.dooray")`: dooray라는 네임스페이스가 있는 change이벤트만 제거
    * `editor.off(".dooray")`: 모든 이벤트의 ".dooray"네임스페이스를 가진 핸들러제거
* remove: 에디터를 제거합니다

## Events

* change: 에디터의 컨텐츠가 변경되면 발생
* changeMode: 에디터 모드가 변경되는 발생
* stateChange: 커서상의 위치에 해당하는 컨텐츠의 종류가 변경되면 발생(bold, italic)
* keyMap: 에디터상에서 입력되는 키조합관련 이벤트를 발생한다.('SHIFT+CTRL+A' 이런식의 키입력 데이터를 얻을수 있다)
* removeEditor: 에디터의 remove 메소드가 실행될때 발생
* click
* keydown, keyup
* focus
* blur
* show
* hide

## 커스텀 렌더러의 적용

marked를 확장해 HTML을 렌더링을 다르게 하고 싶다면 tui.Editor.markedRenderer를 이용해서 확장하세요.

``` javascript

tui.Editor.markedRenderer.table = function() {
    // your codes here
}

```
