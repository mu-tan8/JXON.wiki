# JXON 2.x 記法

DOMオブジェクトにおいてノードは大きく二つに分けられるため、JXON 2.0以降ではこれに倣い以下の書式となる。

* ## 基本的な書式

  [DocumentTypeDeclaration,..._OrderedNodes_,_ElementNode_,..._OrderedNodes_]

  {"0":DocumentTypeDeclaration,"1":_OrderedNode_,...,"_n_":_ElementNode_,...}

* ## 条件付きノード(CondOrderedNodes)

  * ### 文書型宣言（省略可） DocumentTypeDeclaration [Optional]

    JXONオブジェクトの最上部の先頭にのみ存在可能なオブジェクト。

    形式は以下のとおりである。

    {"**!doctype**":{"**publicID**":"_PublicIdentifier_","**systemID**":"_SystemIdentifier_"}}

    &lt;!DOCTYPE _element\_name_ PUBLIC "_PublicIdentifier_" SYSTEM "_SystemIdentifier_" &gt;

    {"**!doctype**":{"**publicID**":"","**systemID**":""}}

    &lt;!DOCTYPE _element\_name_ &gt;

  * ### 要素ノード（必須） Element Node [Required]

    要素ノードの構造を示すオブジェクト。

    文書によりルールが異なるが、同名の要素が複数存在する場合もある（循環参照ではない）。

    JXONオブジェクトの最上部では必ず１つ必要となるオブジェクト。

    デフォルト名前空間に所属する要素ノードの書式

    {"_element\_name_":[...(_OrderedNodes_ || _ElementNodes_)] || null,..._UnOrderedNodes_}

    <_element\_name_ _UnOrderedNodes_>_OrderedNodes_||_ElementNodes_</_element\_name_>

    特定の名前空間に所属する要素ノードの書式

    {"_prefix_**:**_element\_name_":[...(_OrderedNodes_ || _ElementNodes_)] || null,..._UnOrderedNodes_}

    <_prefix_:_element\_name_ _UnOrderedNodes_>_OrderedNodes_||_ElementNodes_</_prefix_:_element\_name_>

* ## 順序付きノード（省略可）(OrderedNodes) [Optional]

  * ### 処理命令ノード  Processing Instruction Node

    {"**?**_target_":_data_}

    &lt;?_target_ _data_?&gt;

  * ### テキストノード  Text Node

    {"**#text**":_text\_value_}

    <_any-element_>**_text\_value_**</_eny-element_>

  * ### 文字データ区域ノード  CDATASection Node

    {"**#cdata-section**":_cdata\_value_}

    &lt;![CDATA[_cdata\_value_]]&gt;

  * ### コメントノード  Comment Node

    {"**#comment**":_comment\_value_}

    &lt;!--_comment\_value_--&gt;

* ## 順不同ノード（省略可）(UnOrderedNodes) [Optional]

  * ### 名前空間ノード  Namespace Node

    デフォルト名前空間ノードの書式

    {"**@xmlns**":_NamespaceURI_,..._UnOrderedNodes_}

    <_any-element_ **xmlns="_NamespaceURI_"** _UnOrderedNodes_>_any_values_</_any-element_>

    特定の名前空間ノードの書式

    {"**@xmlns:**_prefix_":_NamespaceURI_,..._UnOrderedNodes_}

    <_any-element_ **xmlns:_prefix_="_NamespaceURI_"** _UnOrderedNodes_>_any_values_</_any-element_>

  * ### 属性ノード  Attribute Node

    名前空間を持たない属性ノードの書式

    {"**@**_attribute\_name_":_attribute\_value_,..._UnOrderedNodes_}

    <_any-element_ **_attribute\_name_="_attribute\_value_"** _UnOrderedNodes_>_any_values_</_any-element_>

    名前空間に所属する属性ノードの書式

    {"**@**_prefix_**:**_attribute\_name_":_attribute\_value_,..._UnOrderedNodes_}

    <_any-element_ **_prefix_:_attribute\_name_="_attribute\_value_"** _UnOrderedNodes_>_any_values_</_any-element_>


* ## 例

  // JXON

  `[{"!doctype":{"publicID":"","systemID":""}},{"?xml-stylesheet":"href=\"#\" type=\"text/xsl\" "},{"#comment":" comment "},{"xsl:stylesheet":[{"xsl:output":{"@method":"xml"}},{"xsl:template":[{"html":[{"head":[{"title":[{"#text":"example"}]}]},{"body":[{"script":[{"#cdata-section":"//<!--\nalert(\"\");\n//-->"}]},{"#comment":"\ncomment\n"}]}],"@xmlns":"http://www.w3.org/1999/xhtml","@lang":"ja"}],"@match":"/"}],"@xmlns:xsl":"http://www.w3.org/1999/XSL/Transform","@version":"1.0","@xmlns:xsl":"http://www.w3.org/1999/XSL/Transform","@xmlns":"http://www.w3.org/1999/xhtml"}]`

  // XML

  `<!DOCTYPE xsl:stylesheet><?xml-stylesheet href="#" type="text/xsl" ?><!-- comment --><xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0"><xsl:output method="xml"/><xsl:template match="/"><html xmlns="http://www.w3.org/1999/xhtml" lang="ja"><head><title>example</title></head><body><script><![CDATA[//<!--
alert("");
//-->]]></script><!--
comment
--></body></html></xsl:template></xsl:stylesheet>`
