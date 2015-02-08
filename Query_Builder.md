Query Builder is a feature in the [Midgard](Midgard "wikilink") Framework which is used to unify queries to the [Midgard MySQL Database](Midgard_MySQL_Database "wikilink") for optimization purposes. It only works with data structures based on [MgdSchema](MgdSchema "wikilink"). Under [Midgard2](Midgard2 "wikilink"), it is superseded by the [QuerySelect](QuerySelect "wikilink") API.

In [MidCOM](MidCOM "wikilink"), Query Builder functionality is available via the [MidCOM Database Abstraction Layer](MidCOM_Database_Abstraction_Layer "wikilink"). Its individual classes provide a `new_query_builder()` method, and the class [midcom_helper__dbfactory](midcom_helper__dbfactory "wikilink") (accessible via the [MidCOM PHP Superglobal](MidCOM_PHP_Superglobal "wikilink")) allows for generic access.

Query Builder always returns MgdSchema objects. If only specific bits of information are needed, [Midgard Collector](Midgard_Collector "wikilink") can be used instead.

Aside from attributes, [Midgard Metadata](Midgard_Metadata "wikilink"), [Attachment](Attachments "wikilink") and [Parameter](Parameters "wikilink") constraints can be used when querying objects.

Example
-------

``` php
// Instantiate Query Builder for an Article object
$qb = new MidgardQueryBuilder('midgard_article');

// List articles only in topic 123
$qb->add_constraint('topic', '=', 123);

// Run the query
$articles = $qb->execute();

// Show the articles
foreach ($articles as $article)
{
    echo $article->title . "<br />\n";
}
```