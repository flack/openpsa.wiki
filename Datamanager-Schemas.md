Datamanager Schemas are used to configure [[Datamanager]]-powered forms. In spite of the similar-sounding name, they are not related to the [[MgdSchema]] XML files, which are used to describe the database table layout.

Almost all forms in [[Components]] are based on Datamanager Schemas, and their data structure as well as validation and other rules can be altered by user-defined Schemas. The default schema is usually located in `config/schemadb_default.inc`.

## Structure

Here's an example of what a simple Datamanager Schema might look like:

```php
return [
    'default' => [
        'description' => 'article',
        'fields'      => [
            'name' => [
                'title'   => 'url name',
                'storage' => 'name',
                'type'    => 'urlname',
                'widget'  => 'text',
                'type_config' => [
                    'allow_catenate' => true,
                ],
            ),
            'title' => [
                'title' => 'title',
                'storage' => 'title',
                'required' => true,
                'type' => 'text',
                'widget' => 'text',
            ],
            'abstract' => [
                'title' => 'abstract',
                'storage' => 'abstract',
                'type' => 'text',
                'widget' => 'textarea',
            ],
            'content' => [
                'title' => 'content',
                'storage' => 'content',
                'required' => true,
                'type' => 'text',
                'type_config' => [
                    'output_mode' => 'html'
                ],
                'widget' => 'tinymce',
            ],
            'related' => [
                'title' => 'related stories',
                'storage' => 'extra3',
                'type' => 'select',
                'type_config' => [
                    'require_corresponding_option' => false,
                    'allow_multiple' => true,
                    'options' => [],
                    'multiple_storagemode' => 'imploded_wrapped',
                ],
                'widget' => 'autocomplete',
                'widget_config' => [
                    'clever_class' => 'article',
                ],
            ],
            'image' => [
                'title' => 'image',
                'storage' => null,
                'type' => 'image',
                'type_config' => [
                    'filter_chain' => 'resize(800, 600)',
                    'auto_thumbnail' => array(200, 200),
                ],
                'widget' => 'image',
                'hidden' => true,
            ],
        ],
    ],
];
```

Aside from specifying the data type, field name and storage location, Schemas are the place where widgets are assigned to content, and input validation can be triggered.

Schema fields have the following main properties:

### Storage

This is used to tell the system where to store the contents of the field. These can be the fields the object has in the database. In addition to regular Midgard fields, two other possibilities exist:

- `parameter` - store the content to a [Parameter](Parameters) of the object
- `attachment` - store the content to a file [Attachment](Attachments) of the object

Furthermore, it is possible to specify `null` as the storage location, which means that no automatic storage will happen or `tmp`, which will save contents in a temporary object.

### Type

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

Creating custom Schemas
-----------------------

To create your own Datamanager Schema, just override the include path in the [[Component configuration]]:

```
 "schemadb"       => "path-to-my-schema",
```

`path-to-my-schema` should then include the schema you want to use
