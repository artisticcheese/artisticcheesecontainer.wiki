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
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]IIS] 
Continue with installation?
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]IIS] 
Prerequisite processing started...
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]IIS] 
Prerequisite processing succeeded.
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]IIS] 
Installation succeeded.
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]IIS] 
Successfully installed the feature Web-Mgmt-Service.
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  [[WindowsFeature]IIS]  in 
83.5260 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  [[WindowsFeature]IIS]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  [[WindowsFeature]HTTPWCF]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  [[WindowsFeature]HTTPWCF]
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]HTTPWCF] 
The operation 'Get-WindowsFeature' started: net-wcf-http-Activation45
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]HTTPWCF] 
The operation 'Get-WindowsFeature' succeeded: NET-WCF-HTTP-Activation45
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  [[WindowsFeature]HTTPWCF]  
in 0.5160 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  [[WindowsFeature]HTTPWCF]
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]HTTPWCF] 
Installation started...
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]HTTPWCF] 
Continue with installation?
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]HTTPWCF] 
Prerequisite processing started...
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]HTTPWCF] 
Prerequisite processing succeeded.
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]HTTPWCF] 
Installation succeeded.
VERBOSE: [783179DED0AB]:                            [[WindowsFeature]HTTPWCF] 
Successfully installed the feature net-wcf-http-Activation45.
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  [[WindowsFeature]HTTPWCF]  
in 36.4480 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  [[WindowsFeature]HTTPWCF]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  
[[WindowsFeature]Web-Http-Tracing]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  
[[WindowsFeature]Web-Http-Tracing]
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Http-Tracing] The operation 'Get-WindowsFeature' started: 
Web-Http-Tracing
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Http-Tracing] The operation 'Get-WindowsFeature' 
succeeded: Web-Http-Tracing
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  
[[WindowsFeature]Web-Http-Tracing]  in 0.3450 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  
[[WindowsFeature]Web-Http-Tracing]
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Http-Tracing] Installation started...
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Http-Tracing] Continue with installation?
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Http-Tracing] Prerequisite processing started...
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Http-Tracing] Prerequisite processing succeeded.
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Http-Tracing] Installation succeeded.
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Http-Tracing] Successfully installed the feature 
Web-Http-Tracing.
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  
[[WindowsFeature]Web-Http-Tracing]  in 12.2190 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  
[[WindowsFeature]Web-Http-Tracing]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  
[[WindowsFeature]Web-Request-Monitor]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  
[[WindowsFeature]Web-Request-Monitor]
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Request-Monitor] The operation 'Get-WindowsFeature' 
started: Web-Request-Monitor
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Request-Monitor] The operation 'Get-WindowsFeature' 
succeeded: Web-Request-Monitor
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  
[[WindowsFeature]Web-Request-Monitor]  in 0.4840 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  
[[WindowsFeature]Web-Request-Monitor]
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Request-Monitor] Installation started...
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Request-Monitor] Continue with installation?
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Request-Monitor] Prerequisite processing started...
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Request-Monitor] Prerequisite processing succeeded.
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Request-Monitor] Installation succeeded.
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]Web-Request-Monitor] Successfully installed the feature 
Web-Request-Monitor.
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  
[[WindowsFeature]Web-Request-Monitor]  in 12.4800 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  
[[WindowsFeature]Web-Request-Monitor]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  
[[Service]WebManagementService]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  
[[Service]WebManagementService]
VERBOSE: [783179DED0AB]:                            
[[Service]WebManagementService] Perform operation 'Query CimInstances' with 
following parameters, ''queryExpression' = SELECT * FROM Win32_Service WHERE 
Name='WMSVC','queryDialect' = WQL,'namespaceName' = root\cimv2'.
VERBOSE: [783179DED0AB]:                            
[[Service]WebManagementService] Operation 'Query CimInstances' complete.
VERBOSE: [783179DED0AB]:                            
[[Service]WebManagementService] Startup type for service 'WMSvc' is 'Manual'. 
It does not match 'Automatic'.
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  
[[Service]WebManagementService]  in 2.7580 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  
[[Service]WebManagementService]
VERBOSE: [783179DED0AB]:                            
[[Service]WebManagementService] Service 'WMSVC' already exists. Write 
properties such as Status, DisplayName, Description, Dependencies will be 
ignored for existing services.
VERBOSE: [783179DED0AB]:                            
[[Service]WebManagementService] Perform operation 'Query CimInstances' with 
following parameters, ''queryExpression' = SELECT * FROM Win32_Service WHERE 
Name='WMSVC','queryDialect' = WQL,'namespaceName' = root\cimv2'.
VERBOSE: [783179DED0AB]:                            
[[Service]WebManagementService] Operation 'Query CimInstances' complete.
VERBOSE: [783179DED0AB]:                            
[[Service]WebManagementService] Perform operation 'Invoke CimMethod' with 
following parameters, ''instance' = Win32_Service: Web Management Service (Name
 = "WMSvc"),'methodName' = Change,'namespaceName' = root/cimv2'.
