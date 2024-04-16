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

  * new JXONTree() コンストラクタ //JXONTreeObjectを生成する**（呼び出すことはできない）**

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

         jxon.ondone = (e)=>{console.log(e)}; // doneイベントが発生するとJXONObjectがコンソールに表示される

         jxon.onfail = (e)=>{console.warn(e)}; // failイベントが発生するとErrorがコンソールに表示される

         jxon.build(document) // HTMLオブジェクトをJXONObjectに変換する。

             .then((w)=>console.log(w)) // ondoneと同じ結果になる

             .catch((w)=>console.warn(w)); // onfailと同じ結果になる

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
