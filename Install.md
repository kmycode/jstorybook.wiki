#インストール

##動作環境
[こちらのページ](Emvironment)へ移動しました。

##バージョンの違い
* Ver.6は、一から作られた、現在開発中のバージョンです。
* Ver.5は、Ver,6を制作するとき参考にしたバージョンです。多機能ですが、今後更新の見込みはありません。

##jStorybookをインストール
###バイナリをインストール（推奨）
####Ver.6
* [ベクター](http://www.vector.co.jp/soft/other/java/se511276.html)からダウンロード
* ダウンロードしたzipを解凍し、中にある jstorybook.exe （Mac、Linuxはjstorybook.jar） をダブルクリックすると起動

####Ver.5
* [こちらのリンク](https://github.com/kmycode/jstorybook/blob/master/jStorybook_5.0.0.zip)にとぶ
* 画面中央にある、灰色のスペースの中にあるView Rawをクリックする
* ファイルのダウンロードが始まる
* ダウンロードしたzipを解凍し、中にある jstorybook.jar をダブルクリックすると起動

###ソースコードからインストール
* 安定版ではなく、現在開発中の一番新しいやつなので注意。大きなバグ残ってる可能性あり
* コードをgitで落とす

|バージョン|ブランチ名|
|---|---|
|Ver.6|develop|
|Ver.5|master|

* NetBeansを起動し、コードをコンパイル
* NetBeans以外の開発環境をお使いの方は、頑張ってください

##注意点
* dev、beta、無印はそれぞれ別のバージョンです。詳しくは[バージョン番号の決め方](VersionRule)
* 例えば、6.0.0 alphaと、6.0.0は別のバージョンです。