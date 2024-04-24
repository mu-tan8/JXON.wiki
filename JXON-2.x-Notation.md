# JXON 2.x 記法

DOMオブジェクトにおいてノードは大きく二つに分けられるため、JXON 2.0以降ではこれに倣い以下の書式となる。

* ## 基本的な書式

  [DocumentTypeDeclaration,..._OrderedNodes_,_ElementNode_,..._OrderedNodes_]

  {"0":DocumentTypeDeclaration,"1":_OrderedNode_,...,[_n_]:_ElementNode_,...}

* ## 条件付きノード(OrderedNodes)

  * ### DocumentTypeDeclaration [Optional]

    {"**!doctype**":{"**publicID**":"_PublicIdentifier_","**systemID**":"_SystemIdentifier_"}}

  * ### Element [Required]

    {"_element\_name_":[..._OrderedNodes_],..._UnOrderedNodes_}

* ## 順序付きノード(OrderedNodes) [Optional]

  * ### Processing Instruction

    {"**?**_target_":_data_}

  * ### Text

    {"**#text**":_text\_value_}

  * ### CDATASection

    {"**#cdata-section**":_cdata\_value_}

  * ### Comment

    {"**#comment**":_comment\_value_}

* ## 順序無しノード(UnOrderedNodes) [Optional]

  * ### Namespace

    {"**@xmlns**":_NamespaceURI_,..._UnOrderedNodes_}

    {"**@xmlns:**_prefix_":_NamespaceURI_,..._UnOrderedNodes_}

  * ### Attribute

    {"**@**_attribute\_name_":_attribute\_value_,..._UnOrderedNodes_}

    {"**@**_prefix_**:**_attribute\_name_":_attribute\_value_,...UnOrderedNodes}
