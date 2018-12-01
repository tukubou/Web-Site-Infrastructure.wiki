# VSCode開発環境構築

## 入れるべきプラグイン
### Vetur
### 機能
.vueファイルがハイライトされる
### 参考URL
https://qiita.com/nyallpo/items/c50909926e465fabdb55

## その他の設定
### 関数定義元にクリックでジャンプする
VSCodeで見ているプロジェクトのルートに以下のファイルを追加する

jsconfig.json
```
{
  "include": ["./src/**/*"],
  "compilerOptions": {
    "module": "es2015",
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

### ESLintを入れる
#### VSCode -> Preference -> ESLintをインストール
#### eslintをグローバルに入れる
`npm install -g eslint`
#### google仕様の設定ファイルもインストール
`npm install -g eslint-config-google`
#### 設定ファイル
`vim .eslintrc.json`
を作る






