##Deploying your Windows Container to SF
You can author your Service Fabric application either by hand or by using Visual Studio. Steps below will rely on Visual Studio to deploy our container image created in previous steps.
Steps
<OL>
<LI>Install Visual Studio and template for service Fabric</LI>
Install Azure Service Fabric SDK and tools on your dev machine from WebPI installer. Open Visual Studio and choose to create a new project of type "Cloud/Service Fabric Application". On second screen choose "Guest Container" and put your image name and name of your application. <BR>
<IMG SRC="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/SF1.PNG"><BR>
<IMG SRC="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/sf2.PNG">
