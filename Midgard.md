Midgard is an Open Source persistent storage framework available under the LGPL for Linux and Mac OS X. It operates on a database backend and provides an object-oriented access to its storage in mutliple programming languages. It is suitable for desktop and web applications and provides features like [D-Bus](D-Bus "wikilink")-based signals and replication.

The Midgard Core handles all database operations as well as other fundamentals like authentication and replication.

__toc__

Development
-----------

[Midgard Concepts and Features](Midgard_Concepts_and_Features "wikilink") like [MgdSchema](MgdSchema "wikilink") technology, [Query Builder](Query_Builder "wikilink") and [Midgard Collector](Midgard_Collector "wikilink") are available to developers in the form of [Midgard APIs](Midgard_APIs "wikilink") for PHP, Java, Python and Ruby.

Currently, midgard-php is the most heavily-used language binding, which provides the foundation for the [MidCOM](MidCOM "wikilink") CMS Framework. [MidCOM Component](MidCOM_Components "wikilink") developers should use Midgard functionality only indirectly through the [MidCOM](MidCOM "wikilink") Framework, where [MidCOM ACL](MidCOM_ACL "wikilink") and other additional features are added.


[Midgard Constants](Midgard_Constants "wikilink")

[Midgard PHP Superglobals](Midgard_PHP_Superglobals "wikilink")

Command-Line Tools
------------------


[Datagard](Datagard "wikilink") - used for database setup, updates and legacy applications installation

[midgard-config](midgard-config "wikilink")

[midgard-owner](midgard-owner "wikilink")

[midgard-pageresolve](midgard-pageresolve "wikilink")

[midgard-preparse](midgard-preparse "wikilink")

[midgard-query](midgard-query "wikilink")

[midgard-schema](midgard-schema "wikilink")

[midgard-snippet](midgard-snippet "wikilink")

Installation
------------

For current Midgard versions, packages exist for SuSE, Fedora and Debian via Suse's Open Build Service (OBS). Source installation is partly automated and involves ./configure-ing, make-ing and make install-ing the different parts of the system. After that, a MySQL-Database for Midgard can be created via [Datagard](Datagard "wikilink"). When Apache is correctly configured and restarted, Midgard should run and a new [Host](Hosts "wikilink") can be created in the browser using [Midgard Site Wizard](Midgard_Site_Wizard "wikilink"). See [Midgard Installation](Midgard_Installation "wikilink") for more details.

### Dependencies

For Midgard 1, Apache 2.x (MPM Prefork) is required. As of version 1.8, MySQL versions starting from 4.1 can be used as a database backend. Midgard 2 supports other RDBMs as well through the use of libgda and does not required any specific web server.

### Configuration

Midgard uses per-database configuration files usually located in /etc/midgard/conf.d/DB_NAME. Furthermore, each Midgard-powered Apache virtual host needs specific Midgard directives in it. Both are usually generated when setting up a new database with Datagard. The virtual host configuration files are loaded from a very short config files which is included from Apache's main config file.

See also [Troubleshooting](Troubleshooting "wikilink") for typical installation issues.

### Setup


[Midgard Apache Directives](Midgard_Apache_Directives "wikilink")

Version History
---------------


[8.09](Midgard_CMF_8.09 "wikilink")

[1.8](Midgard_CMF_1.8 "wikilink")

[1.7](Midgard_CMF_1.7 "wikilink")

[1.6](Midgard_CMF_1.6 "wikilink")

[1.5](Midgard_CMF_1.5 "wikilink")

### Packaging

Midgard consists of

-   [Midgard-core](Midgard-core "wikilink") - the C core
-   [php5-midgard](php5-midgard "wikilink") - the language bindings for PHP 5 (other bindings are available as well)

Note: the package names might be different for older versions. In some versions, the [MidCOM](MidCOM "wikilink") Framework and some of it's [Components](MidCOM_Components "wikilink") were included, nowadays they are installed via [PEAR](PEAR "wikilink") automatically during installation.

Weblinks
--------


Main Midgard CMF site: <http://www.midgard-project.org/>

Developer services: <http://trac.midgard-project.org/>

Presentation on Midgard2: <http://www.slideshare.net/bergie/midgard-2-the-cloud-you-can-control-presentation>

[Category:Midgard](Category:Midgard "wikilink")