#JXON.jsのクラスとメソッド

### JXON.jsクラス一覧

* JXON クラス

  * new JXON(object) コンストラクタ

  * build(doc) メソッド

  * empty() メソッド

  * toDOM(oDoc) メソッド

  * toDOMString(oDoc) メソッド

  * toJSON() メソッド**（JSON非対応環境のみ）**

* JXONTreeクラス

  * new JXONTree(object) コンストラクタ

  * _Element_ プロパティ

  * @_Attribute_ プロパティ

  * #Text プロパティ

  * empty() メソッド

  * toDOM(oDoc) メソッド

  * toDOMString(oDoc) メソッド

  * toJSON() メソッド**（JSON非対応環境のみ）**

### **JXON**Class

   JXONオブジェクト。子クラスとしてJXONTreeクラスが存在する。

   以下のメソッドを使用するためには、まずこのクラスのコンストラクタで

   JXONオブジェクトを生成する必要がある。

   * **JXON**Constructor

     オブジェクトから検証されたJXONオブジェクトを生成する

     妥当でないオブジェクトを引数にいれるとエラーとなる

     引数にオブジェクトが無ければ空のJXONオブジェクトを返す

     _JXONObject_ = **new JXON(_object_);**

     * **(Object型) object**

          JXON記法で書かれたオブジェクトリテラル。省略可。

     * **(JXONObject型) JXONObject**

          JXONオブジェクト。引数がなければ空のJXONオブジェクト。

   * **build()** Method

     ドキュメントオブジェクトからJXONオブジェクトを生成する

     ※このメソッドはJXONオブジェクトの内容を置換する

     _JXONObject_ = **_JXONObject_.build(_doc_);**

     * **(documentObject型) doc**

          JXONオブジェクトに変換するドキュメントオブジェクト。

     * **(JXONObject型) JXONObject**

          変換されたJXONオブジェクト。

   * **empty()** Method

     JXONオブジェクトから子のJXONTreeオブジェクトを削除する

     ※このメソッドはJXONオブジェクトの内容を変更する

     **(void型)** **_JXONObject_.empty();**

   * **toDOM()** Method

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

   * **toDOMString()** Method

     JXONオブジェクトからHTML文字列に変換したものを返す

     内部ではtoDOM()メソッドがそのまま呼び出されている。

     _HTMLStrings_ = **_JXONObject_.toDOMString(_oDoc_);**

       * **(documentObject型) oDoc**

         toDOM()メソッドの引数に同じ。省略可。

       * **(String型) HTMLStrings**

         変換されたノードオブジェクトのHTML文字列。

         HTML文字列に変換できなければundefinedとなる。

   * **toString()** Method

     JXONオブジェクトを文字列値に変換したものを返す

     _ObjectValue_ = **_JXONObject_.toString();**

       * **(String型) ObjectValue**

         オブジェクトの文字列値。

   * **toJSON()** Method　**（JSON非対応環境のみ）**

     JXONオブジェクトをJSON文字列に変換したものを返す

     JSON対応環境ではこのメソッドは定義されていないため

     エラーとなる

     _JSONString_ = **_JXONObject_.toJSON();**

      * **(String型) JSONString**

        JSON形式の文字列。

