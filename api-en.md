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

* focus: set focus into Editor
* hide: hide Editor from document
* show: show Editor on document
* getValue: get Markdown contents to Editor
* setValue: set Markdown contnets to Editor
* changeMode: change Editor type WYSIWYG or Makrdown ("wysiwyg", "markdown")
* contentHeight: set or get Editor's contents area height through with or without parameter
* moveCursorToEnd: move cursor at end of Editor's content
* moveCursorToStart: move cursor at start of Editor's content
* on: bind event handler function to Editor's internal Events
    * You can bind event handlers like jQuery.on() way, so you can remove particular event handler. (ex. change.dooray)
* off : remove event handler with namespace
    * `editor.off("change")`: remove the "change" event's handlers
    * `editor.off("change.dooray")`: remove the "change" event's handlers which has namespace "dooray"
    * `editor.off(".dooray")`: remove the event handler which has namespace ".dooray"
* remove: remove Editor from document

## Events

* change: invoke when Editor's content changes
* changeMode: invoke when Editor mode change
* stateChange: invoke when cursor position changes across state (bold, italic, code, codeBlock, text)
* keyMap: invoke when Editor's key combination pressed (expected Data be like 'SHIFT+CTRL+A')
* removeEditor: invoke when Editor's remove() method called
* click
* keydown, keyup
* focus
* blur
* show
* hide

## Applying custom renderer

You can extend `tui.Editor.markedRenderer` to get your own Markdown to HTML renderer rather use `marked`.

``` javascript

tui.Editor.markedRenderer.table = function() {
    // your codes here
}

```
