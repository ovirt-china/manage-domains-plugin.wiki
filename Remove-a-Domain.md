|**:warning: First, be sure you installed correctly the plugin by following the [Installation Process](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/Installation).**|
|----|

##### 1. Click on the `Delete` button corresponding to the Domain you want to remove

![Click on the Delete button](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/raw/master/Mockup/wiki-pictures/plugin-remove-1.png)

##### 2. Confirm the deletion in the popup window

![The Confirmation Windows](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/raw/master/Mockup/wiki-pictures/plugin-remove-2.png)

##### 3. Wait until the plugin finish to process the request

![Processing in the Menu Bar](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/raw/master/Mockup/wiki-pictures/menu-bar-processing.png)

##### 4. End of the Process
If everything worked correctly, you should see a notification of the success. If the modifications don't appear yet in the Table of Domain, please wait for the refresh to finish.

![Successful Remove Notification](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/raw/master/Mockup/wiki-pictures/plugin-remove-3.png)

Otherwise, you will see a notification of the failure. If you want more information about the failure check your [browser console](http://webmasters.stackexchange.com/questions/8525/how-to-open-the-javascript-console-in-different-browsers).

##### 5. Remove all users and groups

Remove all users and groups of this domain using the Administration portal or the API.

##### 6. Restart the Engine
OVirt Engine restart is required in order for the changes to take place :   
 1. Connect to the machine using ssh
 2. Enter `service ovirt-engine restart`