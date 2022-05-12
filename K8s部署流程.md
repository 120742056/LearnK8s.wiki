### 配置：

* 106.55.93.23  2核4g VM_16_13_centos 作为搭建worker的机器
* 42.194.178.30  2核4g VM_16_5_centos 作为搭建Master的机器
* 134.175.47.203  1核2g  VM_0_4_centos 作为搭建Dashboard的机器
## 前期准备
1. ###### 修改host配置（master节点和worker节点执行本部分操作）
```
hostnamectl set-hostname master #worker节点改为worker
cat >> /etc/hosts << EOF
172.16.16.5 master
172.16.16.13 worker
EOF
```

```
# 例：
127.0.0.1 localhost.localdomain localhost
127.0.0.1 localhost4.localdomain4 localhost4

::1 localhost.localdomain localhost
::1 localhost6.localdomain6 localhost6

172.16.16.5 master
172.16.16.13 worker
```
2. ###### 修改yum源为阿里源（master节点和worker节点执行本部分操作）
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
```
# ubuntu
# 备份配置文件
cp /etc/apt/sources.list /etc/apt/sources.list.bat
# 获取版本代号
lsb=$(lsb_release -c| awk '{print $2}')
# 修改配置文件
cat>/etc/apt/sources.list<<EOF
deb http://mirrors.aliyun.com/ubuntu/ $lsb main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ $lsb main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ $lsb-security main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ $lsb-security main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ $lsb-updates main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ $lsb-updates main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ $lsb-backports main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ $lsb-backports main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ $lsb-proposed main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ $lsb-proposed main restricted universe multiverse
EOF

# 更新软件列表
sudo apt-get update

# 更新软件包

sudo apt-get upgrade
```
3. ###### 禁用swap（master节点和worker节点执行本部分操作）
```
swapoff -a
sed -i.bak '/swap/s/^/#/' /etc/fstab
```
4. ###### 内核参数修改（master节点和worker节点执行本部分操作）
```
# 新增br_netfilter模块，本文k8s网络使用flannel，该网络需要设置内核参数bridge-nf-call-iptables=1，修改这个参数需要系统有br_netfilter模块。
cat > /etc/rc.sysinit << EOF
#!/bin/bash
for file in /etc/sysconfig/modules/*.modules ; do
[ -x $file ] && $file
done
EOF

cat > /etc/sysconfig/modules/br_netfilter.modules << EOF
modprobe br_netfilter
EOF

chmod 755 /etc/sysconfig/modules/br_netfilter.modules

# 查看br_netfilter状态
modprobe br_netfilter
lsmod |grep br_netfilter

```
```
cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

sysctl -p /etc/sysctl.d/k8s.conf
```

5. ###### 修改k8s镜像源（master节点和worker节点执行本部分操作）
```
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
enabled=1
gpgcheck=0
repo_gpgcheck=0
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF
```
```
#更新缓存
yum clean all && yum -y makecache
```
6. ###### 免密登录（master节点执行本部分操作）
```
# master机器
ssh-keygen -t rsa
ssh-copy-id -i /root/.ssh/id_rsa.pub root@172.16.16.13 
```
```
# 测试
ssh worker
```
## 各组件安装
### 安装Docker （master节点和worker节点执行本部分操作）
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
yum install docker-ce-18.09.9 docker-ce-cli-18.09.9 containerd.io -y
yum -y install bash-completion
source /etc/profile.d/bash_completion.sh
tee /etc/docker/daemon.json <<-'EOF'
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "registry-mirrors": ["https://m9r2r2uj.mirror.aliyuncs.com"]
}
EOF
systemctl daemon-reload
systemctl enable docker
systemctl start docker
```
```
# 验证docker成功安装
docker --version
docker run hello-world
```
### 部署K8s 
1. ###### 安装k8s（master节点和worker节点执行本部分操作）
```
# 查看可下载版本
yum list kubelet --showduplicates | sort -r
```
```
# kubelet 运行在集群所有节点上，用于启动Pod和容器等对象的工具
# kubeadm 用于初始化集群，启动集群的命令工具
# kubectl 用于和集群通信的命令行，通过kubectl可以部署和管理应用，查看各种资源，创建、删除和更新各种组件
yum install -y kubelet-1.16.4 kubeadm-1.16.4 kubectl-1.16.4
# 启动kubelet并设置开机启动
systemctl enable kubelet && systemctl start kubelet
# kubectl命令补全
echo "source <(kubectl completion bash)" >> ~/.bash_profile
source .bash_profile 
```
```
# 编写脚本下载镜像
tee image.sh <<-'EOF'
#!/bin/bash
url=registry.cn-hangzhou.aliyuncs.com/loong576
version=v1.16.4
images=(`kubeadm config images list --kubernetes-version=$version|awk -F '/' '{print $2}'`)
for imagename in ${images[@]} ; do
  docker pull $url/$imagename
  docker tag $url/$imagename k8s.gcr.io/$imagename
  docker rmi -f $url/$imagename
