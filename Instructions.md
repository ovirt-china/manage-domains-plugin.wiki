First, be sure you installed correctly the plugin by following the Installation on the Release Notes.

Composition of the UI
=====================

The UI is composed of three different parts:  
1. The `Menu Bar`  
2. The `Notification Panel`  
3. The `Table of Domains`

![Composition of the plugin](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-area.png)<p align="center">*The Different Areas of the Plugin UI*</p>

The Menu Bar
------------

The `Menu Bar` contains 2 buttons:  
1. The `Add` button to add a new domain.  
2. The `Refresh` button to refresh manually the list of domains.

![Composition of the menu bar](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/menu-bar-area.png)

The `Menu Bar` also contains a spinner to notify the user that the plugin is working.

![Processing state of the menu bar](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/menu-bar-processing.png)

The Notification Panel
----------------------

The `Notification Panel` displays the last message send by the plugin to the user.

![Examples of notifications](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/notification-examples.png)<p align="center">*Examples of notifications*</p>

The Table of Domains
--------------------

The `Table of Domains` contains all the informations about the different domains added to the current oVirt-Engine:  
1. The `Domain` name.  
2. The `Username` in the domain associate with the oVirt-Engine.  
3. The `Actions` the user can perform on the domains :  
 a. The `Edit` button to edit parameters of the domain.  
 b. The `Delete` button to remove the domain.

![The Different Areas of the Table of Domains](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/table-area.png)<p align="center">*The Different Areas of the Table of Domains*</p>

Add a new domain
================

1.	Click on the `Add` button in the `Menu Bar`.

	![Click on the Add button](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-1.png)

2.	The `Add Dialog` is appearing.

	![The Add Dialog](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-2.png)

	Here are the description of all the fields:

	**General Parameters** *(Requiered)*

| Field      | Description                                                                |
|------------|----------------------------------------------------------------------------|
| `Domain`   | The domain you want to add.                                                |
| `Provider` | The LDAP provider type¹ of server used for the domain.                     |
| `User`     | The domain user.                                                           |
| `Password` | The password to manage the domain (You can use the Password File instead). |

```
¹ The LDAP provider type of server used for the domain, can be one of :
```

| Type  | Descripion                  |
|-------|-----------------------------|
| ad    | Microsoft Active Directory  |
| ipa   | freeIPA                     |
| rhds  | Red Hat Directory Server    |
| itds  | IBM Tivoli Directory Server |
| oldap | OpenLDAP                    |

```
**Advanced Parameters**
```

| Field            | Description                                                                                    |
|------------------|------------------------------------------------------------------------------------------------|
| `Add Permission` | Add engine superuser permissions to the user.                                                  |
| `Config File`    | Use the given alternate configuration file. [Use the absolute path of the file on the machine] |
| `LDAP Servers`   | A comma delimited list of LDAP servers to be set to the domain.                                |
| `Resolve KDC`    | Resolve KDC servers using DNS (don't assume they are the same as LDAP servers).                |
| `Password File`  | A file containing the password. [Use the absolute path of the file on the machine]             |

1.	Fill the fields and click on the Ok button.

	![Click on the Ok button](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-3.png)

2.	Wait until the plugin finish to process the request.

	![Add Dialog Processing](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-4.png)

3.	If everything worked correctly, you should see a successful notification. If the domain does appear yet in the Table of Domain, please wait for the Refresh to finish.

	![Successful Notification](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/plugin-add-5.png)

Edit an existing domain
=======================

Delete a domain
===============
