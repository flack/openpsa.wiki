In addition to [[Midgard]]'s [templating mechanisms](Templating_in_Midgard), the [MidCOM Style Engine](MidCOM_Style_Engine) offers some more. The most important difference between regular Midgard and [[MidCOM]] is that [[Topics]] can be associated with [[Styles]], which means that one can define a different style for each Topic instead of for all Topics.

Loading Style Elements
----------------------

[[MidCOM]] offers the possibility to load [Style Elements](Style_Elements). These must be referenced from either [style-init](style-init) or [style-finish](style-finish) with the method `[[/midcom_show_style|midcom_show_style]]`. With `midcom_show_style`, it is possible to load Style Elements from the entire Style tree, not just from the Style associated with the current Topic.

Component default Style Elements
--------------------------------

[MidCOM Components](MidCOM Components) are shipped with a default set of Style Elements which are called at specific points under certain request URLs. These can be overwritten by creating a Style Element by the same name in the Style associated with the Topic in question. It is always a good idea to copy the default Style Element from the Component's directory and edit it afterwards, instead of writing one's own Style Elements from scratch.

Substyles
---------

### midcom-substyle

The Topic's Style can be overwritten with a [Substyle](Substyles). This can be done by explicitly naming a Substyle as a parameter for the [MidCOM URL Method](MidCOM_URL_Methods) `substyle`. This URL method also works when used together with [[dynamic_load]], enabling a Component to load content from another Component with a Style specific to this context.

**Example**

In `/topic1`, Style element `element1` in Style `style1` calls the request url `/topic2/request_url` in `topic2` (associated with `style2`) and requests the [Substyle](Substyles) `substyle1`:

```php
midcom::get()->dynamic_load("midcom-substyle-substyle1/topic2/request_url");`
```

This calls the Component associated with `topic2` and the Style Element responsible for rendering `request_url`. Because of the use of `midcom-substyle`, MidCOM's Style Engine will look in `/style2/substyle1`, if nothing can be found there, it will look in `/style2`. If both of those don't contain the necessary Style Element, the Component default Style Element will be used.

### Datamanager Schemas

In most [MidCOM Components](MidCOM Components), if more than one [[MgdSchema]] is available, an implicit Substyle which is named like the Schema is available. For example, if a Topic `topic_a` has two Schemas, schema_b and schema_c, MidCOM will try to load the Style Elements from `topic_a Style/schema_a` or `topic_a Style/schema_b` respectively. If those are not available, `topic_a Style` is loaded instead.

Symlink Content Topic
---------------------

While midcom-substyle and dynamic_load can be used to load an individual object into a different style, some [Components](MidCOM Components) also offer the possibility to create a completely separate "view" of a particular [Topic](Topics) by creating a [Symlink Content Topic](Symlink_Content_Topics). This is a Topic which has its own Style but reuses data available under a different topic, thus allowing to create a completely separate Look and Feel while keeping all data centralized in one spot.
