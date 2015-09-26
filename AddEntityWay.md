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
* viewtool.messenger.paneに新しいメッセージを追加。EntityEditorShowMessageを継承

### model.story.StoryModelクラス
* フィールドの、「エンティティをあらわすインスタンス」コメントの下に、一行追加
* getDAOListメソッドに、一行追加
* 「DAO」コメントの下に、メソッドを１つ追加
* 「エンティティをあらわすモデルクラス」コメントの下に、メソッドを１つ追加
* new,edit,delete,association（,up,down）メソッドを追加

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
* 関連図は、model.entity.pane.AssociationModel、view.pane.AssociationChartPaneを修正

## 関連付けの組み合わせを追加
関連付けの名前は、２つのエンティティの名前をてきとーに組み合わせる（より抽象的なほうを先に置くとgood）<br>
組み合わせを作る前に、それぞれの種類の関連付けの画面を追加する必要がある
### SQLite
* 関連付けの名前を冠したテーブルを作成。カラム名は、id、entity1、entity2、note固定
* idtableに一行追加

### ドメインモデルとアクセスモデル
* model.entityにRelationクラスを追加。EntityRelationを継承
* model.daoに新しいDAOを追加。EntityRelationDAOクラスを継承
* common.constract.EntityRelation列挙体に新しい列挙子を追加
* model.entity.columnfactoryの該当クラス２つのcreateColumnListに、`columnList.addRelation`メソッドの呼出を追加

### model.story.StoryModelクラス
* フィールドの、「エンティティをあらわすインスタンス」コメントの下に、一行追加
* setDAOメソッド内の、「初期化・データの読み込み」コメントの下に、一行追加
* setDAOメソッド内の、「関連付け」コメントの下に、一行追加
* saveメソッドに、一行追加
* 「エンティティ同士の関係」コメントの下に、メソッドを４つ追加

### model.story.EntityEditModelクラス
* generateEditorメソッド内の、「関連エンティティを選択するためのタブを設定」コメントの下に、条件分岐１組を追加
* applyメソッド内の、「エンティティ同士の関連を保存」コメントの下に、条件分岐１組を追加
* はいおしまい！

## 関連付けの画面の種類を追加
* viewtool.messenger.pane.relationに、___RelationListGetMessage、___RelationShowMessage、___RelationRenewMessageメッセージを追加。RelationListGetMessageを継承
* view.pane.editor.relationに、___GroupRelationTabクラスを追加。EntityRelationTabを継承

### view.pane.editor.EntityEditorPaneクラス
* フィールドの「エンティティ関連付けのタブ」コメントの下に、一行追加
* 「関連付けのタブを追加」コメントの下に、メソッドを２つ追加（add、renew）
* applyMessengerメソッド内に、ShowとRenewのメッセージ２つ分の処理を追加
* applyMessengerメソッド内の、「関連するエンティティのリストを渡す」コメントの下に、処理を追加
* renewRelationTabメソッド内に、条件分岐１組を追加

### model.story.EntityEditorModelクラス
* relationListRenewメソッドに、条件分岐を１組追加
* applyメソッドに、こっそりメッセンジャ取得処理を追加しておく
* 完了