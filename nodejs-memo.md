## nodejsのメモ
- http://qiita.com/sinmetal/items/395edf1d195382cfd8bc
- package.jsonをうまく活用することで、依存パッケージを簡単に入れられるようになる。

### どうすればいいの？
- package.jsonを作成する。
- npmでパッケージを追加する際は、常に`npm install --save-dev npmパッケージ名`とする。
 - これにより、依存関係パッケージがpackage.jsonに記録される。
- node_modulesはgitでは管理しない（除外する）。なぜなら、`npm install`とするだけで簡単に復元できるからである。