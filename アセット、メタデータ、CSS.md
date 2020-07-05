## HTMLのメタデータを記述する場合の注意点
### `<head>`ではなく`<Head>`を使う
```
<Head>
    <title>サンプルページ</titile>
</Head>
```
`<Head>` は Next.js に組み込まれている React コンポーネント。

### 使用するまえにインポートを忘れずに
```
import Head from 'next/head'
```