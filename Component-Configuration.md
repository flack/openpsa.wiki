Default configuration for [[Components]] is stored in the file `config.inc` in the component's `config` folder in the following format:

```
'show_archive' => false,
```

### Reading Config Values

In classes derived from the [[Component Baseclasses]], the current configuration is available in the attribute `_config`:

``` php
$show_archive = $this->_config->get('show_archive');
```

The same information is available in the component's [[Style Elements]] through `$data['config']`:

``` php
$show_archive = $data['config']->get('show_archive');
```

To access config information from outside the component source or from DBA classes, it is available via

```php
$config = midcom_baseclasses_components_configuration::get('net.nehmer.blog', 'config');
$show_archive = $config->get('show_archive');
```

### Local Configuration
[[Components]] can be configured in a special [Snippetdir](Snippetdirs) called [[sitegroup-config]]. To configure a component, a [Subsnippetdir](Subsnippetdirs) with the name of the component has to be created. Alternatively, component configuration can be done in [Asgard](Asgard). Configuration on a per-[Topic](Topics)-level can be done in a [MidCOM Toolbar](MidCOM_Toolbars).