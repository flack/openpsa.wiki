This class holds methods which help dealing with authentication and [MidCOM ACL](MidCOM_ACL "wikilink") handling. They can be acessed from elements vie the [MidCOM PHP Superglobal](MidCOM_PHP_Superglobal "wikilink") in the following form:

``` php
midcom::get()->auth->require_valid_user();
midcom::get()->auth->can_do('midgard:create', $object);
```

[MidCOM](MidCOM "wikilink") uses a system of privileges which are defined in [midcom_core_privilege](midcom_core_privilege "wikilink"). These may be checked or changed with various methods.

Available Methods
-----------------

-   access_denied
-   can_do
-   can_user_do
-   can_write
-   delete_virtual_group
-   drop_sudo
-   get_all_vgroups
-   get_assignee
-   get_default_privileges
-   **get_group** - expects an ID and returns a [midcom_core_group](midcom_core_group "wikilink") Object
-   **get_midgard_group_by_name** expects a name and returns a [midcom_core_group](midcom_core_group "wikilink") Object
-   get_owner_default_privileges
-   get_privileges
-   **get_user** - requires a valid ID or [GUID](GUIDs "wikilink") and returns a [midcom_core_user](midcom_core_user "wikilink") Object
-   **get_user_by_name** - requires a valid username and returns a [midcom_core_user](midcom_core_user "wikilink") Object
-   initialize
-   **is_group_member** - requires a [midcom_core_group](midcom_core_group "wikilink") object or a string identifying the [Group](Groups "wikilink") and optionally a [midcom_core_user](midcom_core_user "wikilink") object
-   is_valid_user
-   logout
-   midcom_services_auth
-   privilege_exists
-   register_default_privileges
-   register_virtual_group
-   register_virtual_groups
-   request_sudo
-   **require_admin_user** - checks if the currently logged-in user has admin privileges and displays a login box if s/he hasn't
-   require_do
-   require_group_member
-   require_user_do
-   **[require_valid_user](require_valid_user "wikilink")**
-   require_write
-   show_login_form
-   show_login_page

Weblinks
--------

<http://midcomapi.contentcontrol-berlin.de/midcom-services/midcom_services_auth.html>

[Category:MidCOM](Category:MidCOM "wikilink") [Category:MidCOM Services](Category:MidCOM_Services "wikilink")