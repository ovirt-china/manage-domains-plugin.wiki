**[WORK IN PROGRESS]**

> _As the project is still in an early stage of development, we are not able to precisely describe the operation of the plugin._

> _However, it will come with the first functional release. So stay tuned and look at the [Roadmap](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/Roadmap) to know more._

# UIPlugin

The UIPlugin is using the [AngularJS v1.3.0](https://docs.angularjs.org) javascript framework and the [Patternfly v1.0.5](https://www.patternfly.org/) css framework.

# Jave Servlet
## Password Input
Due to design of the Engine-Manage-Domains CLI, when a user enter a password in the UIPlugin, the Servlet create a passwordFile to input it to the CLI. The new passwordFile has a random name of 10 characters followed by the extension .txt and is delete after the command is completed.