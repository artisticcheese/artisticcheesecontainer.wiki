#Customizing container network
Default container network is automatically created during docker installation in 172.16.0.0/12 network. You can inspect your specific subnet selected by execution `Get-ContainerNetwork` cmdlet.

```powershell
PS D:\docker> get-containernetwork

Name    Id                                   Subnets           Mode        SourceMac DNSServers DNSSuffix
----    --                                   -------           ----        --------- ---------- ---------
nat     b1984dce-9382-4f48-8762-186f495ccdb9 {172.22.208.0/20} NAT
```

If you don't specify which network you would like your new containers to be launched on then they will be launched on `nat` network.

