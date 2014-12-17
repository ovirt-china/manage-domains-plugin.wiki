This plugin is a web interface to interact with the [engine-manage-domains](http://www.ovirt.org/OVirt_engine_tools#engine-manage-domains) tool. It is composed of two distinct parts: the User Interface and the API.

![Architecture EMD Plugin](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/Diagram-Architecture-emd-plugin.png)
<p align="center">The Architecture of the Plugin</p>

## User Interface
The User Interface called `EMD UI Plugin` on the diagram is a serie of html pages to manage the domains through a dedicated tab in the oVirt WebAdmin. It also sends requests to its dedicated API and display responses from it.

The UI is based on the [AngularJS v1.3.0](https://docs.angularjs.org) Javascript Framework and the [Patternfly v1.0.5](https://www.patternfly.org/) CSS Framework.

If you want to have more information about the UI, please read the wiki page: [Composition of the UI](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/Composition-of-the-UI).

You can find all the UI code in the folder [`/UIPlugin-Engine-Manage-Domains/UIPlugin`](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/tree/master/UIPlugin).

![Screenshot of the Plugin](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/mockup-emd-tab.png)
<p align="center">Screenshot of the Plugin Main Tab</p>

# API
The API is based on a Java Servlet build on [RESTEasy 2.3.1.GA](http://resteasy.jboss.org/). It is translating the API requests in shell command to interact with the engine-manage-domains tool.

If you want more information about the API, please read the wiki page: [Servlet API](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/Servlet-API)

You can find all the API code in the folder [`/UIPlugin-Engine-Manage-Domains/Servlet`](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/tree/master/Servlet).

# Backend
The API is communicating with the [engine-manage-domains](http://www.ovirt.org/OVirt_engine_tools#engine-manage-domains) tool developed by the official oVirt Team.

If you want more precision about this oVirt Engine Tool, please read the following wiki page: [CLI Documentation](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/CLI-Documentation)