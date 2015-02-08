The [MidCOM](MidCOM "wikilink") Navigation Access Point System ([MidCOM NAP](MidCOM_NAP "wikilink")) is used to build the navigational tree for a web site. It can retrieve individual [Nodes](Nodes "wikilink") and [Leaves](Leaves "wikilink") (or the current one) and generate the breadcrumb line for the current position, among other things.

In the NAP tree, information about a [MidCOM Component](MidCOM_Components "wikilink")'s available request URLs is present, which means that navigational trees for menus can be generated dynamically. See [MidCOM NAP Constants](MidCOM_NAP_Constants "wikilink") for a list of available information. The breadcrumb line is usually created with info retrieved from midcom_helper_nav methods as well:

``` php
$nap = new midcom_helper_nav();

//This outputs a breadcrumb line
$breadcrumb = $nap->get_breadcrumb_line();
echo $breadcrumb;
```

To create NAP [Leaves](Leaves "wikilink") for Components, on has to overwrite the `get_leaves` method in the Component's `navigation.php` file.

Caveats
-------

In [Topics](Topics "wikilink") with many [Articles](Articles "wikilink"), like a [de.linkm.newsticker](de.linkm.newsticker "wikilink") with hundreds of entries can make the NAP tree very large and thus causes long loading times. To alleviate this, for the moment NAP is disabled for the de.linkm.newsticker Component.

Weblinks
--------


<http://bergie.iki.fi/blog/creating_custom_navigation_with_midcom.html>

[API Documnetation for midcom_helper_nav](http://midcomapi.contentcontrol-berlin.de/midcom/midcom_helper_nav.html)

[Category:MidCOM](Category:MidCOM "wikilink") [Category:MidCOM NAP](Category:MidCOM_NAP "wikilink")