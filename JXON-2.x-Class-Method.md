#JXON 2.xのクラスとメソッド

### JXON 2.xクラス一覧

* JXON クラス

  * new JXON() コンストラクタ //JXONObjectを生成する

  * ondone プロパティ //JXONObjectにDoneイベント発生時のハンドラを設定する

  * onfail プロパティ //JXONObjectにFailイベント発生時のハンドラを設定する

  * build(doc|object) メソッド //docドキュメントオブジェクトまたはobjectからJXONObjectを生成する

  * unbuild(opt) メソッド //optがtrueであればHTMLオブジェクト、それ以外であればXMLオブジェクトを返すPromiseを生成する

  * stringify() メソッド //JSON文字列を返すPromiseを生成する

* JXONTreeクラス

  * new JXONTree() コンストラクタ //JXONTreeObjectを生成する（ **呼び出すことはできない** ）

  * _Element_ プロパティ //JXONTreeObjectの要素キーの値を取得する

  * @_Attribute_ プロパティ //JXONTreeObjectの属性値を取得する

  * @xmlns:_prefix_ プロパティ //JXONTreeObjectの名前空間値を取得する

  * ?_Processing-Instruction_ プロパティ //JXONTreeObjectの処理命令文の値を取得する

  * \#Text プロパティ //JXONTreeObjectのテキスト値を取得する

  * \#Comment プロパティ //JXONTreeObjectのコメント文の値を取得する

  * branch(object)  //

  * graft(doc)  //

  * write(opt)  //

  * stringify()  //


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

   * **ondone** Property

      doneイベント発生時のハンドラを設定・取得する

      _JXONObject_.ondone = _handler_|null

      * **(function) _handler_**

          イベントハンドラとして設定する関数

          doneイベントはJXONObjectのPromiseが成功する度に発生する

   * **done** Event

      (number) 0|1|2|3 = _event_.detail.resultType

          0 : JXONObject

          1 : String

          2 : XML

          3 : HTML

      (JXONObject) JXONObject|(String) JSON|(XML) XML|(HTML) HTML = _event_.detail.result

   * **onfail** Property

      failイベント発生時のハンドラを設定・取得する

      _JXONObject_.onfail = _handler_|null

      * **(function) _handler_**

          イベントハンドラとして設定する関数

          failイベントはJXONObjectのPromiseが失敗する度に発生する

   * **fail** Event

     (Error) Error = _event_.detail.message

   * **build(_doc_|_object_)** Method

     ドキュメントオブジェクトまたはobjectからJXONObjectを生成するPromiseを返す

     ※このメソッドは**JXONObjectの内容を置換**する

     _JXONObject_ = **_JXONObject_.build(_object_);**

     * **(Object型) object**

          JXONオブジェクトに変換するobject、HTMLオブジェクトまたはXMLオブジェクト。

     * **(Promise) JXONObject**

          JXONオブジェクトのPromise。変換に成功するとdoneイベントが発生してJXONオブジェクトが取得できるようになる

     `

         const jxon = new JXON();

         jxon.ondone = (e)=>{console.log(e.detail.result)}; // doneイベントが発生するとJXONObjectがコンソールに表示される

         jxon.onfail = (e)=>{console.warn(e.detail.message)}; // failイベントが発生するとErrorがコンソールに表示される

         jxon.build(document) // HTMLオブジェクトをJXONObjectに変換する。

             .then((w)=>console.log(w)) // ondoneと同じ結果になる

             .catch((w)=>console.warn(w)); // onfailと同じ結果になる

     `

   * **unbuild(_opt_)** Method

     JXONObjectからHTMLオブジェクトまたはXMLオブジェクトを生成するPromiseを返す

     _DocumentObject_ = **_JXONObject_.unbuild(_opt_);**

     * **(boolean型) opt**

          true: HTMLオブジェクト

          null: XMLオブジェクト

     * **(Promise) DocumentObject**

          JXONオブジェクトのPromise。変換に成功するとdoneイベントが発生してHTMLオブジェクト , XMLオブジェクトが取得できるようになる

     `

         const jxon = new JXON();

         jxon.ondone = (e)=>{console.log(e.detail.result)}; // doneイベントが発生する度に結果がコンソールに表示される

         jxon.onfail = (e)=>{console.warn(e.detail.message)}; // failイベントが発生する度にErrorがコンソールに表示される

         jxon.build(document) // HTMLオブジェクトをJXONObjectに変換する。

             .then((w)=>console.log(w)) // 成功時にはJXONObjectがコンソールに表示される

             .catch((w)=>console.warn(w)); // 失敗時にはErrorがコンソールに表示される

             .then((w)=>Promise.all([

                  w.unbuild().then((x)=>new XMLSerializer().serializeToString(x)) ,

                  w.unbuild(true).then((x)=>x.documentElement.outerHTML)

             ])) // JXONObjectからXML文字列の生成とHTML文字列の生成を同時に行う

             .then((w)=>console.log(...w)) // XMLとHTMLの文字列がそれぞれ生成されたらそれらの文字列がコンソールに表示される

             .catch((w)=>console.warn(...w)); //失敗したならErrorがコンソールに表示される

     `


   * **stringify()** Method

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

      * **(JXONObject型) JXONTreeObject**

         JXONTreeオブジェクト。