VERBOSE: [783179DED0AB]:                            
[[Service]WebManagementService] Operation 'Invoke CimMethod' complete.
VERBOSE: [783179DED0AB]:                            
[[Service]WebManagementService] Service 'WMSVC' started.
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  
[[Service]WebManagementService]  in 0.9280 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  
[[Service]WebManagementService]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  
[[Registry]RemoteManagement]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  
[[Registry]RemoteManagement]
VERBOSE: [783179DED0AB]:                            
[[Registry]RemoteManagement] Registry key value 
'HKLM:\SOFTWARE\Microsoft\WebManagement\Server\EnableRemoteManagement' of type 
'Dword' does not contain data '1'
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  
[[Registry]RemoteManagement]  in 0.7220 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  
[[Registry]RemoteManagement]
VERBOSE: [783179DED0AB]:                            
[[Registry]RemoteManagement] (SET) Set registry key value 
'HKLM:\SOFTWARE\Microsoft\WebManagement\Server\EnableRemoteManagement' to '1' 
of type 'Dword'
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  
[[Registry]RemoteManagement]  in 0.0930 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  
[[Registry]RemoteManagement]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  
[[Script]NugetPackageProvider]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  
[[Script]NugetPackageProvider]
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  
[[Script]NugetPackageProvider]  in 9.7150 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  
[[Script]NugetPackageProvider]
VERBOSE: [783179DED0AB]:                            
[[Script]NugetPackageProvider] Performing the operation "Set-TargetResource" on
 target "Executing the SetScript with the user supplied credential".
