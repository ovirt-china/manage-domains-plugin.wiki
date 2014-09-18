**[WORK IN PROGRESS]**

> _As the project is still in an early stage of development, we are not able to precisely describe the installation process._

> _However, it will come with the first functional release. So stay tuned and look at the [Roadmap](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/Roadmap) to know more._

#Deploying the UIPlugin
1. Copy all what is inside the `/UIPlugin` directory in the repo to the `/usr/share/ovirt-engine/ui-plugins` directory of your machine.

###Resources
* [Documentation about the UIPlugins](http://www.ovirt.org/Features/UIPlugins)

#Deploying the servlet
As oVirt is working on Jboss, the servlet should be created to fullfill the need of a Jboss servlet.

It seems, we have to create a .war file and upload it in the following directory: `/usr/share/ovirt-engine-jboss-as/standalone/deployments`.

###Resources
* [How to deploy a servlet on Jboss 7.0.x](https://docs.jboss.org/jbossweb/7.0.x/deployer-howto.html)