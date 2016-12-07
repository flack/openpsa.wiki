[[Midgard]] Objects are generally organized in trees, that means that objects can contain other objects. With this, templates can be created, which hold the most generic code at the top level and more special functions in the areas they are needed.

The different trees behave a bit differently: In [[Pages]] and [[Styles]] trees, [[Subpages]] and [[Substyles]] inherit their parent's Elements (for Page Elements, the type has to be set to `inheritable` for this to work). [[Page Elements]] and [[Style Elements]] can be included with the [language construct](Midgard-specific_syntax) `<(elementname)>`. If a Page Element and a Style Element with the same name exist, the Page Element takes precedence.

The [[Snippetdirs]] and [[Topics]] trees can contain [[Subsnippetdirs]] and [[Subtopics]], but they don't feature inheritance.

Example
-------

A [Style](Styles) may, for example contain [Substyles](Substyles) and they in turn Substyles. Each child object inherits all information from it's parent. If, for example, a Style A contains a [Style Element](Style_Elements) B and a Substyle C, then the element B is accessible from the Substyle as well, but can be overwritten.

One Style or Substyle may be associated with any given [Page](Pages), which means if you have a Page D associated with Style A and a Page E associated with Substyle C, both will be able to include the Style Element B. Because B can be overwritten in the Substyle, the actual functionality may differ between the Pages, while the rest of the Style is unchanged.

If Page E is a [Subpage](Subpages) of Page D, it can also inherit it's Style if it isn't associated with one. It does of course also inherit it's parent's [Page Elements](Page_Elements) but can overwrite them.

In addition to that, [[MidCOM]] offers expanded Templating mechanisms which are described in [Templating in MidCOM](Templating_in_MidCOM)

Links
--------

<http://www.midgard-project.org/documentation/concepts-page_and_style/> Official documentation

[Category:Midgard](/Category:Midgard)