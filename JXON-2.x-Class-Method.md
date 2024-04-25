#JXON 2.xのクラスとメソッド

### JXON 2.xクラス一覧

* JXON クラス

  * new JXON() コンストラクタ //JXONObjectを生成する

  * done イベント // JXONObjectのPromiseが正常に終了した際に発生するイベント

  * fail イベント // JXONObjectのPromiseが失敗した際に発生するイベント

  * ondone プロパティ //JXONObjectにDoneイベント発生時のハンドラを設定する

  * onfail プロパティ //JXONObjectにFailイベント発生時のハンドラを設定する

  * async build(doc|object) メソッド //docドキュメントオブジェクトまたはobjectからJXONObjectを生成する

  * async unbuild(opt) メソッド //optがtrueであればHTMLオブジェクト、それ以外であればXMLオブジェクトを返すPromiseを生成する

  * async stringify() メソッド //JSON文字列を返すPromiseを生成する

* JXONTreeクラス

  * new JXONTree() コンストラクタ //JXONTreeObjectを生成する（ **呼び出すことはできない** ）

  * done イベント // JXONTreeObjectのPromiseが正常に終了した際に発生するイベント

  * fail イベント // JXONTreeObjectのPromiseが失敗した際に発生するイベント

  * ondone プロパティ //JXONTreeObjectにDoneイベント発生時のハンドラを設定する

  * onfail プロパティ //JXONTreeObjectにFailイベント発生時のハンドラを設定する

  * _Element_ プロパティ //JXONTreeObjectの要素キーの値を取得する

  * @_Attribute_ プロパティ //JXONTreeObjectの属性値を取得する

  * @xmlns:_prefix_ プロパティ //JXONTreeObjectの名前空間値を取得する

  * ?_Processing-Instruction_ プロパティ //JXONTreeObjectの処理命令文の値を取得する

  * \#Text プロパティ //JXONTreeObjectのテキスト値を取得する

  * \#Comment プロパティ //JXONTreeObjectのコメント文の値を取得する

  * async branch(object) メソッド //JXONTreeObject配下にobjectから生成したJXONTreeObjectを追加する

  * async graft(doc) メソッド //JXONTreeObject配下にドキュメントオブジェクトから生成したJXONTreeObjectを追加する

  * async write(opt) メソッド //JXONTreeObject配下からドキュメントオブジェクトを生成する

  * async stringify() メソッド //JXONTreeObject配下からJSON文字列を生成する


