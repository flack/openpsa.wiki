[[MidCOM]] URL Methods are executed before any component processing is done. They all belong to the domain `midcom` and are executed by adding them at the beginnig of the request URL like this: `midcom-$name-$value`.

### `midcom-substyle-<string>`

This will set a substyle to the current component, which is appended to the style selected by the component at the moment the component style is loaded. The methods substyle_(append|prepend)'s work on the basis of this value then.

Note, that this first assignement is done between can_handle and handle, so it will serve as a basis for all component-side style switching operations.

The substyle URL switch is most useful in conjunction with midcom_application::[dynamic_load](dynamic_load)(). See also: [Templating in MidCOM](Templating_in_MidCOM)

### `midcom-serveattachmentguid-<guid>`

This will serve the attachment denoted by the given [GUID](GUID). It uses the default expiration time of serve_attachment (see there).

**Note:** While MidCOM only requires a GUID, a filename is often appended on this URL Method for Browser compatibility. This filename doesn't have to match the name of the Attachment, as MidCOM identifies it by GUID.

### `midcom-permalink-<guid>`

This will resolve the given GUID into the MidCOM NAP tree, relocating to the URL corresponding to the node/leaf. The Permalink can be created by using the [MidCOM Constant](MidCOM_Constants) MIDCOM_NAV_PERMALINK of any NAP data array. Upon resolving it, MidCOM will relocate to the automatically computed MIDCOM_NAV_FULLURL.

### `midcom-exec-<component>/filename.php`

Allows you to execute certain PHP files directly, in full MidCOM context. The argument is the name of the component, which holds the script to be executed. Script files are searched in the subdirectory `exec/` of the component. If you use `midcom` as component name, MidCOM core scripts, located in `lib/midcom/exec` will be accessible. The next argument is the name of the script file. Accessing subdirectories is not possible, only a single argument will be taken.

The scripts executed need to do their own permission checks, they will work with the credentials of the current MidCOM instance unconditionally.

Example: `http://$host/midcom-exec-midcom/reindex.php`

See available scripts at [MidCOM exec Scripts](MidCOM_exec_Scripts)

### `midcom-cache-<string>`

May take one of the following values:

- `invalidate` will clear the cache of the current site,
- `nocache` will bypass the content cache for the current request;


### `midcom-login-`

Tries to login the user based on credentials sent in POST data 


### `midcom-logout-`

Ends the current login session