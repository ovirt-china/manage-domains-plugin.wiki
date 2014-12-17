# Architecture

![Architecture EMD Plugin](https://raw.githubusercontent.com/eayun/UIPlugin-Engine-Manage-Domains/master/Mockup/wiki-pictures/Diagram-Architecture-emd-plugin.png)
<p align="center">*The Architecture of the Plugin*</p>
# UIPlugin

The UIPlugin is using the [AngularJS v1.3.0](https://docs.angularjs.org) javascript framework and the [Patternfly v1.0.5](https://www.patternfly.org/) css framework.

# Jave Servlet
## Password Input
Due to design of the Engine-Manage-Domains CLI, when a user enter a password in the UIPlugin, the Servlet create a passwordFile to input it to the CLI. The new passwordFile has a random name of 10 characters followed by the extension .txt and is delete after the command is completed.