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

## use pause:3.6 instead of 1.4.1