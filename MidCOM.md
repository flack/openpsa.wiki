[MidCOM](MidCOM "wikilink") (short for "[Midgard](Midgard "wikilink") Component Framework") is an Open Source Content Management Framework written in PHP. It provides a number of [services](MidCOM_Services "wikilink") covering areas like [authentication](midcom.services.auth "wikilink"), [user notification](midcom.services.uimessages "wikilink") and [revision control](midcom.services.rcs "wikilink") for developers to use in their applications which can be written as [MidCOM Components](MidCOM_Components "wikilink").

For content editors, WYSIWYG editors like [TinyMCE](TinyMCE "wikilink") and [jQuery](jQuery "wikilink")-based [Datamanager2](MidCOM_Datamanager "wikilink") widgets facilitate content editing on the actual website. Many more [MidCOM Features](MidCOM_Features "wikilink") are described in a separate article.

Development
-----------

MidCOM contains a number of additions to the standard [Midgard](Midgard "wikilink") functionality. For example, the [Style Engine](MidCOM_Style_Engine "wikilink") expands the functionality offered by Midgard quite a bit ([Templating in MidCOM](Templating_in_MidCOM "wikilink") offers an overview of the possibilities). [MidCOM URL Methods](MidCOM_URL_Methods "wikilink") allow you to embed commands into request URLs. MidCOM provides a [Database Abstraction Layer](MidCOM_Database_Abstraction_Layer "wikilink") that wraps [MgdSchema](MgdSchema "wikilink") and makes it available to Component developers.

See also:


[MidCOM Constants](MidCOM_Constants "wikilink")

[MidCOM PHP Superglobal](MidCOM_PHP_Superglobal "wikilink")

[MidCOM API](MidCOM_API "wikilink")

History
-------

MidCOM was originally developed separate from the [Midgard](Midgard "wikilink") core, but was later included in the standard distribution. Before [MidCOM 2.0](MidCOM_2.0 "wikilink"), MidCOM's functionality was stored in a MySQL database, starting from version 2.0, it is stored in the file system. [midcom-fs](midcom-fs "wikilink") is the designation for current versions, as opposed to [midcom-db](midcom-db "wikilink"), which refers to 1.x versions.

The most recent MidCOM release is the 8.09 LTS series, which will be supported until 2013. The [OpenPSA framework](OpenPSA_framework "wikilink") was forked from MidCOM in November 2010 at the Midgard developer meeting and is developed independently since then.

The new OpenPSA application and the underlying framework start with version number 9.0.

Installation
------------

OpenPSA 9.0 libraries and applications are installable via [Composer](https://getcomposer.org) and available on [Packagist](https://packagist.org/providers/openpsa/openpsa).

MidCOM versions between 2.6.0 and 8.09 are available as [PEAR](PEAR "wikilink") packages to ease installation and tracking dependencies. The installation can be triggered from [Datagard](Datagard "wikilink"), additional packages can be installed from the command line. To enable MidCOM for a specific website, one can create a new [Host](Hosts "wikilink") with [Midgard Sitewizard](Midgard_Sitewizard "wikilink") or modify the respective [Page Elements](Page_Elements "wikilink") for an existing Host. If you choose the manual installation, the MidCOM root [Topic](Topics "wikilink") must be enabled in a [Host](Hosts "wikilink")'s [Root Page](Root_Page "wikilink"), usually in [code-global](code-global "wikilink") or [code-init](code-init "wikilink"). Furthermore, a link to the `static` directory, which is usually called [midcom-static](midcom-static "wikilink"), must be acessible to Apache from the Virtual Host's DocumentRoot.

See also [Troubleshooting](Troubleshooting "wikilink") for typical installation problems

Configuration
-------------

MidCOM site configuration is saved in the [Page Element](Page_Elements "wikilink") [code-init](code-init "wikilink"). Many of the config options are also accessible via the Toolbar. See [MidCOM Configuration](MidCOM_Configuration "wikilink") for an overview of config options.

The components can be configured per [Sitegroup](Sitegroups "wikilink") in a special [Snippetdir](Snippetdirs "wikilink") called [sitegroup-config](sitegroup-config "wikilink"). To configure a Component, a [Subsnippetdir](Subsnippetdirs "wikilink") with the name of the component has to be created. Alternatively, global component configuration can be done in [Asgard](Asgard "wikilink"). Configuration on a per-[Topic](Topics "wikilink")-level can be done in a [MidCOM Toolbar](MidCOM_Toolbars "wikilink"). See [MidCOM Component Configuration](MidCOM_Component_Configuration "wikilink") for details.

### Administration

Most administration tasks are handled from the [MidCOM Toolbars](MidCOM_Toolbars "wikilink"), which dynamically load a number of plugins to control different aspects of the MidCOM system, for example:


[midcom.admin.babel](midcom.admin.babel "wikilink") - Localization of system messages

[midcom.admin.folder](midcom.admin.folder "wikilink") - [Topic](Topics "wikilink") management

[midcom.admin.settings](midcom.admin.settings "wikilink") - Site-wide settings

[no.bergfald.rcs](no.bergfald.rcs "wikilink") - RCS system

For MidCOM versions starting at 2.8., [Asgard](Asgard_2 "wikilink"), provided by [midgard.admin.asgard](midgard.admin.asgard "wikilink") unifies many of these admin features and provides a generic MidCOM object editor.

Weblinks
--------


<http://trac.openpsa2.org> - developer services (9.0 series)

<https://github.com/flack/openpsa> - github repository (9.0 series)

<!-- -->


[|Content production with MidCOM](http://www.midgard-project.org/midcom-permalink-ded2437586408cd03cd4582ba45b91f2)

<http://www.midgard-project.org/documentation/midcom/> - The main MidCOM documentation page

<http://www.midgard-project.org/api-docs/midcom/8.09/> - MidCOM API documentation

<http://ragnaroek.pear.midgard-project.org/> - MidCOM PEAR channel

<http://trac.midgard-project.org> - developer services (8.09 series)

<http://gforge.nehmer.net/projects/midcom/> - developer services (2.6 era)

[Category:Midgard](Category:Midgard "wikilink")[Category:MidCOM](Category:MidCOM "wikilink")
