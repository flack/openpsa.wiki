Midgard Schema is a data abstraction system which is used to define data structures in XML files. Each MgdSchema class corresponds to one table in the database (or two tables, in the case of [MultiLang](MultiLang "wikilink") content). The rows of the table can be accessed as GObjects on the C level and as native objects in PHP, Java and other languages with [Midgard Metadata](Midgard_Metadata "wikilink") attached.

MgdSchema XML structure
-----------------------

MgdSchema XML definitions include information about fieldnames (which are available as object attributes) and the corresponding data types. Aside from that, they can mark fields as links (allowing querying by linked constraints) and they can also include hierarchic information, i.e. tree structures. Since 8.09, MgdSchema fields can also include indexes and field descriptions.

On the [MidCOM](MidCOM "wikilink") Level, an additional Schema functionality is available via [MidCOM Datamanager](MidCOM_Datamanager "wikilink"). Although they are named quite similar, their actual function is quite different. MgdSchema are used to control the basic data structures, while DM2 schemas are more useful for site-specific modifications of standard functionality.

Usage
-----

[Midgard Query Builder](Midgard_Query_Builder "wikilink") or [Midgard Collector](Midgard_Collector "wikilink") are used to retrieve MgdSchema objects from the database. [Midgard Reflection](Midgard_Reflection "wikilink") is available for writing Schema agnostic applications like [Asgard 2](Asgard_2 "wikilink").

Custom Schemas are defined in XML files. Running either [Datagard](Datagard "wikilink") or [midgard-schema](midgard-schema "wikilink") will create the corresponding tables in the [Midgard MySQL Database](Midgard_MySQL_Database "wikilink"). The necessary base classes for MidCOM are automatically generated the next time Apache is launched. See [MidCOM Database Abstraction Layer](MidCOM_Database_Abstraction_Layer "wikilink") for a short howto about Schema creation.

Availability
------------

In standard [Midgard](Midgard "wikilink") installations, most data structures hve been converted to this new model, including:


[Articles](Articles "wikilink")

[Attachments](Attachments "wikilink")

[Groups](Groups "wikilink")

[Events](Events "wikilink")

[Hosts](Hosts "wikilink")

[Pages](Pages "wikilink")

[Page Elements](Page_Elements "wikilink")

[Pagelinks](Pagelinks "wikilink")

[Parameters](Parameters "wikilink")

[Persons](Persons "wikilink")

[Snippetdirs](Snippetdirs "wikilink")

[Snippets](Snippets "wikilink")

[Styles](Styles "wikilink")

[Style Elements](Style_Elements "wikilink")

[Topics](Topics "wikilink")

They are defined in the file `MgdObjects.xml`

Weblinks
--------


<http://www.midgard-project.org/documentation/mgdschema/>

<http://www.midgard-project.org/documentation/mgdschema-file-properties/>

<http://www.midgard-project.org/documentation/mgdschema-in-php/>

[Category:Midgard](Category:Midgard "wikilink") [Category:MgdSchema](Category:MgdSchema "wikilink")
