Datamanager2 Schemas were introduced with [Datamanager 2](midcom.helper.datamanager2) during the MidCOM 2.5 series. They primarily serve as an configuration layer for the Datamanager-based handling of [MidCOM DBA](MidCOM_DBA) objects. In spite of the similar-sounding name, they are not related to the [MgdSchema](MgdSchema) XML files, which are used to describe the database table layout.

Most [MidCOM Components](MidCOM_Components) are based on Schemas, and there data structure as well as validation and other rules can be altered by user-defined Schemas. The default schema is usually located in `config/schemadb_default.inc`.

Aside from specifying the data type, field name and storage location, Schemas are the place where widgets are assigned to content, and input validation can be triggered.

Creating custom Schemas
-----------------------

Schemas are regular PHP arrays and can be defined in the [Snippetdir](Snippetdirs) [sitegroup-config](sitegroup-config):

1.  Create a [Snippetdir](Snippetdirs) named like the Component in question (e.g. [net.nehmer.blog](net.nehmer.blog))
2.  Create a [Snippet](Snippets) named `config` with at least the following lines:

```php
 "schemadb"       => "/sitegroup-config/componentname/schema",
 "schemadbs"      => Array (
  "/sitegroup-config/componentname/schema" => "Our schemadb",
 ),
 "default_schema" => "default",
```

1.  The actual Schemas are then defined in the [Snippet](Snippets) `schema`

For a specific [Topic](Topics), Schemas can be defined as well. This is usually set in a [MidCOM Toolbar](MidCOM_Toolbars)

Schema fields have the following main properties:

### Storage

This is used to tell the system where to store the contents of the field. These can be the fields the object has in the database. In addition to regular Midgard fields, two other possibilities exist:

- parameter - store the content to a [Parameter](Parameters) of the object

- attachment - store the content to a file [Attachment](Attachments) of the object

Furthermore, it is possible to specify `null` as the storage location, which means that no automatic storage will happen or `tmp`, which will save contents in a temporary object.

Links
--------

<http://www.midgard-project.org/documentation/midcom-helper-datamanager2_schema_definition/>
