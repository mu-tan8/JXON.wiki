# JXON [Javascript XML Object Notation] 

 JXONとは、XMLからJavascriptオブジェクトへの可換変換を行う

 プログラム群の一般総称である。

 主に、Mozilla Developer Network(以下MDN)を中心にライブラリが創られているが、

 ここでは、公式とは違った形式の互換プログラムを提供するものとする。


### 公式ライブラリとの相違(Difference from MDN Official library)

 公式ライブラリとの違いは以下の書式である。

    "keyValue":"String" -> "#text":"String"

### JXONオブジェクトの記法(JXON Object Notation)

 JXONオブジェクトには次の記法と規則がある。

 1. 属性(ATTRIBUTE)ノードは@から始まるプロパティ名を属性名としてその値は属性値となる。

    （但し、xmlnsを属性名として使用することはできない）

    テキスト(TEXT)ノードは#textをプロパティ名としたその値、それら以外のプロパティ名は

    要素(ELEMENT)ノードの要素名として処理される。

 2. ELEMENTプロパティには複数の値としてELEMENTプロパティやATTRIBUTEプロパティ、TEXTプロパティ

    或いはテキスト値(nullも含む)を内包することができる。

 3. ELEMENTプロパティには配列を含むこともでき、内包されたオブジェクトやテキスト値はその数だけ

    オブジェクトやテキスト値を含んだ要素が複数生成される。

 4. ATTRIBUTEプロパティには単一の値のみが含まれ、その他のノードプロパティを含むことはできない。

 5. TEXTプロパティには単一の値のみが含まれ、その他のノードプロパティを含むことはできない。

これらを無視したオブジェクトで初期化されるとJXONエラーが発生する。

MDN en-US [JXON](https://developer.mozilla.org/en-US/docs/JXON)
