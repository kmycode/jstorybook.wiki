# エンティティの追加

## エンティティの種類を追加

* SQLiteにテーブルを追加（新しいエンティティの名前をつけたテーブル）→id、note（、order）は必須
* SQLiteのidtableテーブルに、新しい行を追加。keyはさっき作ったテーブル名、valueは1
* エンティティのクラスをmodel.entityに追加（tools\entitygenerate.nakoを使うと便利）
* DAOをmodel.daoに追加。DAOクラスを継承