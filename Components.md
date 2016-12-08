[[MidCOM]] Components are reusable modules which provide a set of
defined functionalities. There are components for many common web tasks,
like [blogs](net.nehmer.blog), [wikis](net.nemein.wiki),
[slideshows](org.openpsa.slideshow) and also complex applications like
OpenPSA, which combine multiple components.

Besides the regular components, which are bound to a [Topic](Topics),
there is also a number of so-called [[Purecode Components]], which provide functionality
that can be included in other code (like the [commenting system](net.nehmer.comments)), or that is accessible via the browser (like the on-site administration tools).

### Structure of a MidCOM Component

These are the folders/files you will typically encounter in components:

- `config/` contains the [Component
Manifest](Component Manifests), a [config file](Component Configuration), the [[Routing]] information, and optionally the default [[Datamanager Schemas]],
- `cron/` holds the component's cron jobs, if any
- `documentation/` contains the component's documentation
- `exec/` for scripts called with the [MidCOM URL Method](MidCOM URL Methods) `midcom-exec-`
- `handler/` contains the request handler classes
- `locale/` contains files with the defined localization strings
- `midcom/` contains the component interface class
- `static/` contains static files which are copied to `midcom-static`
during installation
- `style/` contains the Component's default [Style
Elements](Style_Elements)
- `navigation.php` - integration into [[MidCOM NAP]]
- `viewer.php` - baseclass for request handling

Apart from `config/` and `midcom/`, all entries are optional (depending on component type and required functionality)


Component Installation
----------------------

Starting with OpenPSA 9, components can be installed via Composer. A
number of Components is bundled in the main repository. They provide
basic features like the adminstration interface ([Asgard](Asgard)) and
tools for site management.

Customizing
-----------

With [[Datamanager]] and [[Datamanager Schemas]], content structure and output can be
customized. Furthermore, you can modify the default Style Elements and
use [[Component Configuration]]
settings to influence the Component's behaviour.


### Working with Style Elements

MidCOM Components store data relevant to the current request within the
component context in the variable `$data`, which is also available to
[[Style Elements]], and can thus be used to produce or
modify the Component Output. Style Elements can be called during the
Content Output Phase from the Style elements `[/style-init](style-init)`
and `[/style-finish](style-finish)`. Each non-Purecode Component comes
with a number of default Style Elements that can be overwritten. See
[[Style Engine]] for details.

MidCOM can also load [[Style Elements]] with the function
[midcom_show_style](midcom_show_style) from the Style or
[Substyle](Substyles) associated with the Topic.

Configuration
-------------

Components come with a default configuration, which can be overwritten
in the [Snippetdir](Snippetdirs) [[sitegroup-config]]
where the contents of the Component's `config` directory can be
overwritten by creating a new [Snippet](Snippets) named like the
Component's config file and editing it.

Configuration options can also be altered for individual Topics by
creating [[Parameters]] where `domain` holds the name of the MidCOM
Component, `name` the name of the config option and `value` the new
value. Usually, the Parameter creation happens automatically when using
the configuration handlers provided in the [MidCOM Toolbars](MidCOM_Toolbars), so site admins don't have to worry about the
specific database operations.

The data structures of most Components can be altered with [[Datamanager Schemas]]. A custom Schema can be defined for the entire site or for one [Topic](Topics)

Development
-----------

Components are able to access the functionality of the [[MidCOM]] framework through inheritance
of the [[Component Baseclasses]].
Usually, they are linked to [[Topics]] and make their
functionality (class methods and data output) available, which consist mostly of [[Style Elements]], included [[Snippets]] and content.

You can also load both Purecode and regular components from within other
components with [[midcom_helper_componentloader]], available in the [[midcom accessor]]:

```php
//regular components:
midcom::get()->componentloader->load('net.nehmer.static');
//purecode components:
midcom::get()->componentloader->load_library('midcom.admin.folder');
```

### Namespacing

Each Component has a unique name, which is constructed similar to names
a Java packages and consists of the web address of the organization or
person who wrote the Component and an identifier. For example:
[de.linkm.newsticker](de.linkm.newsticker) is the newsticker Component
written by an organization with the web address linkm.de.

The Component's name also serves as a prefix to the Component's classes,
for example [net.nehmer.branchenbuch](net.nehmer.branchenbuch) classes
are called `net_nehmer_branchenbuch_entry`, `net_nehmer_branchenbuch_navigation`
and so on.