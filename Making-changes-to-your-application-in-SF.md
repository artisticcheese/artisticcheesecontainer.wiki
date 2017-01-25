#How to deploy new versions of your container application in SF
To deploy new version of your application to service fabric you need to make changes to underlying application or service configuration files, change version numbers on all of them and redeploy it.<BR>
Example below actually based on issue I run into while deploying this `artisticchese\iis:version1` application. My tag in docker hub actually was spelled with capital "V" while manifest called for lower case which resulted in failed application run. To modify edit `servicemanifest.xml` file to use proper casing.

```xml
<ContainerHost>
 <ImageName>artisticcheese/iis:Version1</ImageName>
</ContainerHost>
```

To deploy changed application version has to be changed in 4 different files. Visual Studio allows to simplify it during deployment phase. <BR>
Right click on Application and choose "Publish". Make sure checkbox "Upgrade Application" is checked.
<IMG SRC="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/sf6.PNG">


