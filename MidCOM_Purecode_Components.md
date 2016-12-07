Besides external libraries used by several [[MidCOM Components]], [[MidCOM]] also provides a system for creating pure code components to provide libraries and widgets. See a [List of MidCOM Purecode Components](List_of_MidCOM_Purecode_Components) for what is available at the moment.

Purecode components can be loaded with:

```php
//regular or purecode components:
midcom::get()->componentloader->load('net.nehmer.static');
//purecode components:
midcom::get()->componentloader->load_library('midcom.admin.folder');
```

[[MidCOM Services]] and the [MidCOM Helper Classes](MidCOM_Helper_Classes) provide similar functionality as part of the MidCOM core.

Links
--------

[Official documentation](http://www.midgard-project.org/documentation/midcom-purecode-components/)
