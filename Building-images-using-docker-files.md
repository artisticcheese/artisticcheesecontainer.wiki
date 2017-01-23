`Dockerfile` files are set of instructions which you pass to docker engine to inform it how to build your image.<BR>
`Dockerfile` reference is available here (<https://docs.docker.com/engine/reference/builder/>)<BR>
For the purpouse of demonstration and learning I will be building an image called `artisticcheese/base` using `dockerfile`. My base image will consist of series of steps for preparation for the image which I will use later any other images I will deploying.<BR>
`dockerfile`
```Dockerfile
# This my base image that is vanilla IIS install provided by Microsoft from docker hub.
FROM microsoft/iis
# File from dockerfile folder which I authored and which will be copied into the container upon start
ADD server_config.ps1 ./serverconfig.ps1
# This is instruction to docker engine what needs to be done
RUN powershell.exe .\serverconfig.ps1; 
```

My `serverconfig.ps1` file is DSC instructions what I want docker engine to do.<BR>
This script installs additional features to container which will allow remote administration of container via IIS Manager as well as ability to use OneGet to pull images from Chocolatey for some DSC resources which are missing later (specifically for WebAdministration). <BR>
`serverconfig.ps1`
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

```
VERBOSE: Archiving the contents of D:\docker\baseimage
Step 1/3 : FROM microsoft/iis
 ---> 7d4c79e586fd
Step 2/3 : ADD server_config.ps1 ./serverconfig.ps1
 ---> 76e1dcf980c4
Removing intermediate container 3392c5fc49a5
Step 3/3 : RUN powershell.exe .\serverconfig.ps1;
 ---> Running in bed363471427


    Directory: C:\BasicIIS


Mode                LastWriteTime         Length Name                          
----                -------------         ------ ----                          
-a----        1/23/2017  11:35 AM          10596 localhost.mof                 
VERBOSE: Perform operation 'Invoke CimMethod' with following parameters, 
''methodName' = SendConfigurationApply,'className' = 
MSFT_DSCLocalConfigurationManager,'namespaceName' = 
root/Microsoft/Windows/DesiredStateConfiguration'.
VERBOSE: An LCM method call arrived from computer 783179DED0AB with user sid 
S-1-5-93-2-1.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  [[WindowsFeature]IIS]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  [[WindowsFeature]IIS]
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]IIS] The operation 'Get-WindowsFeature' started: Web-Mgmt-Service
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]IIS] The operation 'Get-WindowsFeature' succeeded: Web-Mgmt-Service
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  [[WindowsFeature]IIS]  in 2.2820 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  [[WindowsFeature]IIS]
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]IIS] 
Installation started...
...
...
...

[[WindowsFeature]WindowsDefenderFeatures] Successfully uninstalled the feature 
Windows-Defender-Features.
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]WindowsDefenderFeatures] The Target machine needs to be 
restarted.
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  
[[WindowsFeature]WindowsDefenderFeatures]  in 12.5180 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  
[[WindowsFeature]WindowsDefenderFeatures]
VERBOSE: [783179DED0AB]:                            [] A reboot is required to 
progress further. Please reboot the system.
WARNING: [783179DED0AB]:                            [] A reboot is required to 
progress further. Please reboot the system.
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]    in  214.3310 seconds.
VERBOSE: Operation 'Invoke CimMethod' complete.
VERBOSE: Time taken for configuration job to complete is 215.056 seconds


 ---> 2bf963f532ec
Removing intermediate container bed363471427
Successfully built 2bf963f532ec

RepoTags                                 ID                   Created                        Size(MB)            
--------                                 --                   -------                        --------            
artisticcheese/base:latest               sha256:2bf963f532... 1/23/2017 5:40:09 PM           9,662.00  

```

You can start your new image now and examine contents of the image 
Run image
`Run-ContainerImage -ImageIdOrName "artisticcheese/base:latest" -Detach -Name iis`

See results of building new image, that is presense of Features you asked for in DSC file as well as Chocolatey as package provider
```powershell
PS C:\Users\admin> Enter-PSSession -ContainerId (Get-container iis).ID -RunAsAdministrator
[a247d83ba996...]: PS C:\Users\ContainerAdministrator\Documents> get-windowsfeature "Web-Http-Tracing"

Display Name                                            Name                       Install State
------------                                            ----                       -------------
            [X] Tracing                                 Web-Http-Tracing               Installed


[a247d83ba996...]: PS C:\Users\ContainerAdministrator\Documents> get-packageprovider

Name                     Version          DynamicOptions
----                     -------          --------------
Chocolatey               2.8.5.130        SkipDependencies, ContinueOnFailure, ExcludeVersion, ForceX86, PackageSaveMode, FilterOnTag, Contains, AllowPrereleaseVersions, ConfigFile, SkipValidate
msi                      3.0.0.0          AdditionalArguments
msu                      3.0.0.0
NuGet                    2.8.5.208        Destination, ExcludeVersion, Scope, SkipDependencies, Headers, FilterOnTag, Contains, AllowPrereleaseVersions, ConfigFile, SkipValidate
PowerShellGet            1.0.0.1          PackageManagementProvider, Type, Scope, AllowClobber, SkipPublisherCheck, InstallUpdate, NoPathUpdate, Filter, Tag, Includes, DscResource, RoleCapability, Command, Pub... Programs                 3.0.0.0          IncludeWindowsInstaller, IncludeSystemComponent
```

You can examine how your actions changed the size of resulting image by executing `docker history artisticcheese/base`. This command shows what layers your image is comprised of and how much each additional action added to overall image size. As you can see those DSC runs only added about 200 Kb to overall image size.

```
PS C:\Users\admin> docker history artisticcheese/base
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
2bf963f532ec        47 minutes ago      cmd /S /C powershell.exe .\serverconfig.ps1;    41 kB
76e1dcf980c4        53 minutes ago      cmd /S /C #(nop) ADD file:a52b365c0cea950c...   177 kB
7d4c79e586fd        11 days ago         cmd /S /C #(nop)  ENTRYPOINT ["C:\\Service...   280 MB
<missing>           11 days ago         cmd /S /C #(nop) ADD file:d1c2ff374479851d...   1.88 GB
<missing>           11 days ago         cmd /S /C powershell -Command Add-WindowsF...   7.68 GB
```