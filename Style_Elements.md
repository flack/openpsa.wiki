Style Elements hold the actual code of a [Style](Styles "wikilink"). In a [Midgard MySQL Database](Midgard_MySQL_Database "wikilink"), they are stored in the tables [element](element_(database_table) "wikilink") and [element_i](element_i_(database_table) "wikilink") and are based on the [MgdSchema](MgdSchema "wikilink") `midgard_element`.

Structure
---------

Style Elements are organized in [Styles](Styles "wikilink") which form a tree structure. [Substyles](Substyles "wikilink") inherit their parent Style's Elements but can overwrite them. There is a special [ROOT Style Element](ROOT_Style_Element "wikilink"), from which the elements are referenced.

One of each Style's Elements should include a reference to the actual content (usually in this form: `<(content)>`) to load it from [Topics](Topics "wikilink") and [Articles](Articles "wikilink").

In [MidCOM-based Hosts](MidCOM-based_Hosts "wikilink"), Styles can also be linked to [Topics](Topics "wikilink") and two special Style Elements exist which can be used to load Style Elements from any given Style or [Substyle](Substyles "wikilink"), they are called [style-init](style-init "wikilink") and [style-finish](style-finish "wikilink").

In regular Midgard, Style Elements can be included from other Elements with the [language construct](Midgard-specific_syntax "wikilink") `<(elementname)>`. If a [Page Element](Page_Elements "wikilink") with the same name exists, it takes precedence. For more information about inheritance, please refer to [Templating in Midgard](Templating_in_Midgard "wikilink").

Usage
-----

Typically, a web page produced by Midard consists of different blocks, for each of which a style Element exists where the layout can be changed. Style Elements often also contain PHP code for modifying the output based on the available variables. On [MidCOM-based Hosts](MidCOM-based_Hosts "wikilink"), Style Elements can be used to customize the Component's output. For information, please refer to [Templating in MidCOM](Templating_in_MidCOM "wikilink").

[Category:Midgard](Category:Midgard "wikilink")