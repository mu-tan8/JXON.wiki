# JXON [Javascript XML Object Notation] 

 JXONとは、XMLからJavascriptオブジェクトへの可換変換を行う

 プログラム群の俗称である。

 主に、Mozilla Developer Network(以下**MDN**)などを中心にライブラリのサンプルが創られていたが、

 ここでは、公式とは違った形式の互換プログラムを提供するものとする。

 github [https://github.com/mu-tan8/JXON.git](https://github.com/mu-tan8/JXON)

### バージョン毎の違い

* JXON 1.x

    公式ライブラリに近い書式。

    このライブラリは、ECMAScript3相当である。

* JXON 2.x

    公式とは違う書式。

    大きな変更点は、順序を持つノード（Element,Text,Comment,Processing Instruction）がArray-like Objectに内包されることと

    要素ノードのプロパティとしてAttribute及びNamespaceノードが内包されることにある。

    このライブラリは、ECMAScript2021(ES13)相当である。

### 仕様(formula)

   * JXON 1.0

   * JXON 1.1

       公式ライブラリとの相違(Difference from MDN Official library)

       公式ライブラリとの主な違いは以下の書式である。

         "keyValue":"String" -> "#text":"String" // TEXT_NODE

         '@xmlns'+':'+prefix:'URI' // NAMESPACE_NODE

         '#comment':(JXON.HTML.HEAD.toDOMString()); // COMMENT_NODE

         '?'+pitarget:'pidata'; // PROCESSING_INSTRUCTION_NODE

       このライブラリは、XML/HTMLの双方で利用することが可能である。

### 動作環境(System Requirements)

 W3C **DocumentObjectModel**(**NameSpaceはDOM Level2**)仕様標準 , **ECMAScript2021以降**に対応のこと。

 また、以下の環境で動作することが確認されている。（いずれも最新版を推奨する）

   InternetExplorer(Trident) , Firefox(Gecko) , Safari(Webkit) , GoogleChrome(Blink)

### JXONオブジェクトの記法(JXON 1.x Object Notation)

   [JXONObject Notation](https://github.com/mu-tan8/JXON/wiki/JXONObject-Notation)

   [JXON 2.x Notation](https://github.com/mu-tan8/JXON/wiki/JXON-2.x-Notation)

### JXON.jsのクラスとメソッド(JXON.js Class & Method)

   [JXON 1.x Class & Method](https://github.com/mu-tan8/JXON/wiki/JXON-1.x-Class-Method)

   [JXON 2.x Class & Method](https://github.com/mu-tan8/JXON/wiki/JXON-2.x-Class-Method)

### 参考(Consultation)：

   MDN en-US JXON https: //developer.mozilla.org/en-US/docs/JXON (Unlinked.)

   MDN en-US [How to create a DOM tree](https://developer.mozilla.org/en-US/docs/Web/API/Document_object_model/How_to_create_a_DOM_tree)

   MDN ja-JP [DOM ツリーの作成方法](https://developer.mozilla.org/ja/docs/Web/API/Document_object_model/How_to_create_a_DOM_tree)
