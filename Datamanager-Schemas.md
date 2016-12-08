Datamanager Schemas are used to configure [[Datamanager]]-powered forms. In spite of the similar-sounding name, they are not related to the [[MgdSchema]] XML files, which are used to describe the database table layout.

Almost all forms in [[Components]] are based on Datamanager Schemas, and their data structure as well as validation and other rules can be altered by user-defined Schemas. The default schema is usually located in `config/schemadb_default.inc`.

Aside from specifying the data type, field name and storage location, Schemas are the place where widgets are assigned to content, and input validation can be triggered.

Schema fields have the following main properties:

### Storage

This is used to tell the system where to store the contents of the field. These can be the fields the object has in the database. In addition to regular Midgard fields, two other possibilities exist:

- parameter - store the content to a [Parameter](Parameters) of the object

- attachment - store the content to a file [Attachment](Attachments) of the object

Furthermore, it is possible to specify `null` as the storage location, which means that no automatic storage will happen or `tmp`, which will save contents in a temporary object.

Creating custom Schemas
-----------------------

To create your own Datamanager Schema, just override the include path in the [[Component configuration]]:

```
 "schemadb"       => "path-to-my-schema",
```

`path-to-my-schema` should then include the schmea you want to use

Links
--------

<http://www.midgard-project.org/documentation/midcom-helper-datamanager2_schema_definition/>
