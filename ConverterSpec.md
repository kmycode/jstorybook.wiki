# コンバータ

|接続先|アクセス可能か|
|---|---|
|V|可能（密結合）|
|VM|不可能|
|M|不可能|

MVVMでは、Vはもちろんビジネスロジックを含みません。

コンバータとは何なのか、ここで１つ考えてみましょう。もしも、Vで、Aという名前のBooleanプロパティを扱うとします。あるメソッドの実行結果がfalseだったら、Aにはtrueを格納したいです。逆に、trueだったら、Aにはfalseが入るわけです。ここで１つ困ったことが起こります。trueをfalseに、falseをtrueにするのは、ビジネスロジックの範囲内であって、Vで実装すべきことではありません。Booleanを反転させるだけならほんの少しのコードで済みますしMVVMの目もごまかせるかもしれませんが、型自体を変換させたい場合、例えばLocalTimeからDateに変換したいときは、Vにビジネスロジックを書くのはさすがにまずいでしょう。

そこでコンバータの登場です。コンバータは、あるプロパティから他方のプロパティに変換するためのビジネスロジックを、Vから分離するための機能を提供します。

コンバータは、特定のスーパークラスを持ちません。

## BooleanReverseConverterの例

このコンバータクラスは、先程の例に挙げた通り、Booleanの値のtrueとfalseを変換します。このクラスは、valueとresultの２つのプロパティを持ちます。

メソッドなどの実装結果は、valueというプロパティに格納します。valueというプロパティに格納された瞬間、resultの値が自動的に置き換わります。なので、変換結果を利用したいオブジェクトは、コンバータのresultに対してバインドすればいいのです。

コンバータクラスの具体的な実装方法は、普通に書くよりも、クラス全体を貼り付けたほうが早いでしょう。

`
public class BooleanReverseConverter {
	private final BooleanProperty value = new SimpleBooleanProperty(false);
	private final BooleanProperty result = new SimpleBooleanProperty(true);

	public BooleanReverseConverter () {
		this.value.addListener((obj) -> {
			this.result.set(!this.value.get());
		});
	}

	public BooleanProperty valueProperty () {
		return this.value;
	}

	public ReadOnlyBooleanProperty resultProperty () {
		return this.result;
	}
}
`

コンストラクタの中で、リスナーとしてビジネスロジックを登録していることに着目して下さい。

### BooleanReverseConverterの使い道（参考）

こんな単純明快なコンバータをなぜわざわざ作ったのか、本稿の説明のためだけに作ったのかと思われる方もいるかもしれませんが、このコンバータにはれっきとした使い道があります。本稿の説明事項ではありませんが、参考のために書きます。
JavaFXのControlは、disablePropertyを持ちます。これは、trueならばそのコントロールを無効にする（使えなくする）というプロパティです。これに対して、あるモデルのメソッドは、他のメソッドを呼び出すことができるかという論理値を返します。他のメソッドが実行可能ならtrueを返しますが、その結果をそのままdisablePropertyへバインドすることは出来ません。このプロパティを実装したボタンは、メソッドが実行できる時に無効となり、実行できない時に有効となるためです。そこでこのコンバータを利用します。