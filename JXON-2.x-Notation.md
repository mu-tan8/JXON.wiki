# JXON 2.x 記法

DOMオブジェクトにおいてノードは大きく二つに分けられるため、JXON 2.0以降ではこれに倣い以下の書式となる。

* ## 基本的な書式

  [DocumentTypeDeclaration,..._OrderedNodes_,_ElementNode_,..._OrderedNodes_]

  {"0":DocumentTypeDeclaration,"1":_OrderedNode_,...,"_n_":_ElementNode_,...}

* ## 条件付きノード(OrderedNodes)

  * ### DocumentTypeDeclaration [Optional]

    {"**!doctype**":{"**publicID**":"_PublicIdentifier_","**systemID**":"_SystemIdentifier_"}}

  * ### Element Node [Required]

    {"_element\_name_":[..._OrderedNodes_],..._UnOrderedNodes_}

* ## 順序付きノード(OrderedNodes) [Optional]

  * ### Processing Instruction Node

    {"**?**_target_":_data_}

  * ### Text Node

    {"**#text**":_text\_value_}

  * ### CDATASection Node

    {"**#cdata-section**":_cdata\_value_}

  * ### Comment Node

    {"**#comment**":_comment\_value_}

* ## 順序無しノード(UnOrderedNodes) [Optional]

  * ### Namespace Node

    {"**@xmlns**":_NamespaceURI_,..._UnOrderedNodes_}

    {"**@xmlns:**_prefix_":_NamespaceURI_,..._UnOrderedNodes_}

  * ### Attribute Node

    {"**@**_attribute\_name_":_attribute\_value_,..._UnOrderedNodes_}

    {"**@**_prefix_**:**_attribute\_name_":_attribute\_value_,..._UnOrderedNodes_}

* ## 例

  // JXON

  `[{"!doctype":{"publicID":"","systemID":""}},{"?xml-stylesheet":"href=\"#\" type=\"text/xsl\" "},{"#comment":" comment "},{"xsl:stylesheet":[{"xsl:output":{"@method":"xml"}},{"xsl:template":[{"html":[{"head":[{"title":[{"#text":"example"}]}]},{"body":[{"script":[{"#cdata-section":"//<!--\nalert(\"\");\n//-->"}]},{"#comment":"\ncomment\n"}]}],"@xmlns":"http://www.w3.org/1999/xhtml","@lang":"ja"}],"@match":"/"}],"@xmlns:xsl":"http://www.w3.org/1999/XSL/Transform","@version":"1.0","@xmlns:xsl":"http://www.w3.org/1999/XSL/Transform","@xmlns":"http://www.w3.org/1999/xhtml"}]`

  // XML

  `<!DOCTYPE xsl:stylesheet><?xml-stylesheet href="#" type="text/xsl" ?><!-- comment --><xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0"><xsl:output method="xml"/><xsl:template match="/"><html xmlns="http://www.w3.org/1999/xhtml" lang="ja"><head><title>example</title></head><body><script><![CDATA[//<!--
alert("");
//-->]]></script><!--
comment
--></body></html></xsl:template></xsl:stylesheet>`
