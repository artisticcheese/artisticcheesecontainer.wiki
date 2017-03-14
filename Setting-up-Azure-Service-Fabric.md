## Installing and configuration Azure Service Fabric
To install Service Fabric prepare 3 Windows Servers running Windows 2016. They can be standalone servers or Domain Joined. All examples below performed based no domain joined machines.
<OL>
<LI>Download and install Service Fabric standalone package<BR>
Link to detailed instructions is <a href="https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-cluster-creation-for-windows-server">here.</A> Download is <a href="http://go.microsoft.com/fwlink/?LinkId=730690">here.</a> Once downloaded ZIP package extract to c:\sf\. There will be series of JSON files in that folder named with 2 different naming patterns. One is Dev and another one is MultiMachine. Another one is by authentication which will be used for cluster administration which is of 3 different types ("Unsecure", "Windows", "X509") which respectively allow to administer your SF cluster with no authentication, with Windows authentication or X509 certificates.
<LI>Edit your cluster config </LI>
For testing/demo purposes we are going to use `Unsecure` cluster and `MultiMachine`. Open file called `ClusterConfig.Unsecure.MultiMachine.json` in c:\sf folder.<BR>
Edit entries in `nodes` array to replace `iPAddress` values with names of your 3 SF hosts like below.
```json
"nodes": [
      {
        "nodeName": "host1",
        "iPAddress": "containerhost1",
        "nodeTypeRef": "NodeType0",
        "faultDomain": "fd:/dc1/r0",
        "upgradeDomain": "UD0"
      },
      {
        "nodeName": "host2",
        "iPAddress": "containerhost2",
        "nodeTypeRef": "NodeType0",
        "faultDomain": "fd:/dc2/r0",
        "upgradeDomain": "UD1"
      },
      {
        "nodeName": "host3",
        "iPAddress": "containerhost3",
        "nodeTypeRef": "NodeType0",
        "faultDomain": "fd:/dc3/r0",
        "upgradeDomain": "UD2"
      }
    ]
```
There is multitude of other parameters which can be changed in cluster config as well with details available on SF docs page <A href="https://docs.microsoft.com/en-us/azure/service-fabric">SF docs</A>
<LI>Test and Create your cluster</LI>
Test if all prerequisites are met by running `TestConfiguration.ps1` script in C:\sf folder and pointing to your modified `ClusterConfig.Unsecure.MultiMachine.json`.<BR>
```powershell
PS C:\sf> .\TestConfiguration.ps1 -ClusterConfigFilePath .\ClusterConfig.Unsecure.MultiMachine.json
Trace folder already exists. Traces will be written to existing trace folder: C:\sf\DeploymentTraces
Running Best Practices Analyzer...
Best Practices Analyzer completed successfully.


LocalAdminPrivilege        : True
IsJsonValid                : True
IsCabValid                 : True
RequiredPortsOpen          : True
RemoteRegistryAvailable    : True
FirewallAvailable          : True
RpcCheckPassed             : True
NoConflictingInstallations : True
FabricInstallable          : True
DataDrivesAvailable        : True
Passed                     : True
``` 
<LI>Create your cluster based on your template</LI>
Execute `CreateServiceFabricCluster.ps1` pointing to your JSON config file.<BR>
```powershell
PS C:\sf> .\CreateServiceFabricCluster.ps1 -ClusterConfigFilePath .\ClusterConfig.Unsecure.MultiMachine.json -AcceptEUL

Creating Service Fabric Cluster...
If it's taking too long, please check in Task Manager details and see if Fabric.exe for each node is running. If not, p
ease look at: 1. traces in DeploymentTraces directory and 2. traces in FabricLogRoot configured in ClusterConfig.json.
Trace folder already exists. Traces will be written to existing trace folder: C:\sf\DeploymentTraces
Running Best Practices Analyzer...
Best Practices Analyzer completed successfully.
Creating Service Fabric Cluster...
Processing and validating cluster config.
Configuring nodes.
Default installation directory chosen based on system drive of machine 'containerhost1'.
Copying installer to all machines.
Configuring machine 'containerhost1'.
Configuring machine 'containerhost2'.
Configuring machine 'containerhost3'.
Machine containerhost2 configured.
Machine containerhost1 configured.
Machine containerhost3 configured.
Running Fabric service installation.
Successfully started FabricInstallerSvc on machine containerhost1
Successfully started FabricInstallerSvc on machine containerhost2
Successfully started FabricInstallerSvc on machine containerhost3
Successfully started FabricHostSvc on machine containerhost1
Successfully started FabricHostSvc on machine containerhost3
Successfully started FabricHostSvc on machine containerhost2
Your cluster is successfully created! You can connect and manage your cluster using Microsoft Azure Service Fabric Explorer or Powershell. To connect through Powershell, run 'Connect-ServiceFabricCluster [ClusterConnectionEndpoint]'.
```
<LI>Check your cluster operation</LI>
Service Fabric provides 2 ways of managing it. 
* REST API against default 1900 endpoint
* Web UI (by default running on 19080 port)
Open browser on any of you cluster hosts and navigate to http://localhost:19080 or you can do it from any machine external to cluster as well.<BR>
Your UI will look similar to below. If you expand Nodes node you will 3 hosts you setup.<BR>
<IMG SRC="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/Capture6.PNG">

<LI>Modify default location for docker images</LI>
By default docker daemon will put images on your C drive which might not what you want to have in production environment since this will fill up pretty quickly. If you want to move this location to different drive create file called `daemon.json` with following content to redirect images to be stored on E: drive.<BR>
```json
{  "graph": "e:\\images"}
```
