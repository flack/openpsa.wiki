Most of [[MidCOM]]'s [[Services]] are available through the global `midcom::get()` accessor:

``` php
midcom::get()->componentloader->load('org.openpsa.documents');
```

Structure
---------

-   `midcom::get()` - This is a [midcom_application](midcom_application) objects, with all the respective attributes and methods (see [[midcom_application]] for a complete listing).
    -    `midcom::get()->auth` - Access point to [midcom.services.auth](midcom.services.auth).
        -   `midcom::get()->auth->admin` - true when the currently logged in User has admin privileges
        -   `midcom::get()->auth->user` - A [midcom_core_user](midcom_core_user) object of the currently logged in User
        -   `midcom::get()->auth->sessionmgr`
    -   `midcom::get()->cache` - [[Caching]] service
    -   `midcom::get()->componentloader` - [[midcom_helper__componentloader]] object. Can be used to load [[Components]]
        -   `midcom::get()->componentloader->manifests` - An array of available component manifests
    -   `midcom::get()->componentloader->dbclassloader` - Access point to the [MidCOM Service](MidCOM_Services) [[midcom_services_dbclassloader]]
    -   `midcom::get()->dbfactory` - Access point to [[midcom_helper__dbfactory]]
    -   `midcom::get()->i18n` - [[midcom_services_i18n]] object
    -   `midcom::get()->indexer` - [[midcom_services_indexer]] object
    -   `midcom::get()->metadata` - [[midcom_services_metadata]] object
    -   `midcom::get()->permalinks` - [[midcom_services_permalinks]] interface
    -   `midcom::get()->metadata` - [[midcom_services_metadata]] object
    -   `midcom::get()->rcs` - [[midcom_services_rcs]] object
    -   `midcom::get()->serviceloader` - [[midcom_helper_serviceloader]] object
    -   `midcom::get()->session` - [[midcom_service__sessioning]] object
    -   `midcom::get()->style` - [[midcom_helper__styleloader]] object
    -   `midcom::get()->toolbars` - Access point to the [MidCOM Toolbars](MidCOM_Toolbars) service
    -   `midcom::get()->tmp` - [[midcom_services_tmp]] object
    -   `midcom::get()->uimessages` - [[midcom_services_uimessages]] object

### Backwards Compatibility

Under the Midgard1 extension (and under Midgard 2 in backwards-compatibility mode) you can alternatively use the `$_MIDCOM` superglobal provided by the extension:

``` php
//old syntax:
$_MIDCOM->componentloader->load('org.openpsa.documents');
```

See [$_MIDCOM Superglobal Migration Table]($_MIDCOM_Superglobal_Migration_Table) for a full mapping.