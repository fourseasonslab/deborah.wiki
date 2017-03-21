## nodejsのメモ
- http://qiita.com/sinmetal/items/395edf1d195382cfd8bc
- package.jsonをうまく活用することで、依存パッケージを簡単に入れられるようになる。

## vimのシンタックスハイライト
- leafgarland/typescript-vim
- jason0x43/vim-js-indent

### どうすればいいの？
- package.jsonを作成する。
- `npm install パッケージ名`
  - この直後に`-D`をつければ、devDependencyに追加、`-S`をつければ、dependencyに追加される。（自動でpackage.jsonが更新される）
- node_modulesはgitでは管理しない（除外する）。なぜなら、`npm install`とするだけで簡単に復元できるからである。