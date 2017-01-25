##Scaling SF instances
You can specify number of instances of your application you want to have deployed via parameter called "InstanceCount". By default it's set to -1 which means application will be deployed to all available hosts.<BR>
You can limit number of deployment of this application by modifying this value and redeploying an application. In this case make sure "upgrade" is not being checked when you deploy application since you are changing number of hosts for your application which is set once during initial deployment. Change InstanceCount to 2 and deploy application, notice that it's now hosted only on 2 out of 3 servers<BR>
```xml
<Parameters>
  <Parameter Name="PI_InstanceCount" DefaultValue="2" />
</Parameters>
```
<IMG src="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/sf11.PNG">


