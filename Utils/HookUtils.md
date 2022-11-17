# HookUtils
フックで使うためのユーティリティ

## arrayUpdater
```ts
arrayUpdater: <T> (index: number, value: T) => ((prev: T[]) => T[])
```
- indexとvalueから、「入力配列のindex番目の要素をvalueにした新しい配列を返す関数」を得るための関数
- setStatusのupdaterに使う

### 使用例
```ts
const [array, setArray] = useState<number>([0, 1,2, 3]);

// array[1] = 10 に更新したい
// updater: prev => prev.map((v, k) => (k == 1) ? 10 : v)
const updater = arrayUpdater(1, 10);
setArray(updater);
```