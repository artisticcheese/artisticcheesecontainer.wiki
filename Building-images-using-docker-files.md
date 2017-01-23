`Dockerfile` files are set of instructions which you pass to docker engine to inform it how to build your image.<BR>
`Dockerfile` reference is available here (<https://docs.docker.com/engine/reference/builder/>)<BR>
For the purpouse of demonstration and learning I will be building an image called `artisticcheese/base` using `dockerfile`. My base image will consist of series of steps for preparation for the image which I will use later any other images I will deploying.
My `dockerfile` is below.
First list informs that my `base` image is `microsoft\iis` which is vaniall IIS install Microsoft provides as starting image from docker hub.
Second line informs that I want to copy file from folder where my `dockerfile` is located into new image
Third like 
```Dockerfile
# This my base image that is vanilla IIS install provided by Microsoft from docker hub.
FROM microsoft/iis
# File from dockerfile folder which I authored and which will be copied into the container upon start
ADD server_config.ps1 ./serverconfig.ps1
# This is instruction to docker engine what needs to be done
RUN powershell.exe .\serverconfig.ps1; 
```

My `serverconfig.ps1` file is DSC instructions what I want docker engine to do.<BR>
This script installs additional features to container which will allow remote administration of container via IIS Manager as well as ability to use OneGet to pull images from Chocolatey for some DSC resources which are missing later (specifically for WebAdministration). 

```powershell
Configuration BasicIIS
{
   Import-DscResource -ModuleName 'PSDesiredStateConfiguration' 
   node localhost {
         WindowsFeature IIS
        {
            Ensure = "Present"
            Name = "Web-Mgmt-Service"
        }
        WindowsFeature HTTPWCF
        {
            Ensure = "Present"
            Name = "net-wcf-http-Activation45"
        } 
         WindowsFeature Web-Http-Tracing
        {
            Ensure = "Present"
            Name = "Web-Http-Tracing"
        } 
         WindowsFeature Web-Request-Monitor
        {
            Ensure = "Present"
            Name = "Web-Request-Monitor"
        } 
        Service WebManagementService
        {    
            Name = "WMSVC"
            StartupType = "Automatic"
            State = "Running"
            DependsOn = "[WindowsFeature]IIS"
        }
        Registry RemoteManagement
        {
            Key = "HKLM:\SOFTWARE\Microsoft\WebManagement\Server"
            ValueName =  "EnableRemoteManagement"
            ValueData = 1
            ValueType = "Dword"
            DependsOn = "[WindowsFeature]IIS"
        }
        Script NugetPackageProvider   
        {
            SetScript = {Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force}
            TestScript =  {if ((Get-PackageProvider -listavailable -name nuget -erroraction SilentlyContinue).Count -eq 0) {return $false} else {return $true}}
            GetScript = {@{Result = "true"}}       
        }
        Script ChocolateyPackageProvider   
        {
            SetScript = {Register-PackageSource -Name chocolatey -ProviderName Chocolatey -Location http://chocolatey.org/api/v2/ -force}
            TestScript =  {if ((Get-PackageProvider -listavailable -name Chocolatey -erroraction SilentlyContinue).Count -eq 0) {return $false} else {return $true}}
            GetScript = {@{Result = "true"}}       
        }
        Script xWebAdministration
        { 
            SetScript = {Install-Module xWebAdministration}
            TestScript =  {if ((get-module xwebadminstration -ListAvailable).Count -eq 0){return $false}else {return $true}}
            GetScript = {@{Result = "true"}}
            DependsOn = "[Script]NugetPackageProvider"
        }
        WindowsFeature WindowsDefenderFeatures
        {
            Ensure = "Absent"
            Name = "Windows-Defender-Features"
            IncludeAllSubFeature = $true
        }
        File IISLogFolder
        {
            Type = 'Directory'
            DestinationPath = 'c:\logs'
            Ensure = 'Present'
        }

    }
}
BasicIIS -OutputPath .\BasicIIS
Start-DscConfiguration -Wait -Verbose -Path .\BasicIIS -Force
```
Save both `dockerfile` and `server_config.ps1` into the same folder and try to build the image. 

```powershell
new-containerImage -Path D:\docker\baseimage -Repository artisticcheese/base -Tag "latest" -Isolation HyperV -ErrorAction Stop -Verbose
```

Your output will be similar to below. 






