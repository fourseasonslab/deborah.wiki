## mecabインストール

- http://taku910.github.io/mecab/

### macの場合
- `mecab-0.996.tar.gz`をダウンロード
- それを解凍
- IPA 辞書をダウンロード
- IPA 辞書は以下のconfigureで。
````
./configure --with-charset=utf8
````


## mecabをnodejsから扱えるようにする
```
sudo npm install -g mecab-lite
```

### nwのインストール
`npm -g install nw@0.18.0-sdk`

### Windowsでは
- HTML, JSはutf-8
- MecabはShift-jis
- mecab-liteを使用

## typescriptを入れる
````
sudo npm install -g typescript
````

## typescriptのバージョンが正しく表示されない（1.0.3.0などとなる）場合
恐らくVisualStudioが原因。環境変数を見直すべし。
http://kiyokura.hateblo.jp/entry/2015/10/13/224800