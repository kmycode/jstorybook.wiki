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

```java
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
```

コンストラクタの中で、リスナーとしてビジネスロジックを登録していることに着目して下さい。

このコンバータは、以下のようにして使われます。

```java
		BooleanReverseConverter converter = new BooleanReverseConverter();
		converter.valueProperty().bind(vmlist.canExecuteCommandProperty(commandName));
		button.disableProperty().bind(converter.resultProperty());
```

