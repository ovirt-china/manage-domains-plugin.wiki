**[WORK IN PROGRESS]**

> _As the project is still in an early stage of development, we are not able to precisely describe the installation process._

> _However, it will come with the first functional release. So stay tuned and look at the [Roadmap](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/Roadmap) to know more._

#Deploying the UIPlugin
1. Copy all what is inside the `/UIPlugin` directory in the repo to the `/usr/share/ovirt-engine/ui-plugins` directory of your machine.
2. Write the address of the ovirt-engine server at the of the file `plugin.js` here : `allowedMessageOrigins: ['https://0.0.0.0']`
3. Write the address of the Jboss servlet running the API at the beginning of the file `ajax.js` here : `app.value('URL', 'https://0.0.0.0:8443/engineManageDomains');`
4. Copy the file [ovirt-plugin-emd.conf](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/ovirt-plugin-emd.conf) in the folder `/etc/httpd/conf.d` and run `service httpd restart`.

###Resources
* [Documentation about the UIPlugins](http://www.ovirt.org/Features/UIPlugins)

#Deploying the servlet
As oVirt is working on Jboss, the servlet should be created to fullfill the need of a Jboss servlet.

1. Go to `UIPlugin-Engine-Manage-Domains/Servlet/ServletUIPluginEMD`
2. Type `mvn compile`
3. Type `mvn package`
4. Copy the `.war` file from the directory `UIPlugin-Engine-Manage-Domains/Servlet/ServletUIPluginEMD/target` to the directory `/var/lib/ovirt-engine/jboss_runtime/deployments` on the server.

###Resources
* [How to deploy a servlet on Jboss 7.0.x](https://docs.jboss.org/jbossweb/7.0.x/deployer-howto.html)