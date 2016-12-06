This [MidCOM Purecode Component](MidCOM_Purecode_Components) holds the second generation of the [MidCOM Datamanager](MidCOM_Datamanager) available since [MidCOM](MidCOM) 2.5.

New features include AJAX support, which lead to features like [On-Site Editing](AJAX_On-Site_Editing) and the AJAX powered widgets detailed below. Datamanager 2 also supports forms with multiple pages and introduces the new [Datamanager2 Schemas](Datamanager2_Schemas) (which are incompatible with the ones from DM1).

### Widgets

Widgets can be used in any forms or views by specifying the widget for one field in the DM2 Schema definition. Most of widgets only work with a few or just one data type. A widget is defined as a class in the package [midcom.helper.datamanager2](midcom.helper.datamanager2):

#### Standard HTML Widgets

- [checkbox](midcom_helper_datamanager2_widget_checkbox) - creates HTML input type="checkbox"
- [hidden](midcom_helper_datamanager2_widget_hidden) - creates HTML input type="hidden"
- [password](midcom_helper_datamanager2_widget_password) - creates HTML input type="password"
- [radiocheckselect](midcom_helper_datamanager2_widget_radiocheckselect) - creates HTML input type="radio" or type="checkboxs"
- [select](midcom_helper_datamanager2_widget_select) - creates HTML select
- [text](midcom_helper_datamanager2_widget_text) - creates HTML input type="text"
- [textarea](midcom_helper_datamanager2_widget_textearea) - creates HTML textarea

#### Specialized Widgets

- [captcha](midcom_helper_datamanager2_widget_captcha)
- [downloads](midcom_helper_datamanager2_widget_downloads) - Widget for one or more files
- [image](midcom_helper_datamanager2_widget_image)
- [images](midcom_helper_datamanager2_widget_images)
- [photo](midcom_helper_datamanager2_widget_photo) - Specialized image widget with support for EXIF operations
- [simpledate](midcom_helper_datamanager2_widget_simpledate) - date widget consisting of three dropdowns
- [simpleposition](midcom_helper_datamanager2_widget_simpleposition) - Simple [Geopositioning](Geopositioning) widget
- [table](midcom_helper_datamanager2_widget_table) - disabled
- [video](midcom_helper_datamanager2_widget_video) - Video/screenshot widget

#### Javascript Widgets

- [fckeditor](midcom_helper_datamanager2_widget_cfckeditor) - [FCKeditor](FCKeditor) WYSIWYG HTML widget
- [privilegecheckbox](midcom_helper_datamanager2_widget_privilegecheckbox) - manages [MidCOM ACL](MidCOM_ACL) [Privileges](Privileges) with checkboxes
- [autocomplete](midcom_helper_datamanager2_widget_autocomplete) - search-based selector

#### AJAX widgets

- [composite](midcom_helper_datamanager2_widget_composite) - for creating multiple entries
- [privilegeselection](midcom_helper_datamanager2_widget_privilegeselection) - for managing [MidCOM ACL](MidCOM_ACL) privileges

### Types

Datamanager2 supports a number of types (those were called datatypes in DM1), each of which is defined is a class in the package [midcom.helper.datamanager2](midcom.helper.datamanager2).


- [blobs](midcom_helper_datamanager2_type_blobs) - files
- [boolean](midcom_helper_datamanager2_type_boolean)
- [captcha](midcom_helper_datamanager2_type_captcha)
- [composite](midcom_helper_datamanager2_type_composite) - tabular data
- [date](midcom_helper_datamanager2_type_date)
- [image](midcom_helper_datamanager2_type_image)
- [images](midcom_helper_datamanager2_type_images)
- [mnrelation](midcom_helper_datamanager2_type_mnrelation) - M:N relations
- [number](midcom_helper_datamanager2_type_number)
- [parameters](midcom_helper_datamanager2_type_parameters)
- [password](midcom_helper_datamanager2_type_password)
- [photo](midcom_helper_datamanager2_type_photo)
- [privilege](midcom_helper_datamanager2_type_privilege) - [MidCOM ACL](MidCOM_ACL) management
- [privilegeset](midcom_helper_datamanager2_type_privilegeset)
- [select](midcom_helper_datamanager2_type_select)
- [table](midcom_helper_datamanager2_type_table) - disabled
- [tags](midcom_helper_datamanager2_type_tags) - [net.nemein.tag](net.nemein.tag) objects
- [text](midcom_helper_datamanager2_type_text) - text based inputs. Uses [HTMLPurifier](HTMLPurifier) for input validation
- [unixdate](midcom_helper_datamanager2_type_unixdate)