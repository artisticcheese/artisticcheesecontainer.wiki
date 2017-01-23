##Building production ready containers
Content below is pretty close to production ready content which will involve having real IIS content on server, create web application, configuring username/password for remote administration via IIS Manager etc.
In last article I have shown how to build custom image with some prerequisites for this container image. Image was called `artisticcheese\iis`. We are going to build an image on top of it with desired customization including content etc.
<OL>
<LI>Include content in image and configure application
`dockerfile` for this images is below
```dockefile
#We are basing off not Microsoft but our own image built in last step
FROM artisticcheese/base
#Adding 2 scripts to image, contents of each will be shown below
ADD startup.ps1 ./startup.ps1
ADD iis.ps1 ./iisconfig.ps1
#Copying website content which is available at 
COPY /content/ c:/inetpub/wwwroot/content/
RUN powershell.exe .\iisconfig.ps1
ENTRYPOINT powershell.exe c:\startup.ps1; del c:\startup.ps1; C:\ServiceMonitor.exe w3svc
EXPOSE 80
```
