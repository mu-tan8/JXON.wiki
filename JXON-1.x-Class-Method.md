#JXON 1.xのクラスとメソッド

### JXON 1.xクラス一覧

* JXON クラス

  * new JXON(object) コンストラクタ //objectからJXONObjectを生成する

  * $NAMESPACES プロパティ //JXONObject内の全ての@xmlnsを含んでいる

    連想配列を取得する

  * build(doc) メソッド //docドキュメントオブジェクトからJXONObjectを生成する

  * empty() メソッド //JXONObjectを空にする

  * appendBranch(object) メソッド //objectをJXONTreeObjectに変換して追加する

  * validate() メソッド //JXONObjectを再検証し未初期化のオブジェクトがあれば

    JXONTreeコンストラクタで部分的に初期化される

  * toDOM(oDoc) メソッド //JXONObjectから生成されたDOMNodeObjectを返す

  * toDOMString(oDoc) メソッド //JXONObjectから生成されたHTML文字列を返す

  * toString() メソッド //オブジェクトの文字列を返す

  * toJSON() メソッド**（JSON非対応環境のみ）** //JSON文字列を返す

* JXONTreeクラス

  * new JXONTree(object) コンストラクタ //objectからJXONTreeObjectを生成する

  * _Element_ プロパティ //JXONTreeObjectの要素キーの値を取得・代入する

  * @_Attribute_ プロパティ //JXONTreeObjectの属性値を取得・代入する

  * @xmlns:_prefix_ プロパティ //JXONTreeObjectの名前空間値を取得・代入する

  * ?_Processing-Instruction_ プロパティ //JXONTreeObjectの処理命令文の値を取得・代入する

  * \#Text プロパティ //JXONTreeObjectのテキスト値を取得・代入する

  * \#Comment プロパティ //JXONTreeObjectのコメント文の値を取得・代入する

  * empty() メソッド //現在位置の中のJXONTreeObjectを空にする

  * appendBranch(object) メソッド //現在位置のJXONTreeObjectにobjectを変換して追加する

  * toDOM(oDoc) メソッド //現在位置のJXONTreeObjectからDOMNodeを返す

  * toDOMString(oDoc) メソッド //現在位置のJXONTreeObjectからHTML文字列を返す

  * toString() メソッド //オブジェクトの文字列を返す

  * toJSON() メソッド**（JSON非対応環境のみ）** //JSON文字列を返す

