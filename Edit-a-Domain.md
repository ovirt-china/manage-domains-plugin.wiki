|**:warning: First, be sure you installed correctly the plugin by following the [Installation Process](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/Installation).**|
|----|

##### 1. Click on the `Edit` button in the row of the Domain you want to edit.

![Click on the Edit button]()

##### 2. The `Edit Dialog` is appearing.

![The Edit Dialog]()

Here are the description of all the fields:

**General Parameters** *(Requiered)*

| Field      | Description                                                                |
|------------|----------------------------------------------------------------------------|
| `Password` | The password to manage the domain (You can use the Password File instead). |

**Parameters to Edit**

:warning: Please fill only the fields you want to modify.

| Field            | Description                                                                                    |
|------------------|------------------------------------------------------------------------------------------------|
| `Provider` | The LDAP provider type¹ of server used for the domain.                     |
| `User`     | The domain user.                                                           |
| `Add Permission` | Add engine superuser permissions to the user.                        |
| `Config File`    | Use the given alternate configuration file. [Use the absolute path of the file on the machine] |
| `LDAP Servers`   | A comma delimited list of LDAP servers to be set to the domain.                                |
| `Resolve KDC`    | Resolve KDC servers using DNS (don't assume they are the same as LDAP servers).                |
| `Password File`  | A file containing the password. [Use the absolute path of the file on the machine]             |  

¹ The LDAP provider type of server used for the domain, can be one of :


| Type  | Descripion                  |
|-------|-----------------------------|
| ad    | Microsoft Active Directory  |
| ipa   | freeIPA                     |
| rhds  | Red Hat Directory Server    |
| itds  | IBM Tivoli Directory Server |
| oldap | OpenLDAP                    |


##### 3. Fill the fields and click on the `Ok` button.

![Click on the Ok button]()

##### 4. Wait until the plugin finish to process the request.

![Edit Dialog Processing]()

##### 5. End of the Process
If everything worked correctly, you should see a notification of the success. If the modifications don't appear yet in the Table of Domain, please wait for the refresh to finish.

![Successful Edit Notification]()

Otherwise, you will see a notification of the failure. If you want more information about the failure check your [browser console](http://webmasters.stackexchange.com/questions/8525/how-to-open-the-javascript-console-in-different-browsers).