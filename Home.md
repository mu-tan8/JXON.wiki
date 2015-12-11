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

### JXONクラスとJXONTreeクラス、メソッド

 * **JXON**クラス

   JXONオブジェクト。子クラスとしてJXONTreeクラスが存在する。

   以下のメソッドを使用するためには、まずこのクラスのコンストラクタで

   JXONオブジェクトを生成する必要がある。

   * **JXON**コンストラクタ

     オブジェクトから検証されたJXONオブジェクトを生成する

     妥当でないオブジェクトを引数にいれるとエラーとなる

     引数にオブジェクトが無ければ空のJXONオブジェクトを返す

     _JXONObject_ = **new JXON(_object_)**;

        * **(Object型) object**

          JXON記法で書かれたオブジェクトリテラル。省略可。

        * **(JXONObject型) JXONObject**

          JXONオブジェクト。引数がなければ空のJXONオブジェクト。

   * **build()**メソッド

     ドキュメントオブジェクトからJXONオブジェクトを生成する

     ※このメソッドはJXONオブジェクトの内容を置換する

     _JXONObject_ = **_JXONObject_.build(_doc_);**

        * **(documentObject型) doc**

          JXONオブジェクトに変換するドキュメントオブジェクト。

        * **(JXONObject型) JXONObject**

          変換されたJXONオブジェクト。

   * **empty()**メソッド

     JXONオブジェクトから子のJXONTreeオブジェクトを削除する

     ※このメソッドはJXONオブジェクトの内容を変更する

     **(void型)** **_JXONObject_.empty();**

   * **toDOM()**メソッド

     JXONオブジェクトからノードオブジェクトに変換したものを返す

     JXONオブジェクトがノード断片に相当するものであればノードリストが返される

     引数にドキュメントオブジェクトを入れるとそのドキュメントオブジェクトによって

     ノードオブジェクトが生成される。省略するとデフォルトのブラウザオブジェクトの

     documentオブジェクトでノードが生成される。

     _DOMObjects_ = **_JXONObject_.toDOM(_oDoc_);**

       * **(documentObject型) oDoc**

         ノードを生成するドキュメントオブジェクト。省略可。

       * **(DOMNodeObject型 || DOMNodeListObject型) DOMObjects**

         変換されたDOMノードオブジェクト。

         生成されたノードが複数であればノードリスト配列オブジェクト、

         単体の要素ノードであれば単一の要素ノードオブジェクトである。

         引数が省略された場合はdocumentオブジェクトで生成されたものとなる。

   * **toDOMString()**メソッド

     JXONオブジェクトからHTML文字列に変換したものを返す

     内部ではtoDOM()メソッドがそのまま呼び出されている。

     _HTMLStrings_ = **_JXONObject_.toDOMString(_oDoc_);**

       * **(documentObject型) oDoc**

         toDOM()メソッドの引数に同じ。省略可。

       * **(String型) HTMLStrings**

         変換されたノードオブジェクトのHTML文字列。

         HTML文字列に変換できなければundefinedとなる。

   * **toString()**メソッド

     JXONオブジェクトを文字列値に変換したものを返す

     _ObjectValue_ = **_JXONObject_.toString();**

       * **(String型) ObjectValue**

         オブジェクトの文字列値。

   * **toJSON()**メソッド　**（JSON非対応環境のみ）**

     JXONオブジェクトをJSON文字列に変換したものを返す

     JSON対応環境ではこのメソッドは定義されていないため

     エラーとなる

     _JSONString_ = **_JXONObject_.toJSON();**

      * **(String型) JSONString**

        JSON形式の文字列。

 * **JXONTree**クラス

   JXONオブジェクトの子クラスである。JXON記法で書かれたオブジェクトを

   JXONコンストラクタで初期化するとそのままJXONTreeオブジェクトとなり、

   JavaScriptからはプロパティとして参照やメソッドを呼ぶことができる。

   * **JXONTree**コンストラクタ

     オブジェクトからJXONTreeオブジェクトを生成する

     親クラスのJXONコンストラクタによって自動的に生成されるものであり

     明示的に呼びだす必要はない

     _JXONTreeObject_ = **new JXONTree(_object_);**

       * **(JXONObject型) JXONTreeObject**

         

MDN en-US [JXON](https://developer.mozilla.org/en-US/docs/JXON)
