# 関連図

## 概要

関連図は、あるエンティティと結び付けられた別のエンティティ、さらにそのエンティティに関連付けられた別のエンティティなども見ることが出来ます。また、マウスカーソルをあわせることで、どのエンティティがどのエンティティと結び付けられているかもわかります。

## 関連図を開く

エンティティリストで、関連図を表示したいエンティティを選択し、右クリックしてください。<br>
以下のメニューが現れますので、「関連図で表示」をクリックします。

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/image/association_open.png)

すると、関連図が表示されます。

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/image/association_person.png)

## 他のエンティティとの関連を知る

関連図で、任意のエンティティにマウスカーソルをのせます。<br>
すると、そのエンティティに関連付けられた別のエンティティも、一緒に薄く表示されます。<br>
以下の画像では、「宇宙部」という集団に、長谷川玲子の他にも３人が登録されていることを示します。

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/image/association_mouseover.png)

さらに、エンティティにマウスを載せたままクリックすると、

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/image/association_click.png)

そのエンティティを中心とした、新しい関連図が開きます。<br>
関連図は、エンティティの種類だけ用意されています。この他にも、シーン・場所などの関連図を見ることも出来ます。

## エンティティの編集画面へジャンプ

以下のように関連図の中心にあるエンティティをクリックすると、そのエンティティの編集画面を表示することが出来ます。

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/image/association_mouseover_edit.png)

また、周りのエンティティは、右クリックすることで編集画面を表示できます。

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/image/association_contextmenu.png)