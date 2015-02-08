This [MidCOM Purecode Component](MidCOM_Purecode_Components "wikilink") holds the second generation of the [MidCOM Datamanager](MidCOM_Datamanager "wikilink") available since [MidCOM](MidCOM "wikilink") 2.5.

New features include [AJAX](AJAX "wikilink") support, which lead to features like [On-Site Editing](AJAX_On-Site_Editing "wikilink") and the AJAX powered widgets detailed below. Datamanager 2 also supports forms with multiple pages and introduces the new [Datamanager2 Schemas](Datamanager2_Schemas "wikilink") (which are incompatible with the ones from DM1).

### Widgets

Widgets can be used in any forms or views by specifying the widget for one field in the DM2 Schema definition. Most of widgets only work with a few or just one data type. A widget is defined as a class in the package [midcom.helper.datamanager2](midcom.helper.datamanager2 "wikilink"):

#### Standard HTML Widgets

- [checkbox](midcom_helper_datamanager2_widget_checkbox "wikilink") - creates HTML input type="checkbox"
- [hidden](midcom_helper_datamanager2_widget_hidden "wikilink") - creates HTML input type="hidden"
- [password](midcom_helper_datamanager2_widget_password "wikilink") - creates HTML input type="password"
- [radiocheckselect](midcom_helper_datamanager2_widget_radiocheckselect "wikilink") - creates HTML input type="radio" or type="checkboxs"
- [select](midcom_helper_datamanager2_widget_select "wikilink") - creates HTML select
- [text](midcom_helper_datamanager2_widget_text "wikilink") - creates HTML input type="text"
- [textarea](midcom_helper_datamanager2_widget_textearea "wikilink") - creates HTML textarea

#### Specialized Widgets

- [captcha](midcom_helper_datamanager2_widget_captcha "wikilink")
- [downloads](midcom_helper_datamanager2_widget_downloads "wikilink") - Widget for one or more files
- [image](midcom_helper_datamanager2_widget_image "wikilink")
- [images](midcom_helper_datamanager2_widget_images "wikilink")
- [photo](midcom_helper_datamanager2_widget_photo "wikilink") - Specialized image widget with support for EXIF operations
- [simpledate](midcom_helper_datamanager2_widget_simpledate "wikilink") - date widget consisting of three dropdowns
- [simpleposition](midcom_helper_datamanager2_widget_simpleposition "wikilink") - Simple [Geopositioning](Geopositioning "wikilink") widget
- [table](midcom_helper_datamanager2_widget_table "wikilink") - disabled
- [video](midcom_helper_datamanager2_widget_video "wikilink") - Video/screenshot widget

#### Javascript Widgets

- [fckeditor](midcom_helper_datamanager2_widget_cfckeditor "wikilink") - [FCKeditor](FCKeditor "wikilink") WYSIWYG HTML widget
- [privilegecheckbox](midcom_helper_datamanager2_widget_privilegecheckbox "wikilink") - manages [MidCOM ACL](MidCOM_ACL "wikilink") [Privileges](Privileges "wikilink") with checkboxes
- [universalchooser](midcom_helper_datamanager2_widget_universalchooser "wikilink") - search-based selector

#### AJAX widgets

- [composite](midcom_helper_datamanager2_widget_composite "wikilink") - for creating multiple entries
- [privilegeselection](midcom_helper_datamanager2_widget_privilegeselection "wikilink") - for managing [MidCOM ACL](MidCOM_ACL "wikilink") privileges
- [sortable](midcom_helper_datamanager2_widget_sortable "wikilink") - provides a sortable multiselect widget

### Types

Datamanager2 supports a number of types (those were called datatypes in DM1), each of which is defined is a class in the package [midcom.helper.datamanager2](midcom.helper.datamanager2 "wikilink").


- [blobs](midcom_helper_datamanager2_type_blobs "wikilink") - files
- [boolean](midcom_helper_datamanager2_type_boolean "wikilink")
- [captcha](midcom_helper_datamanager2_type_captcha "wikilink")
- [composite](midcom_helper_datamanager2_type_composite "wikilink") - tabular data
- [date](midcom_helper_datamanager2_type_date "wikilink")
- [image](midcom_helper_datamanager2_type_image "wikilink")
- [images](midcom_helper_datamanager2_type_images "wikilink")
- [mnrelation](midcom_helper_datamanager2_type_mnrelation "wikilink") - M:N relations
- [number](midcom_helper_datamanager2_type_number "wikilink")
- [parameters](midcom_helper_datamanager2_type_parameters "wikilink")
- [password](midcom_helper_datamanager2_type_password "wikilink")
- [photo](midcom_helper_datamanager2_type_photo "wikilink")
- [privilege](midcom_helper_datamanager2_type_privilege "wikilink") - [MidCOM ACL](MidCOM_ACL "wikilink") management
- [privilegeset](midcom_helper_datamanager2_type_privilegeset "wikilink")
- [select](midcom_helper_datamanager2_type_select "wikilink")
- [table](midcom_helper_datamanager2_type_table "wikilink") - disabled
- [tags](midcom_helper_datamanager2_type_tags "wikilink") - [net.nemein.tag](net.nemein.tag "wikilink") objects
- [text](midcom_helper_datamanager2_type_text "wikilink") - text based inputs. Uses [HTMLPurifier](HTMLPurifier "wikilink") for input validation
- [unixdate](midcom_helper_datamanager2_type_unixdate "wikilink")

Weblinks
--------


<http://www.midgard-project.org/documentation/midcom-helper-datamanager2/>

[Category:MidCOM](Category:MidCOM "wikilink") [Category:New in MidCOM 2.5](Category:New_in_MidCOM_2.5 "wikilink") [Category:MidCOM Purecode Components](Category:MidCOM_Purecode_Components "wikilink") [Category:MidCOM Datamanager](Category:MidCOM_Datamanager "wikilink")
