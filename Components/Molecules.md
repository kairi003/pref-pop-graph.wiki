# LabeledCheckbox
- ラベル付きチェックボックス
- checkboxのchecked, disabledを`LabeledCheckbox`側で管理してスタイルを変える
  - disabledでなければカーソルはpointerになる
  - disabledなら文字をグレーアウトしてカーソルをwaitにする

# ToggleBlock
- ラベル付きチェックボックスをボタン状にしたもの
- チェックボックスは非表示
- checkboxのchecked, disabledを`ToggleBlock`側で管理してスタイルを変える
  - checkedなら背景が赤くなる
  - disabledでなければカーソルはpointerになる
  - disabledなら背景をグレーアウトしてカーソルをwaitにする


# ResazableBlock
- リサイズ可能ブロック要素
- リサイズ方向を horizontal, vertical, both から指定
- リサイズ可能な方向にハンドルが付き、ドラッグでブロック全体をリサイズできる
