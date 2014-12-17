# Architecture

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

The API is based on a Java Servlet build on [RESTEasy 2.3.1.GA](http://resteasy.jboss.org/). If you want 

ManageDomain UI Plugin: a serise of html based pages, providing UI for manage domains, and send manage domains requests from client machines to the ManageDomain service
ManageDomain service: servlet based services, providing API for Manage domains, achieve doamins management by invoking native engine-manage-domains command line.

# Backend

## Password Input
Due to design of the Engine-Manage-Domains CLI, when a user enter a password in the UIPlugin, the Servlet create a passwordFile to input it to the CLI. The new passwordFile has a random name of 10 characters followed by the extension .txt and is delete after the command is completed.