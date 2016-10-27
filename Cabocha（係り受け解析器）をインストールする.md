# Cabochaのインストール
https://taku910.github.io/cabocha/
からダウンロード
* 解凍したフォルダに移動して
* ./configure
* make
* sudo make install

## 事前にCRF++がインストールされている必要がある
CRF++はここから
http://taku910.github.io/crfpp/#source
* 解凍したフォルダに移動して
* ./configure
* make
* sudo make install

## (mac用) Cabochaの文字コードはEUC-JPなので，utf-8で動作するようにする
./configureを
* ./configure --with-charset=utf8

に変更する

## うまくインストールできなかったとき
* make clean

を実行してからやり直してみる

## インストールできたら
コマンドは
* cabocha

日本語の文章を打ち込んで，係り受けの解析をしてみよう