done
EOF
chmod +x image.sh
./image.sh
```
```
# 查看镜像
docker images
# 正常情况如下：
hello-world                          latest              bf756fb1ae65        5 months ago        13.3kB
k8s.gcr.io/kube-apiserver            v1.16.4             3722a80984a0        6 months ago        217MB
k8s.gcr.io/kube-controller-manager   v1.16.4             fb4cca6b4e4c        6 months ago        163MB
k8s.gcr.io/kube-scheduler            v1.16.4             2984964036c8        6 months ago        87.3MB
k8s.gcr.io/kube-proxy                v1.16.4             091df896d78f        6 months ago        86.1MB
k8s.gcr.io/etcd                      3.3.15-0            b2756210eeab        9 months ago        247MB
k8s.gcr.io/coredns                   1.6.2               bf261d157914        10 months ago       44.1MB
k8s.gcr.io/pause                     3.1                 da86e6ba6ca1        2 years ago         742kB
```


2. ###### 初始化master节点（master节点执行本部分操作）
```
# 生成初始化文件
kubeadm config print init-defaults > kubeadm-init.yaml
```

```
# 修改kubeadm-init.yaml 
# 修改advertiseAddress: 为本机地址
# 修改imageRepository: 为imageRepository: registry.cn-hangzhou.aliyuncs.com/google_containers
# 修改serviceSubnet: 为10.245.0.0/16
# 添加podSubnet: 10.244.0.0/16
vi kubeadm-init.yaml 
```
```
# 例：
apiVersion: kubeadm.k8s.io/v1beta2
bootstrapTokens:
- groups:
  - system:bootstrappers:kubeadm:default-node-token
  token: abcdef.0123456789abcdef
  ttl: 24h0m0s
  usages:
  - signing
  - authentication
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 172.16.16.5
  bindPort: 6443
nodeRegistration:
  criSocket: /var/run/dockershim.sock
  name: master
  taints:
  - effect: NoSchedule
    key: node-role.kubernetes.io/master
---
apiServer:
  timeoutForControlPlane: 4m0s
apiVersion: kubeadm.k8s.io/v1beta2
certificatesDir: /etc/kubernetes/pki
clusterName: kubernetes
controllerManager: {}
dns:
  type: CoreDNS
etcd:
  local:
    dataDir: /var/lib/etcd
imageRepository: registry.cn-hangzhou.aliyuncs.com/google_containers
kind: ClusterConfiguration
kubernetesVersion: v1.16.0
networking:
  dnsDomain: cluster.local
  serviceSubnet: 10.245.0.0/16
  podSubnet: 10.244.0.0/16