VERBOSE: [783179DED0AB]:                            
[[Script]NugetPackageProvider] Using the provider 'Bootstrap' for searching 
packages.
VERBOSE: [783179DED0AB]:                            
[[Script]NugetPackageProvider] Finding the package 'Bootstrap::FindPackage' 
'NuGet','','2.8.5.201','''.
VERBOSE: [783179DED0AB]:                            
[[Script]NugetPackageProvider] Installing the package 
'https://oneget.org/nuget-2.8.5.208.package.swidtag'.
VERBOSE: [783179DED0AB]:                            
[[Script]NugetPackageProvider] Installed the package 'nuget' to 'C:\Program 
Files\PackageManagement\ProviderAssemblies\nuget\2.8.5.208\Microsoft.PackageMan
agement.NuGetProvider.dll'.
VERBOSE: [783179DED0AB]:                            
[[Script]NugetPackageProvider] Importing the package provider NuGet
VERBOSE: [783179DED0AB]:                            
[[Script]NugetPackageProvider] The provider 'NuGet' has already been imported. 
Trying to import it again.
VERBOSE: [783179DED0AB]:                            
[[Script]NugetPackageProvider] Loading an assembly 'C:\Program 
Files\PackageManagement\ProviderAssemblies\nuget\2.8.5.208\Microsoft.PackageMan
agement.NuGetProvider.dll'.
VERBOSE: [783179DED0AB]:                            
[[Script]NugetPackageProvider] Imported provider 'C:\Program 
Files\PackageManagement\ProviderAssemblies\nuget\2.8.5.208\Microsoft.PackageMan
agement.NuGetProvider.dll' .
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  
[[Script]NugetPackageProvider]  in 12.5050 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  
[[Script]NugetPackageProvider]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  
[[Script]ChocolateyPackageProvider]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  
[[Script]ChocolateyPackageProvider]
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  
[[Script]ChocolateyPackageProvider]  in 2.8120 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  
[[Script]ChocolateyPackageProvider]
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Performing the operation 
"Set-TargetResource" on target "Executing the SetScript with the user supplied 
credential".
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] No match was found for the specified search
 criteria and provider name 'Chocolatey'. Try 'Get-PackageProvider 
-ListAvailable' to see if the provider exists on the system.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Finding the package 
'Bootstrap::FindPackage' 'Chocolatey','','0.0.0.1','''.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Installing the package 
'https://oneget.org/ChocolateyPrototype-2.8.5.130.package.swidtag'.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Installed the package 'chocolatey' to 
'C:\Program 
Files\PackageManagement\ProviderAssemblies\chocolatey\2.8.5.130\ChocolateyProto
type.exe'.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Skipping previously processed assembly: 
C:\Program 
Files\WindowsPowerShell\Modules\PackageManagement\1.0.0.1\Microsoft.PackageMana
gement.MetaProvider.PowerShell.dll.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Skipping previously processed assembly: 
C:\Program 
Files\WindowsPowerShell\Modules\PackageManagement\1.0.0.1\Microsoft.PackageMana
gement.ArchiverProviders.dll.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Skipping previously processed assembly: 
C:\Program 
Files\WindowsPowerShell\Modules\PackageManagement\1.0.0.1\Microsoft.PackageMana
gement.CoreProviders.dll.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Skipping previously processed assembly: 
C:\Program 
Files\WindowsPowerShell\Modules\PackageManagement\1.0.0.1\Microsoft.PackageMana
gement.MsuProvider.dll.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Skipping previously processed assembly: 
C:\Program 
Files\WindowsPowerShell\Modules\PackageManagement\1.0.0.1\Microsoft.PackageMana
gement.MsiProvider.dll.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Skipping previously processed assembly: 
C:\Program 
Files\PackageManagement\ProviderAssemblies\nuget\2.8.5.208\Microsoft.PackageMan
agement.NuGetProvider.dll.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Skipping previously processed assembly: 
C:\Program 
Files\PackageManagement\ProviderAssemblies\chocolatey\2.8.5.130\ChocolateyProto
type.exe.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Saving Chocolatey Config 
C:\Chocolatey\chocolateyinstall\Chocolatey.config
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] CreateFolder Success 
C:\Chocolatey\chocolateyinstall
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Overwriting package source 'chocolatey'.
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Storing package source chocolatey
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] Saving Chocolatey Config 
C:\Chocolatey\chocolateyinstall\Chocolatey.config
VERBOSE: [783179DED0AB]:                            
[[Script]ChocolateyPackageProvider] CreateFolder -- Already Exists 
C:\Chocolatey\chocolateyinstall
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  
[[Script]ChocolateyPackageProvider]  in 5.6950 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  
[[Script]ChocolateyPackageProvider]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  
[[Script]xWebAdministration]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  
[[Script]xWebAdministration]
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  
[[Script]xWebAdministration]  in 0.0470 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  
[[Script]xWebAdministration]
VERBOSE: [783179DED0AB]:                            
[[Script]xWebAdministration] Performing the operation "Set-TargetResource" on 
target "Executing the SetScript with the user supplied credential".
VERBOSE: [783179DED0AB]: LCM:  [ End    Set      ]  
[[Script]xWebAdministration]  in 14.0740 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ End    Resource ]  
[[Script]xWebAdministration]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Resource ]  
[[WindowsFeature]WindowsDefenderFeatures]
VERBOSE: [783179DED0AB]: LCM:  [ Start  Test     ]  
[[WindowsFeature]WindowsDefenderFeatures]
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]WindowsDefenderFeatures] The operation 'Get-WindowsFeature' 
started: Windows-Defender-Features
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]WindowsDefenderFeatures] The operation 'Get-WindowsFeature' 
succeeded: Windows-Defender-Features
VERBOSE: [783179DED0AB]: LCM:  [ End    Test     ]  
[[WindowsFeature]WindowsDefenderFeatures]  in 0.5620 seconds.
VERBOSE: [783179DED0AB]: LCM:  [ Start  Set      ]  
[[WindowsFeature]WindowsDefenderFeatures]
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]WindowsDefenderFeatures] Uninstallation started...
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]WindowsDefenderFeatures] Continue with removal?
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]WindowsDefenderFeatures] Prerequisite processing started...
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]WindowsDefenderFeatures] Prerequisite processing succeeded.
WARNING: [783179DED0AB]:                            
[[WindowsFeature]WindowsDefenderFeatures] You must restart this server to 
finish the removal process.
VERBOSE: [783179DED0AB]:                            
[[WindowsFeature]WindowsDefenderFeatures] Uninstallation succeeded.
VERBOSE: [783179DED0AB]:                            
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
PS C:\Users\gsuvalia> Enter-PSSession -ContainerId (Get-container iis).ID -RunAsAdministrator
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