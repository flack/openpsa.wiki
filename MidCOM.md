[[MidCOM]] (short for "[[Midgard]] Component Framework") is a framework
for developing web applications and content management systems. It
provides a number of [services](MidCOM_Services), a [database
abstraction layer](MidCOM_Database_Abstraction_Layer) (DBA for short)
around Midgard objects and an interface for writing modules in the form
of [MidCOM Components](MidCOM Components).

MidCOM offers a [Style Engine](MidCOM_Style_Engine) for rendering
[templates](Templating_in_MidCOM). Routing is component and
[topic](Topics)-based and can be extended with [MidCOM URL
Methods](MidCOM_URL_Methods) to embed commands into request URLs. Many
more [MidCOM Features](MidCOM_Features) are described in a separate article.

See also:

[MidCOM Constants](MidCOM_Constants)

[MidCOM PHP Superglobal](MidCOM_PHP_Superglobal)

[MidCOM API](MidCOM_API)

Configuration
-------------

MidCOM site configuration is saved in the [Page Element](Page_Elements)
[code-init](code-init). Many of the config options are also accessible
via the Toolbar. See [MidCOM Configuration](MidCOM_Configuration) for an
overview of config options.

The components can be configured in a special [Snippetdir](Snippetdirs)
called [sitegroup-config](sitegroup-config). To configure a Component, a
[Subsnippetdir](Subsnippetdirs) with the name of the component has to be
created. Alternatively, global component configuration can be done in
[Asgard](Asgard). Configuration on a per-[Topic](Topics)-level can be
done in a [MidCOM Toolbar](MidCOM_Toolbars). See [MidCOM Component
Configuration](MidCOM_Component_Configuration) for details.

### Administration

Most administration tasks are handled from the [MidCOM
Toolbars](MidCOM_Toolbars), which dynamically load a number of plugins
to control different aspects of the MidCOM system, for example:

[midcom.admin.folder](midcom.admin.folder) - [Topic](Topics) management

[midcom.admin.rcs](midcom.admin.rcs) - RCS system

For MidCOM versions starting at 2.8., [Asgard](Asgard), unifies many of
these admin features and provides a generic MidCOM object editor.

History
-------

MidCOM was originally developed separate from the [Midgard](Midgard)
core, but was later included in the standard distribution. Before
[MidCOM 2.0](MidCOM_2.0), MidCOM's functionality was stored in a MySQL
database, starting from version 2.0, it is stored in the file system.
`midcom-fs` is the designation for current versions, as opposed to
`midcom-db`, which refers to 1.x versions.

The most recent release by the Midgard Project is the 8.09 LTS series,
which was supported until 2013. OpenPSA was forked from MidCOM in
November 2010 at the Midgard developer meeting and is developed
independently since then.

The new OpenPSA application and the underlying framework start with
version number 9.

Links
--------

<https://github.com/flack/openpsa> - github repository (9.0 series)

<http://api.openpsa2.org/> - API documentation

[Content production with
MidCOM](http://www.midgard-project.org/midcom-permalink-ded2437586408cd03cd4582ba45b91f2)

<http://www.midgard-project.org/documentation/midcom/> - The 8.09 series
MidCOM documentation page

<http://trac.midgard-project.org> - developer services (8.09 series)