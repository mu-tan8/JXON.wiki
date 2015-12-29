# JXON [Javascript XML Object Notation] 

 JXONとは、XMLからJavascriptオブジェクトへの可換変換を行う

 プログラム群の一般総称である。

 主に、Mozilla Developer Network(以下**MDN**)を中心にライブラリが創られているが、

 ここでは、公式とは違った形式の互換プログラムを提供するものとする。

 github [https://github.com/mu-tan8/JXON.git](https://github.com/mu-tan8/JXON)

### 公式ライブラリとの相違(Difference from MDN Official library)

 公式ライブラリとの主な違いは以下の書式である。

    "keyValue":"String" -> "#text":"String" // TEXT_NODE

    '@xmlns'+':'+prefix:'URI' // NAMESPACE_NODE

    '#comment':(JXON.HTML.HEAD.toDOMString()); // COMMENT_NODE

    '?'+pitarget:'pidata'; // PROCESSING_INSTRUCTION_NODE

 このライブラリは、XML/HTMLの双方で利用することが可能である。

### 動作環境(System Requirements)

 W3C **DocumentObjectModel**(**NameSpaceはDOM Level2**)仕様標準 , **ECMAScript3以降**に対応のこと。

 また、以下の環境で動作することが確認されている。（いずれも最新版を推奨する）

   InternetExplorer(Trident) , Firefox(Gecko) , Safari(Webkit) , GoogleChrome(Blink)

### JXONオブジェクトの記法(JXON Object Notation)

   [JXONObject Notation](https://github.com/mu-tan8/JXON/wiki/JXONObject-Notation)

### JXON.jsのクラスとメソッド(JXON.js Class & Method)

   [JXON.js Class & Method](https://github.com/mu-tan8/JXON/wiki/JXON.js-Class-Method)

### 参考：

   MDN en-US [JXON](https://developer.mozilla.org/en-US/docs/JXON)

