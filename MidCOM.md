[[MidCOM]] (short for "[[Midgard]] Component Framework") is a framework
for developing web applications and content management systems. It includes implementations for many services a typical application needs, and an interface for extending it with custom [[Components]]. 

DB access happens a [database abstraction layer](MidCOM DBA) (DBA for short). [[Routing]] is component and
[topic](Topics)-based and can be extended with [[MidCOM URL Methods]] to embed commands into request URLs

## Services

The central entry point into the system is the `midcom_application` class, an instance of which is available via the static `midcom::get()` accessor:

```php
$app = midcom::get();
```

From this instance, most of the framework's services can be accessed:

```php
// Make sure we have a logged-in user and display a login form if not
$app->auth->require_valid_user();
// Fetch a translation for a string and output
echo $app->i18n->get_string('login');
```

These services are available currently:

- `midcom::get()->auth` - Access point to [[midcom.services.auth]]
- `midcom::get()->cache` - [[Caching]] service
- `midcom::get()->componentloader` - [[midcom_helper__componentloader]] object. Can be used to load [[Components]]
- `midcom::get()->dbclassloader` - Access point to [[midcom_services_dbclassloader]]
- `midcom::get()->dbfactory` - Access point to [[midcom_helper__dbfactory]]
- `midcom::get()->i18n` - [[midcom_services_i18n]] object
- `midcom::get()->indexer` - [[midcom_services_indexer]] object
- `midcom::get()->metadata` - [[midcom_services_metadata]] object
- `midcom::get()->permalinks` - [[midcom_services_permalinks]] interface
- `midcom::get()->metadata` - [[midcom_services_metadata]] object
- `midcom::get()->rcs` - [[midcom_services_rcs]] object
- `midcom::get()->serviceloader` - [[midcom_helper_serviceloader]] object
- `midcom::get()->session` - [[midcom_service__sessioning]] object
- `midcom::get()->style` - Access point to the [[Style Engine]]
- `midcom::get()->toolbars` - Access point to the [MidCOM Toolbars](MidCOM_Toolbars) service
- `midcom::get()->tmp` - [[midcom_services_tmp]] object
- `midcom::get()->uimessages` - [[midcom_services_uimessages]] object

See also:

[MidCOM Constants](MidCOM_Constants)

[MidCOM API](MidCOM_API)

Configuration
-------------
See [MidCOM Configuration](MidCOM_Configuration) for an
overview of config options.

Components can be configured in a special [Snippetdir](Snippetdirs)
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
version 2.0, MidCOM's functionality was stored in the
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