# CodeMirror의 addon 적용 및 사용
## 1. load addon files
Codemirror에서 Fold gutter와 Folding 기능을 사용하려면, CodeMirror 패키지의 `addon/fold/` 하위의 `foldgutter.js`, `foldcode.js`, `foldgutter.css`와 사용하고자 하는 fold feature를 페이지에 load 해야 한다.

예를 들어, Markdown 모드에서 heading fold를 활성화하려면 `foldgutter.js`, `foldcode.js`, `foldgutter.css`를 기본적으로 load 하고 `markdown-fold.js`만 부가적으로 load 하면 된다.


## 2. addon을 사용하도록 option 적용하기
fold addon을 사용하기 위한 기본 옵션 object는 다음과 같다.
```js
{
    mode: "markdown",
    lineWrapping: true,
    foldGutter: true,
    gutters: ["CodeMirror-linenumbers", "CodeMirror-foldgutter"]
}
```
CodeMirror instance를 직접 생성하는 경우는 위의 object를 CodeMirror instance 생성 시 옵션 인자로 넘겨주면 된다.

하지만 TUI Editor는 instance 초기화 코드 내부에서 CodeMirror instance가 생성되므로, `CodeMirror.setOption('옵션명', 값)`을 통해 동적으로 option을 설정해야 한다. [API 참조](https://codemirror.net/doc/manual.html#api_configuration)

에디터 내부 CodeMirror instance는 TUI Editor instance의 method인 [getCodeMirror()](https://nhnent.github.io/tui.editor/api/latest/#getCodeMirror)를 통해 접근할 수 있다.

위의 과정을 코드를 통해 확인해보면,
```js
var codeMirror = editor.getCodeMirror();

codeMirror.setOption('foldGutter', true);
codeMirror.setOption('gutters', ["CodeMirror-linenumbers", "CodeMirror-foldgutter"]);
```

위 처럼 동적으로 CodeMirror의 addon을 켜고 끌 수 있으며, 추가할 수 있다.

# CodeMirror Folding Demo
[CodeMirror folding - Demo](https://codemirror.net/demo/folding.html)