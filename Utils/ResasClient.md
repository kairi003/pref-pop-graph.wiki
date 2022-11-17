# ResasClient
RESAS APIにアクセスするために利用するユーティリティ

## client
- Axisインスタンス
- baseURL: RESASのホスト名(デバック時はローカルアドレス)
- headers: RESASのAPIキー

## getPrefectures
```ts
async getPrefectures()
```
- RESASから都道府県情報を取得する関数
- エンドポイント `/api/v1/prefectures`
- 滅多に更新されるものでは無いため、一度取得した値をキャッシュしておく

## getPopulation
```ts
async getPopulation(prefCode: number)
```
- RESASからある都道府県の人口構成データを取得する関数
- エンドポイント `/api/v1/population/composition/perYear`
- 滅多に更新されるものでは無いため、一度取得した値をキャッシュしておく