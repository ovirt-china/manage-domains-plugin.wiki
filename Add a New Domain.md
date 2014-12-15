|**:warning: First, be sure you installed correctly the plugin by following the Installation process on the [Release Notes](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/releases).**|
|----|

##### 1. Click on the `Add` button in the `Menu Bar`.

![Click on the Add button](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-1.png)

##### 2. The `Add Dialog` is appearing.

![The Add Dialog](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-2.png)

Here are the description of all the fields:

**General Parameters** *(Requiered)*

| Field      | Description                                                                |
|------------|----------------------------------------------------------------------------|
| `Domain`   | The domain you want to add.                                                |
| `Provider` | The LDAP provider type¹ of server used for the domain.                     |
| `User`     | The domain user.                                                           |
| `Password` | The password to manage the domain (You can use the Password File instead). |


¹ The LDAP provider type of server used for the domain, can be one of :


| Type  | Descripion                  |
|-------|-----------------------------|
| ad    | Microsoft Active Directory  |
| ipa   | freeIPA                     |
| rhds  | Red Hat Directory Server    |
| itds  | IBM Tivoli Directory Server |
| oldap | OpenLDAP                    |

**Advanced Parameters**

| Field            | Description                                                                                    |
|------------------|------------------------------------------------------------------------------------------------|
| `Add Permission` | Add engine superuser permissions to the user.                                                  |
| `Config File`    | Use the given alternate configuration file. [Use the absolute path of the file on the machine] |
| `LDAP Servers`   | A comma delimited list of LDAP servers to be set to the domain.                                |
| `Resolve KDC`    | Resolve KDC servers using DNS (don't assume they are the same as LDAP servers).                |
| `Password File`  | A file containing the password. [Use the absolute path of the file on the machine]             |  


##### 3. Fill the fields and click on the `Ok` button.

![Click on the Ok button](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-3.png)

##### 4. Wait until the plugin finish to process the request.

![Add Dialog Processing](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-4.png)

##### 5. End of the Process
If everything worked correctly, you should see a notification of the success. If the domain doesn't appear yet in the Table of Domain, please wait for the refresh to finish.

![Successful Notification](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-5.png)

Otherwise, you will see a notification of the failure. If you want more information about the failure check your [browser console](http://webmasters.stackexchange.com/questions/8525/how-to-open-the-javascript-console-in-different-browsers).