# パッケージマップ
```
└─jstorybook
    ├─common　　　　　全システム共通
    │  ├─contract　　列挙体
    │  ├─manager　　 シングルトン（たまにそうでないのも混じってる）
    │  └─util　　　　ユーティリティ
    ├─model　　　　　モデル
    │  ├─dao　　　　 DAO
    │  ├─db　　　　　データベース関連
    │  ├─entity　　　エンティティ
    │  │  └─columnfactory　　エンティティのプロパティに情報を付加するクラス
    │  ├─pane　　　　パネルのロジック
    │  └─story　　　 ストーリーを編集するときのロジック
    │      └─sync　　うち、同期処理
    ├─resource　　　 リソース
    │  ├─icon　　　　アイコン
    │  ├─message　　メッセージ（文字列リテラル）
    │  └─stylesheet　JavaFXのCSS
    ├─view　　　　　 ビュー
    │  ├─control　　画面に埋め込むカスタムコントロール
    │  │  ├─editor 編集画面で利用するもの
    │  │  └─tablecell　テーブルビューで利用するもの
    │  ├─dialog　　 ダイアログ
    │  └─pane　　　 パネル
    │      ├─chart　チャート・関連図
    │      ├─editor 編集画面
    │      │  └─relation　編集画面の関連タブ
    │      └─list　 エンティティリスト
    ├─viewmodel　　 ビューモデル
    │  ├─dialog　　 ダイアログ
    │  └─pane　　　 パネル
    │      └─chart　チャート・関連図
    └─viewtool　　　表示の時に使うクラス群
        ├─completer コンプリータ
        ├─converter コンバータ
        ├─messenger メッセンジャ＋メッセージ
        │  ├─dialog ダイアログ関連のメッセージ
        │  ├─exception 例外関連のメッセージ
        │  ├─general システムのあちこちで利用する共通のメッセージ
        │  ├─operatemodel モデルを直接操作するメッセージ
        │  └─pane　 パネルを操作するメッセージ
        │      ├─chart チャートを操作するメッセージ
        │      ├─editor 編集画面を操作するメッセージ
        │      └─relation 編集画面の関連タブを操作するメッセージ
        └─model　　 モデルなのかビューなのか曖昧なクラスを整理するところ
```