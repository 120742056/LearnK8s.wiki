### 配置：
* 106.55.93.23 Master 2核4g VM_16_13_centos
* 42.194.178.30 Work 2核4g VM_16_5_centos
* 134.175.47.203 Test 1核2g 
### [k8s自动部署](https://github.com/easzlab/kubeasz/blob/master/docs/setup/quickStart.md)
### 修改yum源为阿里源
```
# 下载wget工具
yum install -y wget
# 进入yum源配置文件所在文件夹
cd /etc/yum.repos.d/
# 备份本地yum源
mv CentOS-Base.repo CentOS-Base.repo_bak
# 获取国内yum源（阿里、163二选一）

wget -O CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
# wget -O CentOS-Base.repo http://mirrors.163.com/.help/CentOS7-Base-163.repo

# 清理yum缓存 
yum clean all
# 重建缓存 
yum makecache 
# 升级Linux系统
yum -y update 

```
### 安装Docker
#### 使用官方安装脚本，安装命令如下：
```
curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
```
#### 也可以使用国内 daocloud 一键安装命令：
```
curl -sSL https://get.daocloud.io/docker | sh
```
#### 手动安装
```
yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
yum install -y yum-utils device-mapper-persistent-data lvm2
yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```
### 安装K8s
#### 修改镜像源为阿里源
```
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=http://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=http://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg http://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
exclude=kube*
EOF

```
#### 下载并启动
```
yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
```
```
systemctl enable kubelet && systemctl start kubelet
```
#### 修改网络配置
```
cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system
```
### 修改host配置
```
vi /etc/hostname //修改为k8s-master或k8s-worker
```
```
vi /etc/hosts //将本机ip指向hostname，并添加k8s-maser指向和k8s-worker指向（xxx.xxx.xxx.xxx k8s-master xxx.xxx.xxx.xxx k8s-worker）
```
```
[root@k8s-worker ~]# ping k8s-master //ping通，配置成功
[root@k8s-master ~]# ping k8s-worker
```
#### 例：
```
127.0.0.1 localhost.localdomain localhost
127.0.0.1 localhost4.localdomain4 localhost4

::1 localhost.localdomain localhost
::1 localhost6.localdomain6 localhost6

172.16.16.5 master
172.16.16.13 worker
```
### 初始化Master
#### 生成初始化文件
```
kubeadm config print init-defaults > kubeadm-init.yaml
```
#### 修改
```
vi kubeadm-init.yaml 
```
* ###### 将advertiseAddress: 1.2.3.4修改为本机地址
* ###### 将imageRepository: k8s.gcr.io修改为imageRepository: registry.cn-hangzhou.aliyuncs.com/google_containers
#### 初始化
```
kubeadm init --config=kubeadm-config.yaml
```
```
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 172.16.16.5:6443 --token abcdef.0123456789abcdef \
    --discovery-token-ca-cert-hash sha256:36d26634c34a597784ce69b20f2ae9ed15a960e1db46e53465de0bf9aa494895 
```
### work节点加入集群
```
#使用初始化生成的命令
kubeadm join 172.16.16.5:6443 --token abcdef.0123456789abcdef \
    --discovery-token-ca-cert-hash sha256:36d26634c34a597784ce69b20f2ae9ed15a960e1db46e53465de0bf9aa494895 
```
```
#查看已有节点
kubectl get nodes
```
![test](https://i.loli.net/2020/06/28/MF8wqoSRj3QGTAZ.jpg)

### 可能出现的错误：
* ###### failed to pull image "registry.cn-hangzhou.aliyuncs.com/google_containers/kube-apiserver:v1.18.0": output: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
```
systemctl start docker
```
### 重新初始化k8s
#### 删除文件
```
rm -rf /etc/kubernetes/*

rm -rf ~/.kube/*

rm -rf /var/lib/etcd/*
```
#### 重置节点
```
kubeadm reset
```