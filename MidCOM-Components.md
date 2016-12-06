[MidCOM](MidCOM) Components are reusable modules which provide a set of defined functionalities. There are components for many common web tasks, like [blogs](net.nehmer.blog), [forums](net.nemein.discussion), [photo galleries](org.routamc.gallery) and also complex applications like [OpenPSA](OpenPSA). See a [List of MidCOM Components](List_of_MidCOM_Components) for details.

Besides the regular Components, which are bound to a [Topic](Topics), there is also a number of so-called [Purecode Components](MidCOM_Purecode_Components), which provide functionality that can be included in other Components and Elements.

Component Installation
----------------------

Starting with OpenPSA 9.0, components can be installed via Composer. A number of Components is bundled in the main repository. They provide basic features like the adminstration interface ([Asgard 2](Asgard_2)) and tools for site management.

Customizing
-----------

With [MidCOM Datamanager](MidCOM_Datamanager) and [Datamanager Schemas](Datamanager_Schemas), content structure and output can be customized. Furthermore, you can modify the default Style Elements and use [MidCOM Component Configuration](MidCOM_Component_Configuration) settings to influence the Component's behaviour.

### Getting hold of a Component's data

MidCOM Components store data relevant to the current request in a global array which is automatically available within the component context in the variable $data. Before MidCOM 2.8, the compoent's data could be accessd with the method [get_custom_context_data](get_custom_context_data)

### Working with Style Elements

The above data is also available to [Style Elements](Style_Elements), if the system is in the Content Output Phase (see also: [Midgard Execution Phases](Midgard_Execution_Phases)) and can thus be used to produce or modify the Component Output. Style Elements can be called during the Content Output Phase from the Style elements `[[/style-init|style-init]]` and `[[/style-finish|style-finish]]`. Each non-Purecode Component comes with a number of default Style Elements that can be overwritten. See [Templating in MidCOM](Templating_in_MidCOM) for details.

MidCOM can also load [Style Elements](Style_Elements) with the function [midcom_show_style](midcom_show_style) from the Style or [Substyle](Substyles) associated with the Topic (see also: [Midgard Execution Phases](Midgard_Execution_Phases)).

Configuration
-------------

Components come with a default configuration, which can be overwritten for the entire [Sitegroup](Sitegroups) in the [Snippetdir](Snippetdirs) [sitegroup-config](sitegroup-config) where the contents of the Component's `config` directory can be overwritten by creating a new [Snippet](Snippets) named like the Component's config file and editing it.

Configuration options can also be altered for individual Topics by creating [Parameters](Parameters) where domain holds the name of the MidCOM Component, name the name of the config option and value the new value. Usually, the Parameter creation happens automatically when using the configuration handlers provided in the [MidCOM Toolbars](MidCOM_Toolbars), so site admins don't have to worry about the specific database operations.

The data structures of most Components can be altered with [Datamanager Schemas](Datamanager_Schemas). A custom Schema can be defined for the entire [Sitegroup](Sitegroups) or for one [Topic](Topics)

Development
-----------

Components are able to access the functionality of the [Midgard](Midgard) and [MidCOM](MidCOM) Frameworks through inheritance of the [MidCOM Component Base Classes](MidCOM_Component_Base_Classes). Usually, they are linked to [Topics](Topics) and make their functionality (class methods and data output) available to all objects called during the Content Output Phase (see also [MidCOM Execution Phases](MidCOM_Execution_Phases)) which consist mostly of [Style Elements](Style_Elements), included [Snippets](Snippets) and PHP-enabled [Articles](Articles)).

You can also load both Purecode and regular Components from within other Components with [midcom_helper_componentloader](midcom_helper_componentloader), available in the [MidCOM PHP Superglobal](MidCOM_PHP_Superglobal):

```php
//regular components:
midcom::get()->componentloader->load('net.nehmer.static');
//purecode components:
midcom::get()->load_library('midcom.admin.folder');
```

### Structure of a MidCOM Component

Each Component contains the following directories:

-   **config** contains the default [Datamanager Schemas](Datamanager_Schemas) and the [MidCOM Component Manifest](MidCOM_Component_Manifest) and a config file
-   **documentation**
-   **handler** contains the handler classes
-   **locale** contains files with the defined localization strings
-   **midcom** contains the interface definition
-   **style** contains the Component's default [Style Elements](Style_Elements)

optional directories:

-   **callbacks** for callback functions (e.g. form validation callbacks)
-   **cron**' for scripts called from cron
-   **exec** for scripts called with the [MidCOM URL Method](MidCOM_URL_Methods) `midcom-exec-`
-   **static** contains static files which are copied to `midcom-static` during installation

### Namespacing

Each Component has a unique name, which is constructed similar to names a Java packages and consists of the web address of the organization or person who wrote the Component and an identifer. For example: [de.linkm.newsticker](de.linkm.newsticker) is the newsticker Component written by an organization with the web address linkm.de.

The Component's name also serves as a prefix to the Component's classes, for example [net.nehmer.branchenbuch](net.nehmer.branchenbuch) classes are called net_nehmer_branchenbuch_entry, net_nehmer_branchenbuch_admin and so on.