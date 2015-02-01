This [MidCOM Component](MidCOM_Components "wikilink") provides a contact management system for [OpenPSA](OpenPSA "wikilink"). It is used by other parts of the system wherever person- or group-specific information is processed. The component's features include

-   Management of contacts and organizations
-   a personal shortlist of contacts (realized via [net.nehmer.buddylist](net.nehmer.buddylist "wikilink"))
-   search functionality
-   automatic hooks to recognize duplicate entries.
-   Integration into OpenPSA's [relatedto](org.openpsa.relatedto "wikilink") system.

### Microformat support

If entries include a homepage link, contacts will automatically (via a [midcom.services.at](midcom.services.at "wikilink") entry) search the URL for microformats and extract information if possible.

Contacts uses [org.openpsa.contactwidget](org.openpsa.contactwidget "wikilink") to display entries in a hCard-compatible microformat.

Data Structure
--------------

### Contacts/Users

Contacts are an extension to the MidCOM [Persons](Persons "wikilink") class, but user accounts for entries are disabled by default (i.e. new contacts cannot log into OpenPSA, but the administrator could grant access rights later). Contacts can be associated with one or more organizations

### Organizations/Groups

Organizations are an extension of the builtin MidCOM [Groups](Groups "wikilink")), and are itself a hierarchical tree structure.

Memberships are handled with the builtin MidCOM core classes as well. The buddylist entry class is mapped into the component namespace as `org_openpsa_contacts_buddy_dba`

### Privileges

This component also provides an [ACL](ACL "wikilink") interface where access and edit rights for the different parts of the OpenPSA system can be set for users and groups.

Quicklinks
----------


[1](http://ragnaroek.pear.midgard-project.org/index.php?package=org_openpsa_contacts) [PEAR](PEAR "wikilink") package in channel

[Category:MidCOM Components](Category:MidCOM_Components "wikilink") [Category:OpenPSA](Category:OpenPSA "wikilink")