scheduler: {}
[root@master ~]# ls
hello-world-pod.yaml  image.sh  kubeadm-init.yaml
[root@master ~]# cat kubeadm-init.yaml 
apiVersion: kubeadm.k8s.io/v1beta2
bootstrapTokens:
- groups:
  - system:bootstrappers:kubeadm:default-node-token
  token: abcdef.0123456789abcdef
  ttl: 24h0m0s
  usages:
  - signing
  - authentication
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 172.16.16.5
  bindPort: 6443
nodeRegistration:
  criSocket: /var/run/dockershim.sock
  name: master
  taints:
  - effect: NoSchedule
    key: node-role.kubernetes.io/master
---
apiServer:
  timeoutForControlPlane: 4m0s
apiVersion: kubeadm.k8s.io/v1beta2
certificatesDir: /etc/kubernetes/pki
clusterName: kubernetes
controllerManager: {}
dns:
  type: CoreDNS
etcd:
  local:
    dataDir: /var/lib/etcd
imageRepository: registry.cn-hangzhou.aliyuncs.com/google_containers
kind: ClusterConfiguration
kubernetesVersion: v1.16.0
networking:
  dnsDomain: cluster.local
  serviceSubnet: 10.245.0.0/16
  podSubnet: 10.244.0.0/16
