Style Elements hold the actual code of a [Style](Styles). In a [Midgard MySQL Database](Midgard_MySQL_Database), they are stored in the table `element` and are based on the [[MgdSchema]] `midgard_element`.

Structure
---------

Style Elements are organized in [[Styles]] which form a tree structure. [[Substyles]] inherit their parent Style's Elements but can overwrite them. There is a special [ROOT Style Element](ROOT_Style_Element), from which the elements are referenced.

One of each Style's Elements should include a reference to the actual content (usually in this form: `<(content)>`) to load it from [[Topics]] and [[Articles]].

Styles can also be linked to [[Topics]] and two special Style Elements exist which can be used to load Style Elements from any given Style or [Substyle](Substyles), they are called [style-init](style-init) and [style-finish](style-finish).

In regular Midgard, Style Elements can be included from other Elements with the [language construct](Midgard-specific_syntax) `<(elementname)>`. If a [Page Element](Page_Elements) with the same name exists, it takes precedence. For more information about inheritance, please refer to [Templating in Midgard](Templating_in_Midgard).

Usage
-----

Typically, a web page produced by Midard consists of different blocks, for each of which a style Element exists where the layout can be changed. Style Elements often also contain PHP code for modifying the output based on the available variables. Style Elements can be used to customize the Component's output. For information, please refer to [Templating in MidCOM](Templating_in_MidCOM).