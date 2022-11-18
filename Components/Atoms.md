# Checkbox

- `input[type="checkbox"]`のラッパー

# FormLabel
- `<label />`のラッパー

# Contacts

- 連絡先記載のためのコンポーネント
- titleが指定されているとき見出しにする

# Copyright

- Copyright表示用コンポーネント
- publishYear, auther が必要

# DescriptionList
- 詳細リスト`<dl />`のラッパー
- `<dt />`と`<dd />`を2列のグリッドとして表示する
# DescriptionItem

- 詳細リスト`<dl />`のアイテムコンポーネント
- 詳細リストタイトル`<dt />`と詳細リスト内容`<dd />`のラッパー
- タイトルは文字列、内容はchildrenを受け入れる
- インデントなどのデフォルトスタイルは無効化され、inline-block要素になる

# HeaderTitle
- `<h1 />`にスタイルを適用したもの
- Headerでタイトルを表示する用のコンポーネント

# HeaderDescription
- `<p />`にスタイルを適用したもの
- Headerで説明を表示する用のコンポーネント

# Link
- `<a />`のラッパー
- textが指定されていればtextが表示文字になり、指定されていなければhrefを表示文字にする

# Mail
- Linkのメール版
- addressにメールアドレスを指定することで`'mailto:'`を付加したリンクになる

# ResizeHandle
- ResazableBlock用のリサイズハンドル
- horizontal(右辺), vertical(底辺), both(右下隅)用の3種のスタイルがある
