# JXON 2.x 記法

DOMオブジェクトにおいてノードは大きく二つに分けられるため、JXON 2.0以降ではこれに倣い以下の書式となる。

* ## 基本的な書式

  [DocumentTypeDeclaration,..._OrderedNodes_,_ElementNode_,..._OrderedNodes_]

* ## 条件付きノード(OrderedNodes)

  * ### DocumentTypeDeclaration

    {"!doctype":{"publicID":"","systemID":""}}

  * ### Element

    {[_name_]:[..._OrderedNodes_],..._UnOrderedNodes_}

* ## 順序付きノード(OrderedNodes)

  * ### Processing Instruction

    {"?"+_target_:_data_}

  * ### Text

    {"#text":_value_}

  * ### CDATASection

    {"#cdata-section":_value_}

  * ### Comment

    {"#comment":_value_}

* ## 順序無しノード(UnOrderedNodes)

  * ### Namespace

    {"@xmlns":_NamespaceURI_,..._UnOrderedNodes_}

  * ### Attribute

    {"@"+_name_:_value_,..._UnOrderedNodes_}
