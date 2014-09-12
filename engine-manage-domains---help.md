engine-manage-domains: add/edit/delete/validate/list domains
USAGE:
        engine-manage-domains -action=ACTION [-domain=DOMAIN -provider=PROVIDER -user=USER -passwordFile=PASSWORD_FILE -interactive -configFile=PATH -addPermissions -forceDelete -ldapServers=LDAP_SERVERS] -report
Where:
        ACTION             action to perform (add/edit/delete/validate/list). See details below.
        DOMAIN             (mandatory for add, edit and delete) the domain you wish to perform the action on.
        PROVIDER           (mandatory for add, optional for edit) the LDAP provider type of server used for the domain. Among the supported providers IPA, RHDS, ITDS, ActiveDirectory and OpenLDAP.
        USER               (optional for edit, mandatory for add) the domain user.
        PASSWORD_FILE      (optional for edit, mandatory for add) a file containing the password in the first line.
        interactive        alternative for using -passwordFile - read the password interactively.
        PATH               (optional) use the given alternate configuration file.
        LDAP_SERVERS       (optional) a comma delimited list of LDAP servers to be set to the domain.

        Available actions:
        add
        Examples:
                -action=add -domain=example.com -user=admin -provider=IPA -passwordFile=/tmp/.pwd
                        Add a domain called example.com, using user admin with ldap server type IPA and read the password from /tmp/.pwd.
                -action=edit -domain=example.com -provider=ActiveDirectory -passwordFile=/tmp/.new_password
                        Edit the domain example.com, using another password file and updated the provider type to Active Directory.
                -action=delete -domain=example.com [-forceDelete]
                        Delete the domain example.com.
                -forceDelete Optional parameter used in combination with -action=delete to skip confirmation of operation.
                        Default behaviour is prompt for confirmation of delete.
                -action=validate
                        Validate the current configuration (go over all the domains, try to authenticate to each domain using the configured user/password.).
                -report In combination with -action=validate will report all validation error, if occured.
                        Default behaviour is to exit when a validation error occurs.
                -addPermissions In combination with -action=add/edit will add engine superuser permissions to the user.
                        Default behaviour is not to add permissions.
                -action=list
                        Lists the current configuration.
                -h
                        Show this help.
