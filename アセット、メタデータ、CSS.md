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

### CSSモジュールを適応する
`component`ディレクトリ以下に`xxxxxx.module.css`
```
この CSS モジュールを使用するためには、CSS ファイル名は .module.css で終わる必要があります。
```

#### Layout.jsにCSSモジュールを適応する
```
import styles from './layout.module.css'
```
- styles.<class-name> を className として使う
- 今回のケースでは、クラス名は container なので、styles.container を使う
```
function Layout({ children }) {
    return <div className={styles.container}>{children}</div>
}
```