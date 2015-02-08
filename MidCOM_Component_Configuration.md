[MidCOM Components](MidCOM_Components "wikilink") can be configured per [Sitegroup](Sitegroups "wikilink") in a special [Snippetdir](Snippetdirs "wikilink") called [sitegroup-config](sitegroup-config "wikilink"). To configure a Component, a [Subsnippetdir](Subsnippetdirs "wikilink") with the name of the component has to be created. Alternatively, sitegroup-wide component configuration can be done in [Asgard](Asgard "wikilink"). Configuration on a per-[Topic](Topics "wikilink")-level can be done in a [MidCOM Toolbar](MidCOM_Toolbars "wikilink") (in versions before 2.5, this was handled by [MidCOM AIS](MidCOM_AIS "wikilink")).

In classes derived from the [MidCOM Component Base Classes](MidCOM_Component_Base_Classes "wikilink"), the current configuration is available in the attribute `_config`:

``` php
$show_archive = $this->_config->get('show_archive');
```

The same information is available in the Component's [Style Elements](Style_Elements "wikilink"):

``` php
$show_archive = $data['config']->get('show_archive');
```

To access config information from outside the component source or from DBA classes, it is available in the GLOBALS PHP Superglobal:

``` php
$component_data = $GLOBALS['midcom_component_data']['net.nehmer.blog'];
$show_archive = $component_data['config']->get('show_archive');
```

[Category:MidCOM](Category:MidCOM "wikilink")