### **JXON** Class

   JXONオブジェクト。子クラスとしてJXONTree Classが存在する。

   以下のメソッドを使用するためには、まずこのクラスのコンストラクタで

   JXONObjectを生成する必要がある。

   * **JXON** Constructor

     JXONObjectを生成する

     _JXONObject_ = **new JXON();**

     * **(JXONObject型) JXONObject**

          JXONオブジェクト

        const jxon = new JXON();

   * **done** Event

      JXONObjectのPromiseが正常に終了した際に発生するイベント

      (number) 0|1|2|3 = _event_.detail.resultType

       * 0 : resultプロパティの値はJXONObject

       * 1 : resultプロパティの値はString

       * 2 : resultプロパティの値はXMLDocument

       * 3 : resultプロパティの値はHTMLDocument

      (JXONObject) _JXONObject_|(String) _JSON_|(XMLDocument) _XML_|(HTMLDocument) _HTML_ = _event_.detail.result

      * _JXONObject_

        読み込みが完了したJXONObjectへの参照オブジェクト

      * _JSON_

        変換結果のJSON文字列

      * _XML_

        変換結果のXMLオブジェクト

      * _HTML_

        変換結果のHTMLオブジェクト

   * **fail** Event

     JXONObjectのPromiseが失敗した際に発生するイベント

     (Error) Error = _event_.detail.message

   * **ondone** Property

      doneイベント発生時のハンドラを設定・取得する

      _JXONObject_.ondone = _handler_|null

      * **(function) _handler_**

          イベントハンドラとして設定する関数

          doneイベントはJXONObjectのPromiseが成功する度に発生する

   * **onfail** Property

      failイベント発生時のハンドラを設定・取得する

      _JXONObject_.onfail = _handler_|null

      * **(function) _handler_**

          イベントハンドラとして設定する関数

          failイベントはJXONObjectのPromiseが失敗する度に発生する

   * async **build(_doc_|_object_)** Method

     ドキュメントオブジェクトまたはobjectからJXONObjectを生成するPromiseを返す

     ※このメソッドは**JXONObjectの内容を置換**する

     _JXONObject_ = **_JXONObject_.build(_object_);**

     * **(Object型) object**

          JXONオブジェクトに変換するobject、HTMLオブジェクトまたはXMLオブジェクト。

     * **(Promise) JXONObject**

          JXONオブジェクトのPromise。変換に成功するとdoneイベントが発生してJXONオブジェクトが取得できるようになる

         `

             // Promiseベース

             const jxon = new JXON();

             jxon.build(document) // HTMLオブジェクトをJXONObjectに変換する。

                 .then((w)=>console.log(w)) // 成功するとJXONObjectがコンソールに表示される

                 .catch((w)=>console.warn(w)); // 失敗するとErrorがコンソールに表示される

          `
          `

             // Eventベース

             const jxon = new JXON();

             jxon.ondone = (e)=>{console.log(e.detail.result)}; // 成功するとdoneイベントが発生する

             jxon.onfail = (e)=>{console.warn(e.detail.message)}; // 失敗するとfailイベントが発生する

             jxon.build(document); // HTMLオブジェクトをJXONObjectに変換する。

          `

   * async **unbuild(_opt_)** Method

     JXONObjectからHTMLオブジェクトまたはXMLオブジェクトを生成するPromiseを返す

     _DocumentObject_ = **_JXONObject_.unbuild(_opt_);**

     * **(boolean型) opt**

          true: HTMLオブジェクト

          null: XMLオブジェクト

     * **(Promise) DocumentObject**

          JXONオブジェクトのPromise。変換に成功するとdoneイベントが発生してHTMLオブジェクト , XMLオブジェクトが取得できるようになる

     `
         // Promise

         let o = JSON.parse(`[

            {"!doctype":{"publicID":"","systemID":""}},

            {"html":[

               {"body":[

                   {"#text":"\\n"},

                   {"script":[

                       {"#text":"//<!--\\nwindow.onload = (e)=>{\\n\\tconsole.log(\\"test code.\\\\n\\");\\n};\\n//-->"}

                   ],"@type":"text/javascript"}

               ]}

            ],"@xmlns":"http://www.w3.org/1999/xhtml"}

         ]`); // JSON文字列をObjectに変換

         const jxon = new JXON();

         jxon.build(o) // ObjectをJXONObjectに変換する。

             .then((w)=>console.log(w)) // 成功時にはJXONObjectがコンソールに表示される

             .catch((w)=>console.warn(w)); // 失敗時にはErrorがコンソールに表示される

             .then((w)=>Promise.all([

                  w.unbuild().then((x)=>new XMLSerializer().serializeToString(x)) ,

                  w.unbuild(true).then((x)=>x.documentElement.outerHTML)

             ])) // JXONObjectからXML文字列の生成とHTML文字列の生成を同時に行う

             .then((w)=>console.log(...w)) // XMLとHTMLの文字列がそれぞれ生成されたらそれらの文字列がコンソールに表示される

             .catch((w)=>console.warn(...w)); //失敗したならErrorがコンソールに表示される

     `
     `
         // Event

         let o = JSON.parse(`[

            {"!doctype":{"publicID":"","systemID":""}},

            {"html":[

               {"body":[

                   {"#text":"\\n"},

                   {"script":[

                       {"#text":"//<!--\\nwindow.onload = (e)=>{\\n\\tconsole.log(\\"test code.\\\\n\\");\\n};\\n//-->"}

                   ],"@type":"text/javascript"}

               ]}

            ],"@xmlns":"http://www.w3.org/1999/xhtml"}

         ]`); // JSON文字列をObjectに変換

         const jxon = new JXON();

         jxon.ondone = (e)=>{

             switch(e.detail.resultType){

                 case 0 : // JXONObject (buildメソッド成功時)

                      console.log(e.detail.result); // JXONObjectをコンソールに表示させる

                      jxon.unbuild();jxon.unbuild(true); // XMLオブジェクトの生成とHTMLオブジェクトの生成を同時に行う

                      break;

                 case 2 : // XML (unbuild()メソッド成功時)

                      console.log(new XMLSerializer().serializeToString(e.detail.result)); // XML文字列をコンソールに表示させる

                      break;

                 case 3 : // HTML (unbuild(true)メソッド成功時)

                      console.log(e.detail.result.documentElement.outerHTML); // HTML文字列をコンソールに表示させる

                      break;

             }

         }; // doneイベントが発生する度に実行される

         jxon.onfail = (e)=>{

             console.warn(e.detail.message); // failイベントが発生する度にErrorがコンソールに表示される

         };

         jxon.build(o) // ObjectをJXONObjectに変換する。

     `

   * async **stringify()** Method

     JXONObjectを生成するPromiseを返す

     _String_ = **_JXONObject_.stringify();**

     * **(Promise) String**

          JXONオブジェクトのPromise。変換に成功するとdoneイベントが発生してJSON文字列が取得できるようになる

     `

         const jxon = new JXON();

         jxon.ondone = (e)=>{console.log(e.detail.result)}; // doneイベントが発生する度に結果がコンソールに表示される

         jxon.onfail = (e)=>{console.warn(e.detail.message)}; // failイベントが発生する度にErrorがコンソールに表示される

         jxon.build(document) // HTMLオブジェクトをJXONObjectに変換する。

             .then((w)=>console.log(w)) // 成功時にはJXONObjectがコンソールに表示される

             .catch((w)=>console.warn(w)); // 失敗時にはErrorがコンソールに表示される

             .then((w)=>w.stringify()) // JXONObjectを基にJSON文字列を生成する

             .then((w)=>console.log(w)) // 成功時にJSON文字列がコンソールに表示される

             .catch((w)=>console.warn(w)); // 失敗時にErrorがコンソールに表示される

     `




