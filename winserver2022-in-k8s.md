## close the firewall
```
Set-NetFirewallProfile -Profile Private -Enabled False
Set-NetFirewallProfile -Profile Public -Enabled False
Get-NetFirewallProfile
```
## enable the remote 
```
$remoteusercredentials = Get-Credential
```

## image version
use pause:3.6 instead of 1.4.1

change the version of flannel

change the version of kube-proxy

recommand:https://github.com/kubernetes-sigs/sig-windows-tools/pull/205