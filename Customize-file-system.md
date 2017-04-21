# Accessing file system within windows container

Windows containers (as containers in general) have immutable underlying file system, that is once you shutdown container all your changes will be lost. Next time new container is launched it will start from clean slate. If you do need statefullness for your application then you can preserve state on external file system (to running container). For example on container host itself. You can map directory on your container to directory on container host. Any and all changes made within container to that directory now will be preserved even if you restart container.<BR>
This can be quite usefull not only for preserving state but also for troubleshooting all sort of issues withing container. For example you can export event logs or configure Failed Requests Tracing in IIS to output logs in that folder and then use familiar UI tools external to running container to work with those logs.
To map file system withing container to container host you pass Bindings parameter during container launch which identifies both directory withing container which will be used for mapping and directory on container host where it will be mapped into. 
Example below maps `c:\logs\host` within running container to `e:\docker\content` on container host.

```powershell
Import-module docker
$config = [Docker.DotNet.Models.Config]::new()
($hostConfig.Binds = [System.Collections.Generic.List[string]]::New()).Add('e:\docker\content:c:\logs\host')
Run-ContainerImage -ImageIdOrName "microsoft/iis:latest" -Configuration $config -Detach -HostConfiguration $hostConfig -Name iis
```

Now login into new container and try to create text file within container in bound folder. 

```powershell
PS C:\Windows\system32> Enter-PSSession -ContainerId (Get-Container iis).ID -RunAsAdministrator

[7b4cc97983eb...]: PS C:\Users\ContainerAdministrator\Documents> "hi from container" | out-file C:\logs\host\hello.txt
```

If you go to container host and check content of the e:\docker\content folder you shall be seeing `hello.txt` with the message.

```powershell
PS C:\Windows\system32> get-content E:\docker\content\hello.txt
hi from container
```