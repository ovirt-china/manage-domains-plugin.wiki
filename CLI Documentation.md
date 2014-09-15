_We have taken the output of the command `engine-manage-domains --help` and made it a bit more readable to help us develop the plugin._

# Introduction
Using the `engine-manage-domains` tool it is possible to add/edit/delete/validate/list authentication domains to serve as resource for users authenticating to oVirt engine. 

# USAGE
`engine-manage-domains -action=ACTION [-domain=DOMAIN -provider=PROVIDER -user=USER -passwordFile=PASSWORD_FILE -interactive -configFile=PATH -addPermissions -forceDelete -ldapServers=LDAP_SERVERS] -report`

# Where:
* **ACTION** action to perform (add/edit/delete/validate/list). See details below.
* **DOMAIN** _(mandatory for add, edit and delete)_ the domain you wish to perform the action on.
* **PROVIDER** _(mandatory for add, optional for edit)_ the LDAP provider type of server used for the domain. Among the supported providers IPA, RHDS, ITDS, ActiveDirectory and OpenLDAP.
* **USER** _(optional for edit, mandatory for add)_ the domain user.
* **PASSWORD_FILE** _(optional for edit, mandatory for add)_ a file containing the password in the first line.
* **interactive** alternative for using `-passwordFile` - read the password interactively.
* **PATH** _(optional)_ use the given alternate configuration file.
* **LDAP_SERVERS** _(optional)_ a comma delimited list of LDAP servers to be set to the domain.

## Available actions:
### Add
`-action=add -domain=example.com -user=admin -provider=IPA -passwordFile=/tmp/.pwd`  
Add a domain called `example.com`, using user `admin` with ldap server type `IPA` and read the password from `/tmp/.pwd`.

### Edit
`-action=edit -domain=example.com -provider=ActiveDirectory -passwordFile=/tmp/.new_password`  
Edit the domain `example.com`, using another password file and updated the provider type to Active Directory.

### Delete
`-action=delete -domain=example.com [-forceDelete]`  
Delete the domain `example.com`.

### Force Delete
`-forceDelete`  
Optional parameter used in combination with `-action=delete` to skip confirmation of operation. Default behaviour is prompt for confirmation of delete.

### Validate
`-action=validate`  
Validate the current configuration (go over all the domains, try to authenticate to each domain using the configured user/password.).

### Report
`-report`  
In combination with -action=validate will report all validation error, if occured. Default behaviour is to exit when a validation error occurs.

### Add Permissions
`-addPermissions`  
In combination with `-action=add/edit` will add engine superuser permissions to the user. Default behaviour is not to add permissions.

### List
`-action=list`  
Lists the current configuration.

### Help
`-h`  
Show this help.