### **JXON** Class

   JXONオブジェクト。子クラスとしてJXONTree Classが存在する。

   以下のメソッドを使用するためには、まずこのクラスのコンストラクタで

   JXONObjectを生成する必要がある。

   * **JXON** Constructor

     Objectから検証されたJXONObjectを生成する

     妥当でないオブジェクトであればデバッグコンソールにエラーが表示され

     該当部分はスキップされるか未定義値が代入される

     正常に処理が出来ない場合や引数にObjectが無ければ空のJXONObjectを返す

     _JXONObject_ = **new JXON(_object_);**

     * **(Object型) object**

          JXON記法で書かれたオブジェクトリテラル。省略可。

     * **(JXONObject型) JXONObject**

          JXONオブジェクト。引数がなければ空のJXONオブジェクト。

    `

        var XHTMLjxon = new JXON({'?xml-stylesheet':' type="text/xsl" href="temp.xsl" ',

        'html':{'@xmlns':'http://www.w3.org/1999/xhtml','@lang':'ja',

        'head':{'title':'document'},'body':{'p':null}}});

    `

   * **$NAMESPACES** Property

     最上位のJXONObjectにのみ含まれるプロパティ。通常は内部で使用するため

     明示的に呼びだす必要はない。

     JXONコンストラクタによる初期化やvalidate()メソッドによる検証

     或いはbuild()メソッドによるJXONObjectの生成によって生成される。

     _NameSpaces_ = **_JXONObject_['$NAMESPACES'];**

      * **(Object型) NameSpaces**

          JXONObjectに含まれる全ての@xmlns:_prefix_プロパティの

          連想配列。NameSpaces['@xmlns:prefix']で参照できる。

   * **build()** Method

     ドキュメントオブジェクトからJXONObjectを生成する

     JXONObjectがすでにあるならば、削除されてから新しく生成される。

     ※このメソッドは**JXONObjectの内容を置換**する

     _JXONObject_ = **_JXONObject_.build(_doc_);**

     * **(documentObject型) doc**

          JXONオブジェクトに変換するドキュメントオブジェクト。

     * **(JXONObject型) JXONObject**

          変換されたJXONオブジェクト。

    `

         var oXHR = new XMLHttpRequest();

         var jxon = new JXON({'html':{'head':{'title':'error'},'body':'request failed'}});

         oXHR.onload = function (){

            jxon.build(oXHR.responseXML); //jxonの内容がoXHRで取得したXMLのJXONObjectに置き換わる。

         }

         oXHR.open('get','./xhtml.xml');

         oXHR.send(null);

    `

   * **empty()** Method

     JXONObjectから子のJXONTreeObjectを削除する

     ※このメソッドは**JXONObjectの内容を変更**する

     **(void型)** **_JXONObject_.empty();**

   * **appendBranch()** Method

     JXONObjectにObjectから変換されたJXONTreeObjectを追加する

     ※このメソッドは**JXONObjectの内容を変更**する

     _JXONTreeObject_ = **_JXONObject_.appendBranch(_object_);**

       * **(Object型) object**

         追加するJXON記法で書かれたオブジェクトリテラル。

       * **(JXONObject型) JXONTreeObject**

         変更されたJXONオブジェクトと同じもの。

     `

          alert(JSON.stringify(new JXON({'#comment':'html'})

          .appendBranch({'HTML':{'HEAD':{'TITLE':'document'},'BODY':null}})));

          //{"#comment":"html","HTML":{"HEAD":{"TITLE":"document"},"BODY":null}}が表示される

     `

   * **validate()** Method

     JXONObjectを再検証し、未初期化のオブジェクトがあれば部分的に初期化する

     ※このメソッドは**内容によりJXONObject内の一部の型を変更**する

     _flag_ = **_JXONObject_.validate();**

     * **(Boolean型) flag** 

       検証を完了できたかどうか。

       trueならば正常に検証完了、falseならば検証失敗を示す。

   * **toDOM()** Method

     JXONオブジェクトからDOMNodeObjectに変換したものを返す

     引数にドキュメントオブジェクトを入れるとそのドキュメントオブジェクトによって

     ノードオブジェクトが生成される。省略するとデフォルトのブラウザオブジェクトの

     documentオブジェクトでノードが生成される。

     _DOMObjects_ = **_JXONObject_.toDOM(_oDoc_);**

       * **(documentObject型) oDoc**

         ノードを生成するドキュメントオブジェクト。省略可。

       * **(DOMDocumentFragmentObject型 || DOMNodeListObject型) DOMObjects**

         変換されたDOMノードオブジェクト。

         引数によって渡されたオブジェクトがDocumentFragmentに対応しているならば

         生成されたDocumentFragmentオブジェクトをそのまま返し、対応していなければ

         ノードの数に関係なくノードリスト配列オブジェクトを返す。

         引数が省略された場合はdocumentオブジェクトで生成されたものとなる。

    `
        jxon.toDOM(); //responseXMLと内容がほぼ同じ結果になる。
    `

   * **toDOMString()** Method

     JXONオブジェクトからHTML文字列に変換したものを返す

     内部ではtoDOM()メソッドがそのまま呼び出されている。

     _HTMLStrings_ = **_JXONObject_.toDOMString(_oDoc_);**

       * **(documentObject型) oDoc**

         toDOM()メソッドの引数に同じ。省略可。

       * **(String型) HTMLStrings**

         変換されたノードオブジェクトのHTML文字列。

         HTML文字列に変換できなければundefinedとなる。

         
    `

        HTMLStrings = jxon.toDOMString(oDoc);

        // nearly equal code.

        //HTMLStrings = jxon.toDOM(oDoc).innerHTML;

    `

   * **toString()** Method

     JXONオブジェクトを文字列値に変換したものを返す

     ※このメソッドによってグローバルメソッドtoString()はオーバーライドされている。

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

    `

         if (this.JXON){

            JSON.stringify(jxon); // JSON Support equal code.

         }else{

            jxon.toJSON(); // JSON not Support.

         }

     `

