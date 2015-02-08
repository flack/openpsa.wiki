
Besides external libraries used by several [MidCOM Components](MidCOM_Components "wikilink"), [MidCOM](MidCOM "wikilink") also provides a system for creating pure code components to provide libraries and widgets. See a [List of MidCOM Purecode Components](List_of_MidCOM_Purecode_Components "wikilink") for what is available at the moment.

Purecode components can be loaded with:

``` php
//regular or purecode components:
$_MIDCOM->componentloader->load('net.nehmer.static');
//purecode components:
$_MIDCOM->load_library('midcom.admin.folder');
```

[MidCOM Services](MidCOM_Services "wikilink") and the [MidCOM Helper Classes](MidCOM_Helper_Classes "wikilink") provide similar functionality as part of the MidCOM core.

Weblinks
--------


[Official documentation](http://www.midgard-project.org/documentation/midcom-purecode-components/)

[Category:MidCOM](Category:MidCOM "wikilink") [Category:MidCOM Components](Category:MidCOM_Components "wikilink")