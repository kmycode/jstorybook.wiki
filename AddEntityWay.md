# エンティティの追加

## エンティティの種類を追加

### SQLite
* SQLiteにテーブルを追加（新しいエンティティの名前をつけたテーブル）→id、note（、order）は必須
* SQLiteのidtableテーブルに、新しい行を追加。keyはさっき作ったテーブル名、valueは1

### ドメインモデルとアクセスモデル
* エンティティのクラス本体をmodel.entityに追加（tools\entitygenerate.nakoを使うと便利）
* model.daoに新しいDAOを追加。DAOクラスを継承
* common.constract.EntityType列挙体に新しい列挙子を追加
* model.entity.columnfactoryに新しいクラスを追加。ColumnFactoryを継承

### ビュー用
* view.pane.listに新しいクラスを追加。EntityListPaneを継承（エンティティがISortableEntityを実装するなら、setViewModelListメソッドにsetOrderButton()を追加すること）
* viewtool.messenger.paneに新しいメッセンジャを追加。EntityEditorShowMessageを継承

### model.story.StoryModelクラス
* フィールドの、「エンティティをあらわすインスタンス」コメントの下に、一行追加
* setDAOメソッド内の、「初期化・データの読み込み」コメントの下に、一行追加
* saveメソッドに、一行追加
* 「エンティティをあらわすモデルクラス」コメントの下に、メソッドを１つ追加
* new,edit,delete（,up,down）メソッドを追加

### model.story.StoryEntityColumnModelクラス
* フィールドを１つ追加
* メソッドを１つ追加

### viewmodel.StoryViewModelクラス
* ColumnList、List、Selectedプロパティを追加
* New,Edit,Delete（,Up,Down）コマンドを追加

### ビュー
* add___EditorTabメソッドを追加
* add___ListPaneメソッドを追加
* applyMessengerメソッドに処理を追加
* お疲れ様でした。これで完了です。あとはタブを表示するメニューを作るなりアイコンを作るなり（ｒｙ