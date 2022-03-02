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

### gMSA Test-ADServiceAccount错误
```
PS C:\Users\Administrator> Test-ADServiceAccount TestApp
False
警告: 对托管服务帐户 TestApp 的测试失败。如果为独立托管服务帐户，则将该帐户链接到 Active Directory
中的另一计算机对象。如果为组托管服务帐户，则此计算机没有权限使用组 MSA 或者此计算机不支持 gMSA 所需的所有 Kerberos 加密类型。查看 MSA
 操作日志了解详细信息。
PS C:\Users\Administrator> Set-ADServiceAccount TestApp -PrincipalsAllowedToRetrieveManagedPassword "$env:computername$"
PS C:\Users\Administrator> Test-ADServiceAccount TestApp
True
```

### Unable to connect to the server: dial tcp [::1]:8080: connectex: No connection could be made because the target machine actively refused it.
```
echo $KUBECONFIG
```