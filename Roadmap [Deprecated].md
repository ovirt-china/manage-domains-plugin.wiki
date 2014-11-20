|**:warning: This Roadmap is not used anymore, please check the [Milestones](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/milestones) to follow the development process or check the [Waffle](https://waffle.io/eayun/uiplugin-engine-manage-domains) of the project.**|
|----|

#Plugin Alpha
The goal of this version is to release an Alpha Version which is working well without security breach.

[:golf: Milestone v0.4](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/milestones/Alpha%20Release%20(v0.4))

:pushpin: [Release of the v0.4](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/releases/tag/v0.4)

#Plugin Pre-Alpha ![Progress Bar](http://progressed.io/bar/100)
The goal of this version is to release a first working version of the plugin. Therefore, we will focus on the communication between the UIPlugin and the Servlet.

:pushpin: [Release of the v0.3](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/releases/tag/v0.3)

##List the domains
* [X] Create a button to refresh the list of domains
* [X] Animate the button to tell the user the request is processing [Tutorial](http://www.elijahmanor.com/animating-a-twitter-bootstrap-icon-with-css3/)
* [X] Handle the errors and displayed it to the user.

##Action on the domains
* [X] Create a new domain from the UIPlugin
* [X] Remove a domain from the UIPlugin
* [X] Edit a domain from the UIPlugin

#Servlet Pre-Alpha ![Progress Bar](http://progressed.io/bar/100)
The goal of this version is to release a first version of the servlet who is able to execute some command using the CLI of the Engine-Domain throught an API.

:pushpin: [Release of the v0.2](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/releases/tag/v0.2)

* [X] Design of the API
* [X] Interaction with the CLI of the Engine-Domain

#UIPlugin Pre-Alpha ![Progress Bar](http://progressed.io/bar/100)
The goal of this version is to release a first version of the UI as an empty shell ready to integrate the futures functions needed to communicate with the servlet.

:pushpin: [Release of the v0.1](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/releases/tag/v0.1)
## HTML Design
* [X] Design the **Main Tab**
* [X] Design the **Add Dialog**
* [X] Design the **Edit Dialog**
* [X] Design the **Remove Dialog**

## UIPlugin API
* [X] Open the dialogs from the **Main Tab**
* [X] ~~Make the items of the table in the **Main Tab** selectable~~
 * We chose to add some action buttons in each row as describe in the [AngularJS Data Table Pattern](https://www.patternfly.org/wikis/patterns/data-table/#inlineactions)
* [X] Add inline actions buttons to handle Edit and Remove
* [X] Pass the selected item to the dialogs (Using Local Storage)
* [X] Create a JSON object with the form in the dialog

#~~Pre-Functional Release~~ ![Progress Bar](http://progressed.io/bar/30)
**:loudspeaker: This version has been abandoned because the project is only focusing on the UI part at the moment. The development of the servlet will come later.**

The Pre-Functional Release is only to setup the components and to understand how they work together before beginning to implement some features.

##UI Plugin
* [x] Create the shell of the plugin [_[2de53cc214]_](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/commit/2de53cc21409399278f7b240676792dfb68ae726)
* [x] Place the plugin in WebAdmin [_[0404eac5fb]_](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/commit/0404eac5fb89f69402b64f72aff011d96ef77748)
* [ ] Send simple request to the servlet
* [ ] Receive simple response from the servlet

##Servlet
* [x] Create a simple servlet [_[699a3789d0]_](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/commit/699a3789d000d0138312db22cc2b6ec144aae31d)
* [X] Deploy the servlet on Jboss [_[dabdd45d26]_](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/commit/dabdd45d264035a487f69b2498c0f5ed6255441c)
* [ ] Send simple response to UI Plugin request

##Documentation
* [ ] Describe the installation process