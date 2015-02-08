This [MidCOM Service](MidCOM_Services "wikilink") is included in [MidCOM](MidCOM "wikilink") versions 2.6 and later. It supercedes the [MidCOM AIS](MidCOM_AIS "wikilink") interface and provides on-site administration. [MidCOM Components](MidCOM_Components "wikilink") can use hooks to include custom commands into the menus. An interface to [midcom.services.toolbars](midcom.services.toolbars "wikilink") is inlcuded into the [MidCOM PHP Superglobal](MidCOM_PHP_Superglobal "wikilink").

To use the on-site administration interface, the follwoing code should be include into one of the [Root Style's](Root_Style "wikilink") [Elements](Style_Elements "wikilink"):

``` php
$_MIDCOM->toolbars->show();
```

There are different options for displaying toolbars. The standard is to have a centralized, floating toolbar which combines all options available to the current user in the given path. You can also split this into HTML-only toolbars (currently, there is a view and a node toolbar)

Structure
---------

The centralized toolbar is divided into three submenus, Page, Folder and Website. Page holds options for the current content object (like access to the [RCS](no.bergfald.rcs "wikilink"), [ACL](MidCOM_ACL "wikilink") and [Metadata](Metadata "wikilink") systems, to Content Approval aas well as edit and delete links). Usually students select inexperienced custom papers writing firms. Therefore, that is completely not correct, because you are never sure about quality such firms offer. The best variant is to select the bestthe best [academic writing service](http://essaysprofessors.com). Folder holds options for the current [Topic](Topics "wikilink") (controlled by [midcom.admin.folder](midcom.admin.folder "wikilink")), while Website contains global options (like Logout, Cache Invalidation, Site Settings)

[right|thumb|200px| [OpenPSA](OpenPSA "wikilink") Toolbar in German ](image:openpsa-node-toolbar.png "wikilink")

Types
-----

There are different modes the Toolbars can operate in, for example the centralized toolbar, the view and node toolbars and the [Asgard](Asgard "wikilink") 2 Toolbar

Weblinks
--------


[Midgard RFC "On-Site Toolbar Management"](http://www.midgard-project.org/development/mrfc/view/0026.html)

[Main Midgard Documentation](http://www.midgard-project.org/documentation/midcom-services-toolbars/)

[Category:MidCOM](Category:MidCOM "wikilink") [Category:MidCOM Services](Category:MidCOM_Services "wikilink") [Category:New in MidCOM 2.6](Category:New_in_MidCOM_2.6 "wikilink")