### **JXONTree** Class

   JXONObjectの子クラスである。JXON記法で書かれたオブジェクトを

   JXONコンストラクタで初期化するとそのままJXONTreeObjectとなり、

   JavaScriptからはプロパティとして参照やメソッドを呼ぶことができる。

   * **JXONTree** Constructor

     オブジェクトからJXONTreeObjectを生成する

     親クラスのJXONコンストラクタによって自動的に生成されるものであり、外部から呼び出すことはできない。

     _JXONTreeObject_ = **new JXONTree();**

      * **(JXONTreeObject型) JXONTreeObject**

         JXONTreeオブジェクト。

   * **done** Event

      JXONTreeObjectのPromiseが正常に終了した際に発生するイベント

      (number) 0|1|2|3 = _event_.detail.resultType

       * 0 : resultプロパティの値はJXONObject

       * 1 : resultプロパティの値はString

       * 2 : resultプロパティの値はXMLDocument

       * 3 : resultプロパティの値はHTMLDocument

      (JXONTreeObject) _JXONTreeObject_|(String) _JSON_|(XMLDocument) _XML_|(HTMLDocument) _HTML_ = _event_.detail.result

      * _JXONTreeObject_

        読み込みが完了したJXONTreeObjectへの参照オブジェクト

      * _JSON_

        変換結果のJSON文字列

      * _XML_

        変換結果のXMLオブジェクト

      * _HTML_

        変換結果のHTMLオブジェクト

   * **fail** Event

     JXONTreeObjectのPromiseが失敗した際に発生するイベント

     (Error) Error = _event_.detail.message

   * **ondone** Property (inherit)

      doneイベント発生時のハンドラを設定・取得する

      _JXONTreeObject_.ondone = _handler_|null

      * **(function) _handler_**

          イベントハンドラとして設定する関数

          doneイベントはJXONObjectのPromiseが成功する度に発生する

   * **onfail** Property (inherit)

      failイベント発生時のハンドラを設定・取得する

      _JXONTreeObject_.onfail = _handler_|null

      * **(function) _handler_**

          イベントハンドラとして設定する関数

          failイベントはJXONObjectのPromiseが失敗する度に発生する



   * async **stringify()** Method

     JSONを生成するPromiseを返す

     _String_ = **_JXONObject_.stringify();**

     * **(Promise) String**

          JXONオブジェクトのPromise。変換に成功するとdoneイベントが発生してJSON文字列が取得できるようになる

     `

         const jxon = new JXON();

         jxon.ondone = (e)=>{console.log(e.detail.result)}; // doneイベントが発生する度に結果がコンソールに表示される

         jxon.onfail = (e)=>{console.warn(e.detail.message)}; // failイベントが発生する度にErrorがコンソールに表示される

         jxon.build(document) // HTMLオブジェクトをJXONObjectに変換する。

             .then((w)=>console.log(w)) // 成功時にはJXONObjectがコンソールに表示される

             .catch((w)=>console.warn(w)); // 失敗時にはErrorがコンソールに表示される

             .then(async(w)=>await w[1]) // JXONObjectの1番目のノードを参照する

             .then((w)=>w.stringify()) // JXONTreeObjectを基にJSON文字列を生成する

             .then((w)=>console.log(w)) // 成功時にJSON文字列がコンソールに表示される

             .catch((w)=>console.warn(w)); // 失敗時にErrorがコンソールに表示される

     `

