# PopulationChartHook

## usePopulationChart
```ts
usePopulationChart(prefPops: PrefecturePopulationData[]) => {
    options: Highcharts.Options,
    chartRef: React.RefObject<HighchartsReact.RefObject>
}
```
- 人口推移グラフ PopulationChartコンポーネントで利用するカスタムフック

### prefPops `PrefecturePopulationData[]`
- 都道府県の人口推移データ
```ts
{
    prefName: string, // 都道府県名
    prefCode: number, // 都道府県コード
    popData: {
        year: number, // 年度
        value: number // 人口
    }[]
}
```

### options `Highcharts.Options`
- Highchartsに渡すオプション
- タイトルは無しを指定
- グラフのタイプは折れ線
- IDに都道府県コードを利用することで各データをユニークに認識
    - データ変更時に差分が正しく認識される
- indexにはprefPopsのindexを指定
    - 都道府県の順番を保持
    - indexを指定しないと順番がバラバラになる
- Y軸には`人口数`ラベルを上部に配置
- X軸には`年度`ラベルを右部に配置
- X軸の最大値はアクセスした年度とする
- ツールチップでは単位を`人`とする
- グラフの高さは幅の65%
- コンテナサイズに合わせた再描画 (`reflow`) を自動で行わない (後述)
```ts
{
    title: {text: undefined}, // タイトルなし
    series: prefPops.map(({prefCode, prefName, popData}, index) => ({
        type: 'line', // 折れ線グラフを指定
        name: prefName, // 系列名を指定
        data: popData.map(({year, value}) => ({x: year, y: value})), // 人口データ
        id: prefCode.toString(), // 都道府県コード
        index: index // インデックス
    })),
    yAxis: {title: {text: '人口数', align: 'high'}}, // Y軸
    xAxis: {title: {text: '年度',   align: 'high'}, max: new Date().getFullYear()}, // X軸
    tooltip: {valueSuffix: '人'}, // ツールチップの値の単位
    chart: {height: '65%', reflow: false}, // チャート設定
}
```

### chartRef `React.RefObject<HighchartsReact.RefObject>`
- HighchartsのRefオブジェクト
- 再描画 (`reflow`) の設定に利用
    - デフォルトでは`window: resize`イベントをlistenしてreflowする
    - スクロールバーの描画や他の要素のリサイズなど、resizeイベントを伴わないリサイズには反応できない
    - `ResizeObserver`を用いてコンテナのリサイズを監視することで解決