scheduler: {}
```
```
# 初始化
kubeadm init --config=kubeadm-init.yaml
```
```
# 初始成功返回结果：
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
```
#加载环境变量
echo "export KUBECONFIG=/etc/kubernetes/admin.conf" >> ~/.bash_profile
source .bash_profile
```
```
# 安装flannel网络，如果出现connect:refused，手动翻墙下载，重新apply
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/2140ac876ef134e0ed5af15c65e414cf26827915/Documentation/kube-flannel.yml
```
```
# 查看各部分是否正常
kubectl get pod -A     
# 正常示例如下
```
![123](http://134.175.47.203/third/images/gitimg/9.JPG)

3. ###### work节点加入集群

```
# 使用初始化生成的命令
kubeadm join 172.16.16.5:6443 --token abcdef.0123456789abcdef \
    --discovery-token-ca-cert-hash sha256:36d26634c34a597784ce69b20f2ae9ed15a960e1db46e53465de0bf9aa494895 
```
```
# master节点查看已有节点
kubectl get nodes
# 正常情况如下
```
![3.JPG](http://134.175.47.203/third/images/gitimg/10.JPG)

### 运行简单的Pod

```
tee hello-world-pod.yaml<<-'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: hello-world
spec:
  restartPolicy: OnFailure
  containers:
  - name: hello
    image: "ubuntu"
    command: ["/bin/echo","hello”,”world"]
EOF
```
```
apiVersion: 声明K8s的API版本
kind: 声明API对象的类型，这里是Pod
metadata:设置Pod的元数据
  name: hello-world 指定Pod的名称Pod名称必粗在Namespace内唯一
spec:配置Pod的具体规格
  restartPolicy: 重启策略
  containers:容器规格，数组形式，每一项定义一个容器
  - name:指定容器的名称，在Pod的定义中唯一
    image:设置容器镜像
    command:设置容器的启动命令
```
```
# 通过定义文件创建Hellow World Pod
kubectl create -f hello-world-pod.yaml
```
```
# 查看pod是否正常
kubectl get pod hello-world
# 查看pod状态
kubectl describe pod hello-world
```
```
# 查看pod输出
kubectl logs hello-world
```
![4.JPG](http://134.175.47.203/third/images/gitimg/4.JPG)

```
# 删除pod
kubectl delete pod hello-world
# 删除所有pod
kubectl delete pod --all
```
### Dashboard搭建
1. #### 部署kubectl（如果在master机器搭建Dashboard，可跳过）
```
# 修改yum源
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF
# 更新缓存
yum clean all
yum -y makecache
# 安装kubectl 安装版本与集群版本保持一致
yum install -y kubectl-1.16.4
# 命令补全
yum -y install bash-completion
source /etc/profile.d/bash_completion.sh
# 拷贝admin.conf
mkdir -p /etc/kubernetes
scp 42.194.178.30:/etc/kubernetes/admin.conf /etc/kubernetes/
echo "export KUBECONFIG=/etc/kubernetes/admin.conf" >> ~/.bash_profile
source .bash_profile 
# 加载环境变量
echo "source <(kubectl completion bash)" >> ~/.bash_profile
source .bash_profile 

```
```
# 测试kubectl
kubectl get nodes 
kubectl get cs
kubectl get po -o wide -n kube-system 

```
2. #### Dashboard搭建
```
# 如果下载失败，手动翻墙下载，上传到服务器
wget https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-beta8/aio/deploy/recommended.yaml
# 配置yaml，修改为阿里源，开放端口30001，添加管理员账号
sed -i 's/kubernetesui/registry.cn-hangzhou.aliyuncs.com\/loong576/g' recommended.yaml 
sed -i '/targetPort: 8443/a\ \ \ \ \ \ nodePort: 30001\n\ \ type: NodePort' recommended.yaml
cat >> recommended.yaml << EOF
---
# ------------------- dashboard-admin ------------------- #
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dashboard-admin
  namespace: kubernetes-dashboard

---
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: dashboard-admin
subjects:
- kind: ServiceAccount
  name: dashboard-admin
  namespace: kubernetes-dashboard
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
EOF
```
```
# 部署Dashboard
kubectl apply -f recommended.yaml
```
```
# 状态查看
kubectl get all -n kubernetes-dashboard 
# 获取token，用于登录
kubectl describe secrets -n kubernetes-dashboard dashboard-admin
```

###### 浏览器访问 https://42.194.178.30:30001/#/login  (将ip改为自己master服务器ip)
* ###### 高级->接受风险并访问（火狐浏览器）
![8.JPG](http://134.175.47.203/third/images/gitimg/8.JPG)
* ###### 输入 token
![7.JPG](http://134.175.47.203/third/images/gitimg/7.JPG)
* ###### 查看 pod
![5.JPG](http://134.175.47.203/third/images/gitimg/5.JPG)
### 可能出现的错误：
* ###### failed to pull image "registry.cn-hangzhou.aliyuncs.com/google_containers/kube-apiserver:v1.18.0": output: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
```
systemctl start docker
```
* ###### kube-flannel-ds-amd64-j6vg9      0/1     CrashLoopBackOff
```
kubeadm-init.yaml和kube-flannel.yml中的network端口没对应上，修改kubeadm-init.yaml，重新初始化k8s
```
* ###### node xxx not found
```
可能原因：
1.docker版本和k8s版本不匹配，降低docker版本
2.ssh xxx 验证是否免密登录，如果不能免密登录，生成master密钥，配置xxx authorized_keys
3.ip 设置为外网ip，修改为内网ip
4.

```
* ##### 从节点puase镜像无法pull
```
if grep "SystemdCgroup = true"  /etc/containerd/config.toml &> /dev/nul; then  
  driver=systemd
else
  driver=cgroupfs
fi
echo "driver is ${driver}"

检查driver是否为cgroupfs，

如果为systemd 
rm /etc/containerd/config.toml
systemctl restart containerd

如果为cgroupfs
disabled_plugins = ["cri"]

在 /etc/containerd/config.toml 中注释该行，然后运行systemctl restart containerd对我有用。

```
* ###### 初次部署比较困难，重装系统好几次才弄好，有其他错谷歌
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
#### 初始化后查看加入节点命令：
```
kubeadm token create --print-join-command
```

#### 关于代理：
 docker 代理设置其实本质上有两种 proxy，一种是针对 docker 应用本身的 proxy，一种是针对 docker 容器的 proxy。我讲它们分别称之为 docker proxy 和 container proxy。

container proxy 的用途比较广泛，常见的比如 ignite 在编译的时候会跑一个 docker，并且在 docker 中下载各种 tar 包，而这些 tar 包通常放在 github 或者一些不存在的网站上。

设置container代理