#エンティティの編集項目の種類を追加

* SbColumnのInputTypeになにか追加
* EntityEditorのinitUiで、条件分岐のところにコントロール生成処理を追加

##新しいコントロールを作る場合
* toolkit.swingパッケージに新たにクラスを追加
* EntityEditorのinitUiのコントロール生成処理で、今回作ったクラスを作るよう修正
* EntityEditorのinitUiで、前項のちょっと下のあたりに、コントロールに値を設定する処理があるので、そこにも追加
* EntityEditorのeditEntityで、コントロールから値を取得する処理

##新しい種類を独自の方法でエンティティリストに表示したい場合
* ui.table.rendererパッケージに新たにクラスを追加。JLabelインスタンスを編集。画像表示するならアイコン設定で
* SbColumnFactoryで所定の項目にレンダラを設定するのを忘れずに