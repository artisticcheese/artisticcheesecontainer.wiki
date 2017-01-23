##Building production ready containers
Content below is pretty close to production ready content which will involve having real IIS content on server, create web application, configuring username/password for remote administration via IIS Manager etc.
In last article I have shown how to build custom image with some prerequisites for this container image. Image was called `artisticcheese\iis`. We are going to build an image on top of it with desired customization including content etc.
<OL>
<LI>Include content in image and configure application
`dockerfile` for this images is below
```dockerfile
#We are basing off not Microsoft but our own image built in last step
FROM artisticcheese/base
#Adding 2 scripts to image, contents of each will be shown below
ADD startup.ps1 ./startup.ps1
ADD iis.ps1 ./iisconfig.ps1
#Copying website content which is available at https://github.com/artisticcheese/artisticcheesecontainer/tree/master/content
COPY /content/ c:/inetpub/wwwroot/content/
#Creating website and application pool
RUN powershell.exe .\iisconfig.ps1
#Entry point is modified to perform some provisioning at startup (creating local administrator account)
ENTRYPOINT powershell.exe c:\startup.ps1; del c:\startup.ps1; C:\ServiceMonitor.exe w3svc
EXPOSE 80
```
