#設定項目の追加

* PreferenceDialogとSbConstantsの中で全部やる
* １つのタブの中に複数のグループを入れる構成
* グループごとに１つのメソッドを作る
* 下に書いてる方法でUIを追加

##すでにあるグループに追加する
* create___Panelメソッドを編集する

##新しいタブを追加する
* initUiメソッドでaddTabに追加

##新しいグループを作る
* create___Panelメソッドを新しく作る

##設定項目の作成
* SbConstantsの中のenum PreferenceKeyの値を増やす
* コンストラクタに、設定値の名前＋初期値を指定する

##設定項目の反映
* applySettingsの中でやる。詳しくはこのメソッド内を調べる

##補足
* Preference.get(PreferenceKey, Object)は非推奨になったので、発見次第初期値（Object）をPreferenceKeyの中の定義に移した上で、Preference.get(PreferenceKey)に置き換えること