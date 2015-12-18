# JXONオブジェクト記法

 JXONオブジェクトには次の記法と規則がある。

 1. 属性(ATTRIBUTE)ノードは@から始まるプロパティ名を属性名としてその値は属性値となる。

    （但し、xmlnsを属性名としては使用することはできないが、@xmlns又は@xmlns:から始まるプロパティ名を

    名前空間(NAMESPACE)として宣言することは可能である）

    処理命令(PROCESSING_INSTRUCTION)ノードは?から始まるプロパティ名を処理命令ターゲット名

    としてその値は処理命令データとなる。

    テキスト(TEXT)ノードは#textをプロパティ名としたその値、コメント(COMMENT)ノードは#commentを

    プロパティ名としたその値となる。

    それら以外のプロパティ名は要素(ELEMENT)ノードの要素名として処理される。

 2. ELEMENTプロパティには複数の値としてELEMENTプロパティやATTRIBUTEプロパティ、TEXTプロパティ

    NAMESPACEプロパティ、或いはテキスト値(nullも含む)を内包することができる。

 3. ELEMENTプロパティには配列を含むこともでき、内包されたオブジェクトやテキスト値はその数だけ

    オブジェクトやテキスト値を含んだ要素が複数生成される。

 4. ATTRIBUTEプロパティには単一の値のみが含まれ、その他のノードプロパティを含むことはできない。

 5. TEXTプロパティには単一の値のみが含まれ、その他のノードプロパティを含むことはできない。

 6. PROCESSING_INSTRUCTIONプロパティには単一の値のみが含まれ、その他のノードプロパティを含むことはできない。

 7. COMMENTプロパティには単一の値のみが含まれ、その他のノードプロパティを含むことはできない。

 8. NAMESPACEプロパティはhttp://から始まるURIとなる値のみが含まれ、その他の値やノードプロパティを

    含むことはできない。

 9. PROCESSING_INSTRUCTIONプロパティ、COMMENTプロパティはXMLに従って以上の条項を遵守しつつ自由に定義する
    ことができる。

 これらを無視したオブジェクトで初期化されるとJXONエラーが発生する。

 以上を踏まえると、以下の様なオブジェクトであれば正しく動作する。

`


    {

         '?xml-stylesheet':' type="text/xsl" href="temp.xsl" ',

         '#comment':'XHTML/JXON',

         'html':{

             '@xmlns':'http://www.w3.org/1999/xhtml',

             '@lang':'ja',

             'head':{

                 'title':'document'

             },

             'body':{

                 'h1':'XHTML',

                 'p':[{

                     '#text':'この文書はXHTMLで書かれたサンプルです。\n',

                     'br':null,

                     '#text':'当然ながら、HTML文書でもあります。'

                 },

                 {

                      '#text':'このサンプル文書の著作権は特に要求しません。'

                 }]

             }

         }

      }



 出力サンプル

 &lt;?xml-stylesheet type="text/xsl" href="temp.xsl" ?&gt;
 &lt;!--XHTML/JXON--&gt;
 &lt;html xmlns="http://www.w3.org/1999/xhtml" lang="ja"&gt;
 &lt;head&gt;&lt;title&gt;document&lt;/title&gt;&lt;/head&gt;
 &lt;body&gt;
 &lt;h1&gt;XHTML&lt;/h1&gt;
 &lt;p&gt;この文書はXHTMLで書かれたサンプルです。
 &lt;br /&gt;当然ながらHTML文書でもあります。&lt;/p&gt;
 &lt;p&gt;このサンプル文書の著作権は特に要求しません。&lt;/p&gt;
 &lt;/body&gt;
 &lt;/html&gt;