### **JXONTree** Class

   JXONObjectの子クラスである。JXON記法で書かれたオブジェクトを

   JXONコンストラクタで初期化するとそのままJXONTreeObjectとなり、

   JavaScriptからはプロパティとして参照やメソッドを呼ぶことができる。

   * **JXONTree** Constructor

     オブジェクトからJXONTreeObjectを生成する

     親クラスのJXONコンストラクタによって自動的に生成されるものであり

     通常は明示的に呼びだす必要はない

     _JXONTreeObject_ = **new JXONTree(_object_);**

      * **(Object型) object**

          JXON記法で書かれたオブジェクトリテラル。省略可。

      * **(JXONObject型) JXONTreeObject**

         JXONTreeオブジェクト。

   * **_Element_** Property

     JXONObjectから該当するElementキー以下のJXONTreeObjectを取得する。

     また、このプロパティは新しいJXONTreeObjectによって内容を上書きすることができる。

     _JXONTree_ = **_JXONObject_._JXONTreeObjectElementKeyNameLiteral_;**

       * **(JXONObject型) _JXONTreeObjectElementKeyNameLiteral_**

         取得するJXONTreeオブジェクトの要素名。要素名の文字の大小は区別される。

         プロパティ記述子によってさらに下の階層のプロパティを指定することもできる。

       * (様々な型) **JXONTree**

         JXONTreeオブジェクトのプロパティ値。

    `

         var HTMLjxon = new JXON({'HTML':{'HEAD':{'TITLE':'document'},'BODY':{'H1':{'#text':'JXON','@ALIGN':'left'},

         'H3':[{'#text':'JXON[JavaScriptXMLObjectNotation]'},{'#text':'JSON[JavaScriptObjectNotation]'}]}}});

         alert(HTMLjxon.HTML.HEAD.TITLE); //documentが表示される

         HTMLjxon.HTML.BODY.H3.empty(); //H3以下の全てのプロパティ内容が消える

    `

    **_JXONObject_._JXONTreeObjectElementKeyNameLiteral_** = _JXONTreeObject_;

       * **(JXONObject型) JXONTreeObject**

         新しいJXONTreeオブジェクト。通常はJXONTreeコンストラクタで
         生成したものを入れる。

       * **(JXONObject型) JXONTreeObjectElementKeyNameLiteral**

         上書きする位置のJXONTreeオブジェクト。中身が置き換わる。

    `
         HTMLjxon.HTML.BODY.H3 = new JXONTree({'#text':'JXON'}); //'H3':{'#text':JXON}に置き換わる
    `

   * **?_ProcessingInstruction_** Property

     _PIData_ = **_JXONTreeObject_[_'?PITargetKeyName'_];**

       * **(JXONObject型) JXONTreeObject['?PITargetKeyName']**

         取得するJXONTreeオブジェクトの処理命令名。

       * (様々な型) **PIData**

         処理命令のデータ値。

    `
        alert(XHTMLjxon['?xml-stylesheet']); //  type="text/xsl" href="temp.xsl" が表示される
    `

   * **@_Attribute_** Property

     _AttributeValue_ = **_JXONObject_._JXONTreeObjectElementKeyNameLiteral_[_'@AttributeKeyName'_];**

       * **(JXONObject型) JXONTreeObjectElementKeyNameLiteral['@AttributeKeyName']**

         取得するJXONTreeオブジェクトの要素にある属性名。

       * (様々な型) **AttributeValue**

         要素の属性値。

    `
        HTMLjxon.HTML.BODY.H1['@ALIGN'] = 'center'; //ALIGN属性がcenterに置き換わる
    `

   * **@xmlns:_prefix_** Property

     _URIValue_ = **_JXONObject_._JXONTreeObjectElementKeyNameLiteral_[_'@xmlns:prefix'_];**

       * **(JXONObject型) JXONTreeObjectElementKeyNameLiteral['@xmlns:prefix']**

         取得するJXONTreeオブジェクトの要素にある名前空間の接頭辞。

      * **(String型)** **URIValue**

        要素の名前空間URI。

    `
        alert(XHTMLjxon.html['@xmlns']); //デフォルト名前空間のhttp://www.w3.org/1999/xhtmlが表示される
    `

   * **#Text** Property

     _TextValue_ = **_JXONObject_._JXONTreeObjectElementKeyNameLiteral_['#Text'];**

       * **(JXONObject型) JXONTreeObjectElementKeyNameLiteral['#Text']**

         取得するJXONTreeオブジェクトの要素。

       * (様々な型) **TextValue**

         要素のテキスト値。

    `
         alert(HTMLjxon.HTML.BODY.H3['#text']); //JXONが表示される
    `


   * **#Comment** Property

     _CommentContent_ = **_JXONTreeObject_['#Comment'];**

       * **(JXONObject型) JXONTreeObject['#Comment']**

         取得するJXONTreeオブジェクトのコメント文。

       * (様々な型) **CommentContent**

         コメント文の内容。

   * **empty()** Method

     カレントJXONTreeObjectから子を削除する

     ※このメソッドは**JXONObjectの内容を変更**する

     **(void型)** **_JXONTreeObject_.empty();**

   * **appendBranch()** Method

     カレントJXONTreeObjectにObjectから変換されたJXONTreeObjectを追加する

     ※このメソッドは**JXONObjectの内容を変更**する

     _JXONTreeObject_ = **_JXONTreeObject_.appendBranch(_object_);**

       * **(Object型) object**

         追加するJXON記法で書かれたオブジェクトリテラル。

       * **(JXONObject型) JXONTreeObject**

         変更されたJXONオブジェクトと同じもの。

     `

          jxon.html.body.appendBranch({'p':{'#text':jxon.html.head.toDOMString()}});

          //jxon.html.bodyにhead内の中身をp['#text']として追加する

     `

   * **toDOM()** Method

     カレントJXONTreeObjectからDOMNodeObjectに変換したものを返す

     _DOMObjects_ = **_JXONTreeObject_.toDOM(_oDoc_);**

       * **(documentObject型) oDoc**

         ノードを生成するドキュメントオブジェクト。省略可。

       * **(DOMDocumentFragmentObject型 || DOMNodeListObject型) DOMObjects**

         変換されたDOMノードオブジェクト。

         JXONクラスのtoDOM()メソッドに同じものである。

         引数が省略された場合はdocumentオブジェクトで生成されたものとなる。

     `

          document.body.appendChild(HTMLjxon.HTML.BODY.toDOM());

          //document.bodyにHTMLjxonのBODYの中身がノードに変換されて追加される。

     `

   * **toDOMString()** Method

     カレントJXONTreeObjectからHTML文字列に変換したものを返す

     内部ではtoDOM()メソッドがそのまま呼び出されている。

     _HTMLStrings_ = **_JXONTreeObject_.toDOMString(_oDoc_);**

       * **(documentObject型) oDoc**

         toDOM()メソッドの引数に同じ。省略可。

       * **(String型) HTMLStrings**

         変換されたノードオブジェクトのHTML文字列。

         HTML文字列に変換できなければundefinedとなる。

     `

          jxon.html.head = new JXONTree({'#comment':jxon.html.head.toDOMString()});

          //jxonのheadの中身をHTML文字列化して#commentプロパティとして自身を上書きする

     `

   * **toString()** Method

     カレントJXONTreeObjectを文字列値に変換したものを返す

     ※このメソッドによってグローバルメソッドtoString()はオーバーライドされている。

     _ObjectValue_ = **_JXONTreeObject_.toString();**

       * **(String型) ObjectValue**

         オブジェクトの文字列値。

   * **toJSON()** Method　**（JSON非対応環境のみ）**

     カレントJXONTreeObject内をJSON文字列に変換したものを返す

     JSON対応環境ではこのメソッドは定義されていないため

     エラーとなる

     _JSONString_ = **_JXONTreeObject_.toJSON();**

      * **(String型) JSONString**

        JSON形式の文字列。