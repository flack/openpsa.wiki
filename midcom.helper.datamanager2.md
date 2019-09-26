This [Purecode Component](Purecode Components) holds the second generation of the [[Datamanager]]. It is configurable via [Datamanager Schemas](Datamanager Schemas).

### Widgets
The `widget` setting determines how the field will be rendered in the form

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

#### Javascript Widgets

- [tinymce](midcom_helper_datamanager2_widget_tinymce) - TinyMCE widget
- [codemirror](midcom_helper_datamanager2_widget_codemirror) - CodeMirror widget
- [privilegecheckbox](midcom_helper_datamanager2_widget_privilegecheckbox) - manages [[ACL]] [[Privileges]] with checkboxes
- [autocomplete](midcom_helper_datamanager2_widget_autocomplete) - search-based selector

#### AJAX widgets

- [composite](midcom_helper_datamanager2_widget_composite) - for creating multiple entries
- [privilegeselection](midcom_helper_datamanager2_widget_privilegeselection) - for managing [MidCOM ACL](MidCOM_ACL) privileges

### Types

The `type` setting determines how a field's data is treated in PHP

- [blobs](midcom_helper_datamanager2_type_blobs) - files
- [boolean](midcom_helper_datamanager2_type_boolean)
- [captcha](midcom_helper_datamanager2_type_captcha)
- [date](midcom_helper_datamanager2_type_date)
- [image](midcom_helper_datamanager2_type_image)
- [images](midcom_helper_datamanager2_type_images)
- [mnrelation](midcom_helper_datamanager2_type_mnrelation) - M:N relations
- [number](midcom_helper_datamanager2_type_number)
- [parameters](midcom_helper_datamanager2_type_parameters)
- [password](midcom_helper_datamanager2_type_password)
- [photo](midcom_helper_datamanager2_type_photo)
- [privilege](midcom_helper_datamanager2_type_privilege) - [[ACL]] management
- [privilegeset](midcom_helper_datamanager2_type_privilegeset)
- [select](midcom_helper_datamanager2_type_select)
- [tags](midcom_helper_datamanager2_type_tags) - [net.nemein.tag](net.nemein.tag) objects
- [text](midcom_helper_datamanager2_type_text) - text based inputs. Uses [[HTMLPurifier]] for input validation
- [unixdate](midcom_helper_datamanager2_type_unixdate)