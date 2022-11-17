# Header
- SPAのヘッダーコンポーネント
- titleとdescriptionを指定する
- `HeaderTitle`と`HeaderDescription`を含む
- descriptionはなくても良い
- gridレイアウトになっていて、1列の2行の縦並び

# Footer
- SPAのフッターコンポーネント
- 連絡先としてメールアドレス、リポジトリURLを指定する
- コピーライト表示のため発行年と著作者名を指定する
- gridレイアウトになっていて、1列の2行の縦並び

# PopulationChart
- 人口推移グラフを表示するコンポーネント
- 都道府県人口データ配列`PrefecturePopulationData[]`を指定する
- Highchartsに渡すオプションの整形やHighchartsの更新制御などのロジックはカスタムフック`usePopulationChart`で行う

# PrefCheckList
- PC用都道府県選択コンポーネント
- ラベル付きチェックボックスをリスト表示する
- 等幅3列のgridレイアウト
- 都道府県コード`prefCode`と都道府県名`prefName`を持つデータ型の配列`prefs`を指定する
- 選択状態とロード状態を管理する配列`checkedList`, `loadingList`を指定する
  - ロード中の都道府県はdisabledにする
- `onChange`ではなく`onChecked`と`onUnChecked`でイベントを監視する
- `state`には都道府県データのロード状態を指定し、`'ERROR'`ならリロードを促すエラーメッセージを表示する

# PrefBlockList
- スマホ用都道府県選択コンポーネント
- 機能は`PrefCheckList`と同じ
- `LabeledCheckbox`の代わりに`ToggleBlock`を表示する