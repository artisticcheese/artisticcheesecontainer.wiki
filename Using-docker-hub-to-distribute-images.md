#Using docker hub to distribute your images
Docker hub provides ability to host your images for free (1 repository) both private and public. In fact if you try to pull `artisticcheese\iis` image you will pull it from my public repository on docker hub.<BR>
Steps to deploy your images to docker hub<BR>
<OL>
<LI>Create docker hub account at <a href="http://hub.docker.com">http://hub.docker.com</A>
<LI>Configure your dev workstation with username/password for image push
* Create environment variables with username/password for docker hub account
```powershell
$env:DockerPassword = "mypassword"
$env:DockerUsername = "hubpassword"
```
* Assign one of your images `latest` tag. 
This will default image which will be downloaded if no tag is specified by client. In our case Version2 shall marked as "latest" since it's final version of the app.
```powershell
get-containerimage -ImageIdOrName artisticcheese/iis:Version2 | Add-ContainerImageTag -Tag latest -Repository artisticcheese/iis
```
<LI>Upload your image to docker hub
Code to upload image is below 
```powershell
$config = [Docker.DotNet.Models.AuthConfig]::new()
$config.Username =$env:DockerUsername
$config.Password = $env:DockerPassword
Submit-ContainerImage -ImageIdOrName artisticcheese/iis:latest -Authorization $config 
```
Upload shall be pretty quick since your base image `artisticcheese\base` and base of the base image `microsoft/iis` were not changed and hence will not be reuploaded.
<LI>Verify that your image is available publicly
https://hub.docker.com/r/artisticcheese/iis/tags/
<IMG SRC="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/Capture4.PNG">

