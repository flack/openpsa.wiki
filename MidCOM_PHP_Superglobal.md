$_MIDCOM is a superglobal variable provided by the Midgard1 extension (and by Midgard 2 in backwards-compatibility mode). In OpenPSA 9, the use of the $_MIDCOM superglobal is discouraged. Developers should access the functionality with the `midcom::get()` method instead:

``` php
//old syntax:
$_MIDCOM->componentloader->load('org.openpsa.documents');
//new syntax:
midcom::get('componentloader')->load('org.openpsa.documents');
```

See [$_MIDCOM Superglobal Migration Table]($_MIDCOM_Superglobal_Migration_Table) for a full mapping.

Structure
---------

$_MIDCOM used to store the [midcom_application](midcom_application) object, the main controlling instance of the [MidCOM](MidCOM) framework. It was usually linked to $GLOBALS\['midcom'\], so the same functionality is available there.

-   $_MIDCOM - This is a [midcom_application](midcom_application) objects, with all the respective attributes and methods (see [midcom_application](midcom_application) for a complete listing).
    -   $_MIDCOM-&gt;auth - Access point to [midcom.services.auth](midcom.services.auth).
        -   $_MIDCOM-&gt;auth-&gt;admin - true when the currently logged in User has admin privileges
        -   $_MIDCOM-&gt;auth-&gt;user - A [midcom_core_user](midcom_core_user) object of the currently logged in User
        -   $_MIDCOM-&gt;auth-&gt;sessionmgr
    -   $_MIDCOM-&gt;cache
    -   $_MIDCOM-&gt;componentloader - [midcom_helper__componentloader](midcom_helper_componentloader) object. Can be used to load [MidCOM Components](MidCOM_Components)
        -   $_MIDCOM-&gt;componentloader-&gt;manifests - An array of available manifests for [MidCOM Components](MidCOM_Components).
    -   $_MIDCOM-&gt;dbclassloader - Access point to the [MidCOM Service](MidCOM_Services) [midcom_services_dbclassloader](midcom_services_dbclassloader)
    -   $_MIDCOM-&gt;dbfactory - Access point to [midcom_helper__dbfactory](midcom_helper_dbfactory)
    -   $_MIDCOM-&gt;i18n - [midcom_services_i18n](midcom_services_i18n) object
    -   $_MIDCOM-&gt;indexer - [midcom_services_indexer](midcom_services_indexer) object
    -   $_MIDCOM-&gt;midgard
    -   $_MIDCOM-&gt;metadata - [midcom_services_metadata](midcom_services_metadata) object
    -   $_MIDCOM-&gt;permalinks - [midcom_services_permalinks](midcom_services_permalinks) interface
    -   $_MIDCOM-&gt;metadata - [midcom_services_metadata](midcom_services_metadata) object
    -   $_MIDCOM-&gt;rcs - [midcom_services_rcs](midcom_services_rcs) object
    -   $_MIDCOM-&gt;serviceloader - [midcom_helper_serviceloader](midcom_helper_serviceloader) object
    -   $_MIDCOM-&gt;session - [midcom_service__sessioning](midcom_service_sessioning) object
    -   $_MIDCOM-&gt;style - [midcom_helper__styleloader](midcom_helper_styleloader) object
    -   $_MIDCOM-&gt;toolbars - Access point to the [MidCOM Toolbars](MidCOM_Toolbars) service
    -   $_MIDCOM-&gt;tmp - [midcom_services_tmp](midcom_services_tmp) object
    -   $_MIDCOM-&gt;uimessages - [midcom_services_uimessages](midcom_services_uimessages) object