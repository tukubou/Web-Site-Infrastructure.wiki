# VSCodeに入れた方が良いプラグイン

# Vetur
## 機能
.vueファイルがハイライトされる
## 参考URL
https://qiita.com/nyallpo/items/c50909926e465fabdb55

# 関数定義元にクリックでジャンプする
VSCodeで見ているプロジェクトのルートに
以下のファイルを追加する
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