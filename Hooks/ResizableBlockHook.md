# ResizableBlockHook

## useResizableBlock
- リサイズ可能ブロック要素 `ResizableBlock` のためのカスタムフック

### 返り値
- `blockRef`: `ResizableBlock`本体のdiv要素への参照
- `width, height`: `ResizableBlock`のサイズ
- `bothHandler, verticalHandler, horizontalHandler`: `ResizableBlock`をリサイズするためのハンドル要素の`MouseDown / TouchStart`イベントを検知するためのハンドラ
- `clickHandler`: `onClick`を設定しないと`TouchStart`イベントが発火しないので何もしないClickハンドラを用意

