# エンティティについて

jStorybookでは、ストーリーを構成する要素をエンティティと呼びます。<br>
このページでは、本ソフトに登録することができるエンティティの種類を説明します。

## 登場人物

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/person_large.png)

言わずと知れた、ストーリーに出てくる人そのものです。

## 性

登場人物の性別を、男女以外にも登録することが出来ます。<br>
ここで登録した性別は、登場人物の編集画面で選択できます。<br>
１人の登場人物には、１つの性しか適用できません。

## 属性

登場人物のパラメータを設定する画面があり、その項目を自由に定義することができます。<br>
属性は、集団と関連付けることで、間接的に登場人物と関連付けます。<br>
詳しくは[属性について](PersonAttribute)を参照して下さい。

## 集団

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/group_large.png)

登場人物が属することができるひとつのグループです。<br>
例えば、学園もののストーリーを作る場合は、２年３組、２年２組といった集団の他にも、卓球部、水泳部という名前の集団を作成し、２年２組かつ水泳部である登場人物を、両方の集団に所属させることが出来ます。<br>
また、集団に属する登場人物に、独自のパラメータを持たせることができます。詳しくは[属性について](PersonAttribute)を参照して下さい。<br>
アイコンは、輪をイメージしました。

## 場所

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/place_large.png)

エミリーの家、山田君の家、学校の教室、音楽室、などといった場所を登録することが出来ます。<br>
ここで登録した場所は、シーンを作成するときに利用します。<br>
アイコンは、野原にさされた旗をイメージしました。

## キーワード

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/keyword_large.png)

ストーリーに出てくる固有名詞を登録することが出来ます。本、道具などのアイテム、呪文、合言葉などの無形物を想定しています。<br>
アイコンは、英文で単語を囲む時のダブルクォートをイメージしました。

## シーン

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/scene_large.png)

ストーリーの、論理的な最小構成単位を示します。<br>
すなわち、「山田君と田所君が話すシーン」「部活で失敗するシーン」などを登録します。<br>
また、１つのシーンには、そのシーンに出てくる登場人物、場所といったものを関連付けることが出来ます。<br>
アイコンは、セリフのふきだしをイメージしました。

## 章

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/chapter_large.png)

ストーリーの、物理的な最小構成単位を示します。<br>
すなわち、「第１話」「第２話」などを登録します。<br>
１つの章に複数のシーンを登録することが出来ます。<br>
アイコンは、目次をイメージしました。

## タグ

![](https://raw.githubusercontent.com/kmycode/jstorybook/develop/src/jstorybook/resource/icon/tag_large.png)

タグもエンティティの一種です。詳しくは、[タグの説明ページ](EntityTag)を参照して下さい。<br>
アイコンは、空港などで荷物に付けられるタグを結ぶひもをイメージしました。