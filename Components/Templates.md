# PCTemplate
- PC表示のテンプレートコンポーネント
- gridレイアウトを用いてスタイルを行っている
- 都道府県選択は`LabeledCheckbox`で行う
- チェックボックスリストとグラフを横に並べる

## レイアウトイメージ

<style>
  .container {
    color: black;
    text-align: center;
    display: grid;
  }
  .pc {
    grid-template-areas: "head head"
                         "check chart"
                         "foot foot";
    grid-template-rows: 1fr 2.5fr 1fr;
    grid-template-columns: 1fr 1.5fr;
    max-width: 500px;
    aspect-ratio: 4 / 3;
  }
  .container>* {
    display: grid;
    align-items: center;
  }
  .header {
    background-color: #8ca0ff;
    grid-area: head;
  }
  .check {
    grid-area: check;
    background-color: #ffa08c;
  }
  .chart {
    grid-area: chart;
    background-color: #ffff64;
  }
  .footer {
    grid-area: foot;
    background-color: #8cffa0;
  }
</style>
<div class="pc container">
  <div class="header">Header</div>
  <div class="check">Check List</div>
  <div class="chart">Chart</div>
  <div class="footer">Footer</div>
</div>
<br/>

# SPTemplate
- スマホ表示のテンプレートコンポーネント
- gridレイアウトを用いてスタイルを行っている
- 都道府県選択は`ToggleBlock`で行う
- ブロックリストとグラフを縦に並べる
- 内容は中央寄せ

## レイアウトイメージ
<style>
  .sp {
    grid-template-areas: "head"
                         "check"
                         "chart"
                         "foot";
    grid-template-rows: 1fr 2fr 3fr 1fr;
    max-height: 500px;
    aspect-ratio: 3 / 4;
  }
</style>
<div class="sp container">
  <div class="header">Header</div>
  <div class="check">Block List</div>
  <div class="chart">Chart</div>
  <div class="footer">Footer</div>
</div>
<br/>