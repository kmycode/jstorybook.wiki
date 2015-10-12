# エンティティリスト

エンティティは、リストを用いて追加・編集・削除を行います。

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/image/entitylist.png)

## エンティティリストの表示

画像では登場人物のエンティティが表示されていますが、場所、シーンだけでなく、キーワードやタグのリストも表示したくなることがあります。そのようなときは、画像の紫で囲んだボタンをクリックすることで、他の種類のリストも表示することができます。<br>
また、実はボタンだけでは表示できないエンティティの種類もあります。性、属性など一部のエンティティリストは、編集メニューから辿って表示する必要があります。

## コマンドの実行

画像下の、赤枠で囲んだところにあるボタンをクリックすることで、追加・編集などの操作を行うことができます。<br>
また、エンティティリストを右クリックすることでも、同様のメニューが出ます。<br>
エンティティリストでは、ShiftやCtrl（Command）を使うことで、複数のエンティティを同時に選択することができます。

### ![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/create.png)新規

新しいエンティティを作成するための編集画面を表示します。<br>
編集画面でOKボタン、適用ボタンを押すまで、エンティティはリストに追加されません。

### ![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/edit.png)編集

選択したエンティティを編集します。<br>
複数のエンティティを選択すると、まとめて編集画面を表示することができます。<br>
なお、エンティティリストをダブルクリックすることでも編集できます。

### ![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/cancel.png)削除

選択したエンティティを削除します。<br>
複数のエンティティを選択すると、一括削除することができます。

### ![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/up.png)上へ移動

選択したエンティティをひとつ上へ移動します。<br>
複数のエンティティを選択すると、まとめて上へ移動できます。

### ![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/down.png)下へ移動

選択したエンティティをひとつ下へ移動します。<br>
複数のエンティティを選択すると、まとめて下へ移動できます。

### ![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/association.png)関連図で表示

選択したエンティティの関連図を表示します。<br>
複数のエンティティを選択すると、まとめて関連図を表示することができます。

### ![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/scenenovel.png)シーン一括編集

（章のみ）<br>
選択した章のシーン一括編集画面を表示します。<br>
複数の章を選択すると、まとめて一括編集画面を表示することができます。

### 順番番号をリセット

（右クリックメニューのみ）<br>
リストの順番番号を、1から順に振り直します。<br>
この操作は実行しなくても問題ありませんが、エンティティの追加と削除を繰り返していると、リストの左端に表示される順番の番号が飛び飛びになります。それが気になる方向けの機能です。<br>
保存の際は変更されたエンティティのみを保存することになっています。エンティティの順番番号を一から順番に振り直すということは、それだけの量のエンティティのデータをまとめて書き換え、その分だけ保存が重くなるということを意味します。なので、保存や読込の時自動では処理していません。