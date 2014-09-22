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

It seems that we have to parametrize the Jboss deployment-scanner carefully. Here is what we found looking for some specific keywords in the normal deployment-scanner configuration file:
```
grep -rnw / -e "deployment-timeout"
/usr/share/ovirt-engine/services/ovirt-engine/ovirt-engine.xml.in:177:      <deployment-scanner scan-interval="5000" path="$jboss_runtime/deployments" deployment-timeout="1200"/>
/usr/share/ovirt-engine-jboss-as/docs/schema/jboss-as-deployment-scanner_1_0.xsd:98:        <xs:attribute default="60" name="deployment-timeout" type="xs:int" use="optional">
/usr/share/ovirt-engine-jboss-as/docs/schema/jboss-as-deployment-scanner_1_1.xsd:106:        <xs:attribute name="deployment-timeout" type="xs:int" use="optional" default="600">
```

New folder to look for: `/var/lib/ovirt-engine/jboss_runtime/deployments`

###Resources
* [How to deploy a servlet on Jboss 7.0.x](https://docs.jboss.org/jbossweb/7.0.x/deployer-howto.html)