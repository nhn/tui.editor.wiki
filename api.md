## API

``` javascript
//아래와 같이 일반적인 jQuery 플러그인 인터페이스를 이용합니다.

$('#editSection').tuiEditor('focus');

var content = $("#editSection").tuiEditor("getValue");

$("#editSection").tuiEditor("setValue", "# Hello!!");
```

* focus: 에디터에 포커스를 줍니다.
* hide: 에디터를 숨깁니다.
* show: 에디터를 보입니다.
* getValue: 입력된 마크다운 컨텐트를 가져옵니다.
* setValue: 에디터에 마크다운 컨텐트를 셋팅합니다.
* changeMode: 에디터의 타입을 변경한다(인자로는 wysiwyg과 markdown)
* contentHeight: 에디터의 컨텐트 영역의 높이값을 인자로 넘겨 지정하거나 현재의 높이값을 반환합니다
* moveCursorToEnd: 에디터 컨텐츠의 맨끝으로 스크롤및 커서이동한다.
* moveCursorToStart: 에디터 컨텐츠의 맨 처음으로 스크롤및 커서이동한다.
* on: 이벤트핸들러와 핸들러평션을 파라메터로 넘겨 에디터 내부이벤트를 바인드 할수있습니다.
    * jQuery의 이벤트 네임스페이스와 동일하게 적용할수 있어 추후 특정 이벤트핸들러만 삭제할수있습니다(ex. change.dooray)
    * event목록
        * load: 에디터가 정상적으로 설치된후 발생
        * change: 에디터의 컨텐츠가 변경되면 발생
        * changeMode: 에디터 모드가 변경되는 발생
        * stateChange: 커서상의 위치에 해당하는 컨텐츠의 종류가 변경되면 발생(bold, italic)
        * focus
        * blur
        * show
        * hide
        * keyMap: 에디터상에서 입력되는 키조합관련 이벤트를 발생한다.('SHIFT+CTRL+A' 이런식의 키입력 데이터를 얻을수 있다)
* off : 이벤트 핸들러를 제거합니다. 네임스페이스로 특정 이벤트 핸들러만 삭제할수있습니다
    * "change"와 실행시 모든 change이벤트 제거 "change.dooray"는 dooray라는 네임스페이스가 있는 change이벤트만 제거 ".dooray"는 모든 이벤트의 ".dooray"네임스페이스를 가진 핸들러제거

``` javascript
$('#editSection').tuiEditor('on', 'load', handler);
$('#editSection').tuiEditor('on', 'load.dooray', handler);
$('#editSection').tuiEditor('off', '.dooray', handler);
$('#editSection').tuiEditor('off', 'load.dooray', handler);
```

## Extension API

### mark
텍스트 셀렉션 기준의 마커를 추가하거나 관리하여 사용자 UI와 연동할 수 있습니다..
demo-marker.html과 demo-viewOnlyMarker.html를 참조하세요.

* setValueWithMarkers(마크다운, 마커데이터): 에디터에 텍스트를 셋팅하면서 해당컨텍스트의 마커데이터를 복구합니다. 마커데이터는 exportMarkers로 얻어진 데이터입니다.

``` javascript
$('#editSection').tuiEditor('setValueWithMarkers', '# TEXT', 마커데이터);
```

* addMarker(아이디): 에디터의 현재 셀렉션에 마커를 삽입합니다. 마커를 구별할 아이디를 입력합니다, 마커의 정보가 담긴 객체가 리턴됩니다.

``` javascript
var marker = $('#editSection').tuiEditor('addMarker', 'm1');
```

* selectMarker(아이디): 마커의 셀렉션을 생성합니다.
* clearSelect(): 셀렉션을 취소합니다.
* exportMarkers(): 현 컨텐츠의 마커정보를 저장하기위해 모든 마커의 JSON데이터를 받습니다
* getMarker(아이디): 특정 아이디의 마커 정보를 얻습니다.
* getMarkersAll(): 모든 마커정보를 얻습니다.
* removeMarker(아이디): 마커를 삭제합니다., 삭제된 마커정보가 리턴됩니다
* 이벤트
    * markerUpdated: 마커의 위치가 업데이트되거나 추가되면 이벤트가 발생합니다. 인자로 모든 마커정보가 넘어갑니다

## 커스텀 렌더러의 적용
marked를 확장해 추가적인 마크다운을 삽입하고자 한다면 tui.Editor.markedRenderer를 이용해서 확장하세요.
에디터에서 사용하는 렌더러입니다. 덮어쓰지 말고 확장해서 사용해주세요

