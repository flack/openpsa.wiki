Collector is a [Midgard](Midgard "wikilink") database query API which works similar to [Query Builder](Query_Builder "wikilink"). The main difference between the two is that Collector doesn't return [MgdSchema](MgdSchema "wikilink") objects as results, but an array with user-definable keys. Thus, it is well-suited for performance-critical sections of code.

Example
-------

``` php
$mc = new midgard_collector('midgard_article', 'topic', 123);
$mc->add_constraint('name', '<>', "index");
$mc->set_key_property('id');
$mc->add_value_property('title');
$mc->execute();
foreach ($mc->list_keys() as $key => $empty)
{
    echo $mc->get_subkey($key, 'title');
}
```

In [MidCOM](MidCOM "wikilink"), collector should always be called via the [DBA](MidCOM_Database_Abstraction_Layer "wikilink") class, so that [MidCOM ACL](MidCOM_ACL "wikilink") checks can be executed.

Weblinks
--------

<http://www.midgard-project.org/documentation/php-midgard_collector/>

[Category: Midgard](Category:_Midgard "wikilink") [Category: Midgard API](Category:_Midgard_API "wikilink")