Datamanager2 Schemas were introduced with [Datamanager 2](midcom.helper.datamanager2 "wikilink") during the MidCOM 2.5 series. They primarily serve as an configuration layer for the Datamanager-based handling of [MidCOM DBA](MidCOM_DBA "wikilink") objects. In spite of the similar-sounding name, they are not related to the [MgdSchema](MgdSchema "wikilink") XML files, which are used to describe the database table layout.

Most [MidCOM Components](MidCOM_Components "wikilink") are based on Schemas, and there data structure as well as validation and other rules can be altered by user-defined Schemas. The default schema is usually located in `config/schemadb_default.inc`.

Aside from specifying the data type, field name and storage location, Schemas are the place where widgets are assigned to content, and input validation can be triggered.

Creating custom Schemas
-----------------------

Schemas are regular PHP arrays and can be defined [Sitegroup](Sitegroups "wikilink") wide in the [Snippetdir](Snippetdirs "wikilink") [sitegroup-config](sitegroup-config "wikilink"):

1.  Create a [Snippetdir](Snippetdirs "wikilink") named like the Component in question (e.g. [net.nehmer.blog](net.nehmer.blog "wikilink"))
2.  Create a [Snippet](Snippets "wikilink") named `config` with at least the following lines:

``` php
 "schemadb"       => "/sitegroup-config/componentname/schema",
 "schemadbs"      => Array (
  "/sitegroup-config/componentname/schema" => "Our schemadb",
 ),
 "default_schema" => "default",
```

1.  The actual Schemas are then defined in the [Snippet](Snippets "wikilink") `schema`

For a specific [Topic](Topics "wikilink"), Schemas can be defined as well. This is usually set in a [MidCOM Toolbar](MidCOM_Toolbars "wikilink")

Schema fields have the following main properties:

### Storage

This was called "Location" in Datamanager1 and is used to tell the system where to store the contents of the field. These can be the fields the object has in the [Midgard MySQL Database](Midgard_MySQL_Database "wikilink"). In addition to regular Midgard fields, two other possibilities exist:


parameter - store the content to a [Parameter](Parameters "wikilink") of the object

attachment - store the content to a file [Attachment](Attachmens "wikilink") of the object

Furthermore, it is possible to specify null as the storage location, which means that no automatic storage will happen or tmp, which will save contents in a tempoaray object.

Weblinks
--------


<http://www.midgard-project.org/documentation/midcom-helper-datamanager2_schema_definition/>

[Category:MidCOM](Category:MidCOM "wikilink") [Category:New in MidCOM 2.5](Category:New_in_MidCOM_2.5 "wikilink") [Category:MidCOM Datamanager](Category:MidCOM_Datamanager "wikilink")
