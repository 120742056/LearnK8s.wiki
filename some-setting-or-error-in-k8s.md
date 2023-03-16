## image error when update k8s from v1.20 to v1.21:

```
docker pull registry.aliyuncs.com/google_containers/coredns:1.8.0
docker tag registry.aliyuncs.com/google_containers/coredns:1.8.0 registry.aliyuncs.com/google_containers/coredns:v1.8.0
```
_pull the image coredns by yourself,and tag the image  registry.aliyuncs.com/google_containers/coredns:1.8.0 to the image tag show in update error info_

## change the range of NodePort
_edit the file kube-apiserver.yaml,and add:_
```
  namespace: kube-system
spec:
  containers:
  - command:
    - kube-apiserver
    - --advertise-address=172.17.216.80
    - --allow-privileged=true
    - --authorization-mode=Node,RBAC
    - --client-ca-file=/etc/kubernetes/pki/ca.crt
    - --enable-admission-plugins=NodeRestriction
    - --enable-bootstrap-token-auth=true
    - --etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt
    - --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt
    - --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key
    - --etcd-servers=https://127.0.0.1:2379
    - --insecure-port=0
    - --kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt
    - --kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key
    - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
    - --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.crt
    - --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client.key
    - --requestheader-allowed-names=front-proxy-client
    - --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt
    - --requestheader-extra-headers-prefix=X-Remote-Extra-
    - --requestheader-group-headers=X-Remote-Group
    - --requestheader-username-headers=X-Remote-User
    - --secure-port=6443
    - --service-account-key-file=/etc/kubernetes/pki/sa.pub
    - --service-cluster-ip-range=10.96.0.0/12

    - --service-node-port-range=20000-22767

    - --tls-cert-file=/etc/kubernetes/pki/apiserver.crt
    - --tls-private-key-file=/etc/kubernetes/pki/apiserver.key
    image: registry.cn-hangzhou.aliyuncs.com/google_containers/kube-apiserver:v1.16.0
```
_you can find the file by 'find / -name kube-apiserver.yaml',then restart the apiserver:_
```
export apiserver_pods=$(kubectl get pods --selector=component=kube-apiserver -n kube-system --output=jsonpath={.items..metadata.name})
kubectl delete pod $apiserver_pods -n kube-system
```
## error in kubernetes-dashboard:
_1.cant create by recommended.yaml_
```
change the api version from v1beta1 to v1
```
_2 no cpu and mem in kubernetes-dashboard_
_check the Metrics:_
```
kubectl top pods
```
## cant ping to ClusterIp or ServiceName
_1.kubectl get cm kube-proxy -n kube-system -o yaml_
```
...
iptables:
  masqueradeAll: false
  masqueradeBit: 14
  minSyncPeriod: 0s
  syncPeriod: 30s
ipvs:
  excludeCIDRs: null
  minSyncPeriod: 0s
  scheduler: ""
  syncPeriod: 30s
kind: KubeProxyConfiguration
metricsBindAddress: 127.0.0.1:10249
mode: ""
...

```
_2 kubectl edit cm kube-proxy -n kube-system_
_(change mode to ipvs)_
```
...
iptables:
  masqueradeAll: false
  masqueradeBit: 14
  minSyncPeriod: 0s
  syncPeriod: 30s
ipvs:
  excludeCIDRs: null
  minSyncPeriod: 0s
  scheduler: ""
  syncPeriod: 30s
kind: KubeProxyConfiguration
metricsBindAddress: 127.0.0.1:10249
mode: "ipvs"
...
```
_3 set ipvs_
```
cat > /etc/sysconfig/modules/ipvs.modules <<EOF
 #!/bin/bash 
 modprobe -- ip_vs 
 modprobe -- ip_vs_rr 
 modprobe -- ip_vs_wrr 
 modprobe -- ip_vs_sh 
 modprobe -- nf_conntrack_ipv4 
EOF
sudo chmod 755 /etc/sysconfig/modules/ipvs.modules && bash /etc/sysconfig/modules/ipvs.modules && lsmod | grep -e ip_vs -e nf_conntrack_ipv4

```
_3 restart kube-proxy_
```
kubectl get pod -n kube-system | grep kube-proxy |awk '{system("kubectl delete pod "$1" -n kube-system")}'
```

### check-etcd checking that the etcd cluster is healthy fail
```
for node_name in `kubectl get nodes|grep Ready|awk '{print $1}'`; 
do
echo $node_name;
ssh root@$node_name "cat $KUBECONFIG">ck
diff $KUBECONFIG ck
done
```

#### tcdserver: mvcc: database space exceeded

前置命令
```
export ETCDCTL_API=3

alias etcdctl='etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key'
```
查看状态（默认存储2G)
```
etcdctl alarm list
etcdctl --write-out=table endpoint status
```
恢复
```
etcdctl --endpoints="https://127.0.0.1:2379/"  --cert="/etc/kubernetes/pki/etcd/server.crt"  --key="/etc/kubernetes/pki/etcd/server.key"  --cacert="/etc/kubernetes/pki/etcd/ca.crt"   snapshot restore ./backups/etcd-snapshot-2022-12-17_00\:00\:02_CST.db
```

### etcd无法启动

主节点删除，etcd未删除

https://blog.csdn.net/xgw1010/article/details/115086051

k8s etcd存储不足解决

官方文档，该命令可能超时：
https://etcd.io/docs/v3.4/op-guide/maintenance/#space-quota

增加超时参数
https://github.com/kubernetes/kops/issues/4005

etcd 恢复流程

https://www.cnblogs.com/framework-bk/articles/16563066.html


### etcd 恢复流程（自测可用）

1.移动manifests文件夹（避免apiserver重新启动）

```
cd /etc/kubernetes/
mv manifests manifests.bak
```
关闭etcd和apiserver容器
```
docker ps|grep etcd
docker ps|grep apiserver
docker stop xxx
```
查看etcd和apiserver都关闭
```
docker ps|grep k8s_
```
通过备份还原etcd
```
cd /var/lib/etcd/
etcdctl snapshot restore ./../etcd.bak/backups/etcd-snapshot-2022-12-15_18\:00\:02_CST.db
```
将manifests.bak恢复为manifests，重启kubelet
```
mv manifests.bak manifests
service kubelet restart

driver name rook-ceph.rbd.csi.ceph.com not found in the list of registered CSI drivers
https://www.cnblogs.com/lswweb/p/13860186.html