### **JXONTree** Class

   JXONオブジェクトの子クラスである。JXON記法で書かれたオブジェクトを

   JXONコンストラクタで初期化するとそのままJXONTreeオブジェクトとなり、

   JavaScriptからはプロパティとして参照やメソッドを呼ぶことができる。

   * **JXONTree** Constructor

     オブジェクトからJXONTreeオブジェクトを生成する

     親クラスのJXONコンストラクタによって自動的に生成されるものであり

     通常は明示的に呼びだす必要はない

     _JXONTreeObject_ = **new JXONTree(_object_);**

      * **(Object型) object**

          JXON記法で書かれたオブジェクトリテラル。省略可。

      * **(JXONObject型) JXONTreeObject**

         JXONTreeオブジェクト。

   * **_Element_** Property

     JXONObjectから該当するElementキー以下のJXONTreeオブジェクトを取得する。

     また、このプロパティは新しいJXONTreeオブジェクトによって内容を上書きすることができる。

     _JXONTree_ = **_JXONObject_._JXONTreeObjectElementKeyNameLiteral_;**

       * **(JXONObject型) _JXONTreeObjectElementKeyNameLiteral_**

         取得するJXONTreeオブジェクトの要素名。プロパティ記述子によってさらに

         下の階層のプロパティを指定することもできる。

       * (様々な型) **JXONTree**

         JXONTreeオブジェクトのプロパティ値。

    **_JXONObject_._JXONTreeObjectElementKeyNameLiteral_** = _JXONTreeObject_;

       * **(JXONObject型) JXONTreeObject**

         新しいJXONTreeオブジェクト。通常はJXONTreeコンストラクタで
         生成したものを入れる。

       * **(JXONObject型) JXONTreeObjectElementKeyNameLiteral**

         上書きする位置のJXONTreeオブジェクト。中身が置き換わる。

   * **_@Attribute_** Property

     _AttributeValue_ = **_JXONObject_._JXONTreeObjectElementKeyNameLiteral[_'@AttributeKeyName'_]_;**

       * **(JXONObject型) JXONTreeObjectElementKeyNameLiteral['@AttributeKeyName']**

         取得するJXONTreeオブジェクトの要素にある属性名。

       * (様々な型) **AttributeValue**

         要素の属性値。

   * **#Text** Property

     _TextValue_ = **_JXONObject_._JXONTreeObjectElementKeyNameLiteral[_'#Text'_]_;**

       * **(JXONObject型) JXONTreeObjectElementKeyNameLiteral['#Text']**

         取得するJXONTreeオブジェクトの要素。

       * (様々な型) **AttributeValue**

         要素のテキスト値。

   * **empty()** Method

     現在位置のJXONTreeオブジェクトから子を削除する

     ※このメソッドはJXONオブジェクトの内容を変更する

     **(void型)** **_JXONTreeObject_.empty();**

   * **toDOM()** Method

     現在位置のJXONTreeオブジェクトからノードオブジェクトに変換したものを返す

     _DOMObjects_ = **_JXONTreeObject_.toDOM(_oDoc_);**

       * **(documentObject型) oDoc**

         ノードを生成するドキュメントオブジェクト。省略可。

       * **(DOMNodeObject型 || DOMNodeListObject型) DOMObjects**

         変換されたDOMノードオブジェクト。

         生成されたノードが複数であればノードリスト配列オブジェクト、

         単体の要素ノードであれば単一の要素ノードオブジェクトである。

         引数が省略された場合はdocumentオブジェクトで生成されたものとなる。

   * **toDOMString()** Method

     現在位置のJXONTreeオブジェクトからHTML文字列に変換したものを返す

     内部ではtoDOM()メソッドがそのまま呼び出されている。

     _HTMLStrings_ = **_JXONTreeObject_.toDOMString(_oDoc_);**

       * **(documentObject型) oDoc**

         toDOM()メソッドの引数に同じ。省略可。

       * **(String型) HTMLStrings**

         変換されたノードオブジェクトのHTML文字列。

         HTML文字列に変換できなければundefinedとなる。

   * **toString()** Method

     現在位置のJXONTreeオブジェクトを文字列値に変換したものを返す

     _ObjectValue_ = **_JXONTreeObject_.toString();**

       * **(String型) ObjectValue**

         オブジェクトの文字列値。

   * **toJSON()** Method　**（JSON非対応環境のみ）**

     現在位置のJXONTreeオブジェクトをJSON文字列に変換したものを返す

     JSON対応環境ではこのメソッドは定義されていないため

     エラーとなる

     _JSONString_ = **_JXONTreeObject_.toJSON();**

      * **(String型) JSONString**

        JSON形式の文字列。
