# PrefecturePupulationHook

## usePrefecturePopulation
```ts
usePrefecturePopulation() => {
    prefPops: PrefecturePopulationData[],
    prefCheckProps: PrefectureCheckListProps
};
```

- 都道府県選択コンポーネント `PrefCheckList | PrefBlockList` と、人口グラフコンポーネント `PopulationChart` の状態を管理するカスタムフック
- API問い合わせによるデータのダウンロード及び記憶と、都道府県選択からの描画までのフロー制御を行う


### prefPops `PrefecturePopulationData[]`
```ts
{
    prefName: string, // 都道府県名
    prefCode: number, // 都道府県コード
    popData: { // 人口データ
        year: number,  // 年度
        value: nuber  // 人口
    }
}
```

- `PrefecturePopulationData`は都道府県名、都道府県コード、人口データを保持するデータ型
- この型の配列を人口グラフコンポーネント `PopulationChart` のPropsにわたすことでグラフに描画される

### prefCheckProps
```ts
{
    prefs: PrefectureData[], // 都道府県情報配列
    checkedList: boolean[], // 選択状態配列
    loadingList: boolean[], // ロード中配列
    onChecked: (index: number) => void, // 選択ハンドラ
    onUnChecked: (index: number) => void, // 選択解除ハンドラ
    state: LoadingState // 都道府県情報ロード状態 'LOADING' | 'DONE' | 'ERROR'
}
```
- 都道府県選択コンポーネント `PrefCheckList | PrefBlockList` のPropsをまとめたデータ型
- `checkedList`と`loadingList`はそれぞれ各チェックボックスの`checked`状態と`disabled`状態に対応している
- stateは人口データではなく最初に行う都道府県情報のロードの状態であり、何らかの原因で失敗したときにエラーメッセージを表示するために利用することができる

