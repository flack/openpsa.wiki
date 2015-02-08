[MidCOMs](MidCOM "wikilink") Datamanager is a [library](MidCOM_Purecode_Components "wikilink") used for automatic form rendering and the display of the associated data. It handles the conversion to and from storage (usually [MidCOM DBA](MidCOM_DBA "wikilink") objects), allows for validation, locking and a number of other features, like the built-in RCS service.

The current version is [Datamanager 2](midcom.helper.datamanager2 "wikilink"), although the deprecated [Datamanager 1](midcom.helper.datamanager "wikilink") is still available for 2.8 as a separate [PEAR](PEAR "wikilink") package.

Usage
-----

The functionality Datamanager (usually abbreviated as DM) offers is controlled by Datamanager Schemas. In them, fields of [MgdSchema](MgdSchema "wikilink") based content objects can be associated with storage locations (i.e. where should the field's value be saved), data types (number, text, date etc.), widgets (checkbox, select, textarea and so on) to be used in form rendering and a number of other characteristics. The schema association of objects is tracked in [Parameters](Parameters "wikilink") of the relevant object.

The schema files are used to render forms, but also to create content objects for display. Using these datamanager objects save the component author some trouble as they for example automatically resolve mnrelation types and offer HTML strings ready for output. They also interact with the [MidCOM i18n](MidCOM_i18n "wikilink") framework, so that rendered are automatically localized (if the respective strings exist in the language database.)

Features include:

### [Datamanager 2](midcom.helper.datamanager2 "wikilink")


[Datamanager2 Schemas](Datamanager2_Schemas "wikilink") for the data structure defintion.

QuickForm methods can be used to customize the form rendering.

[AJAX On-Site Editing](AJAX_On-Site_Editing "wikilink")

Custom callbacks can be defined for filtering, executed by QuickForm

support for [MidCOM ACL](MidCOM_ACL "wikilink")

Datamanager2 is not schema compatible to its predecessor.

### [Datamanager 1](midcom.helper.datamanager "wikilink")


[Datamanager Schemas](Datamanager_Schemas "wikilink") for the data structure defintion.

Locking support to prevent simultaneous editing.

Form input validation with [HTML_Quickform](HTML_Quickform "wikilink")

[Category:MidCOM](Category:MidCOM "wikilink") [Category:MidCOM Datamanager](Category:MidCOM_Datamanager "wikilink")
