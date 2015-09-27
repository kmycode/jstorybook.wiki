# 文字列リテラル

特に画面に表示する文字列リテラルは、原則としてresource.messageフォルダの中のmessage*.propertiesにまとめます。（*にはロケーション名が入ります）

どの言語を利用するかは、起動時にOSの言語や設定ファイルの読み込みで自動的に選択されます。

このファイルに保存された文字列を実際のプログラムの中で利用するには、以下のようにします。

`ResourceManager.getMessage("msg.ok");`

また、メッセージに変数を埋め込むことも出来ます。変数は、メッセージの中では{0}、{1}、...のように書き、埋め込みには

`ResourceManager.getMessage("msg.confirm.delete.multi", firstDeleteEntity, deleteEntityNumber);`

のように使います。（最初の引数以外は、可変数引数になっています）