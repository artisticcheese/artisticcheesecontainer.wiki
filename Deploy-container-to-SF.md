## Deploy container to SF
To deploy your container to SF cluster right click on your Application and choose "Publish". Connection endpoint shall be already populated with IP address and port number of one of your cluster hosts. Verify that green checkbox is next to endpoint and click "Publish". Any errors will be reported in Output tab<BR>
<IMG SRC="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/SF3.PNG"><BR>
Open SF cluster administrator on http://localhost:19090 navigate to Applications node. You shall see application "Application2Type" in my case listed. Keep expanding nodes untill you see instance of your application running represented by GUID along with which hosts this instance is being run on (all 3 hosts in our case since -1 was used as instance count).<BR>
<IMG SRC="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/sf4.PNG">
You can monitor SF deployment progress by watching status attribute for each of the hosts in cluster. While container binaries are being downloaded it will read as "In build"
<IMG SRC="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/sf5.PNG"><BR>
Once it's done all your hosts shall read as "Ready" state.
<IMG src="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/sf8.PNG"><BR>
Current configuration file calls for random port to be assigned for mapping container's port 80 on a SF host. To find which port was chosen navigate to details of any host to find port which was chosen for your endpoint. In my case it was 20001.<BR>
<IMG SRC="https://raw.githubusercontent.com/artisticcheese/artisticcheesecontainer/master/docs/images/sf9.PNG"><BR>
You can test functionality of your webapp by issuing web request to all 3 hosts to verify it's working on all nodes.
```powershell
PS C:\> 1..3 | ForEach-Object {$b= "containerhost$_";Invoke-webrequest "http://$($b):20001/pi/service.svc/pi/40" | select @{N="Computer";Expression={$b}}, Content}

Content                                    
-------                                    
"31415926535897932384626433832795028841971"
"31415926535897932384626433832795028841971"
"31415926535897932384626433832795028841971"
```


