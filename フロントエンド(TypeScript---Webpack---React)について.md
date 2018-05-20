### フロントエンドのビルド

クライアントサイドはTypeScriptで書かれていて、Webpackを用いてJavaScriptにトランスパイルしている。  
Webpackの設定は`webpack.config.js`を見ること。  
主な使用ライブラリはReactなど。

### lintツール

以下のコマンドでTypeScriptのlintツールを実行できる。

```
npm run lint
npm run fix
```

### 動作を確認しているブラウザとポリフィル

TypeScriptのトランスパイルは構文レベルでのみES5に変換される。  
平たく言えば、ES6で追加されたArray.prototype.findなどはトランスパイル後もそのまま残る。  
したがって、ブラウザが対応していなければ、エラーとなる。

こういった問題の対処のためにポリフィルと呼ばれる、仕様で策定されたがブラウザに実装されていない機能を補うライブラリが存在する。  
TypeScriptで書かれた部分には`babel-polyfill`を用いている。  
ES6とES7の機能の一部が補完される。  
よって、ES5までサポートされているブラウザならば動くはず。

Chrome/Firefox/Edgeは最新バージョンで動作を確認。  
IEはバージョン11での動作を確認している。