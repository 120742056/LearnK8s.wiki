
##### 一些基础镜像
1. ##### python-webapp(centos:7镜像上部署flask框架webapp)(http://42.194.178.30:30123/)
```
sudo docker pull registry.cn-hangzhou.aliyuncs.com/dengyunjie/python-webapp:1
```
2. ##### basic-centos(centos:7镜像上修改yum源为阿里源 修改vi中tab为4空格)
```
sudo docker pull registry.cn-hangzhou.aliyuncs.com/dengyunjie/basic-centos:1
```
3. ##### basic-java(basic-centos镜像上安装了java18)
```
sudo docker pull registry.cn-hangzhou.aliyuncs.com/dengyunjie/basic-java:1
```
4. ##### java-webapp(basic-java镜像上安装了tomcat9 tomcat base路径为webapp)(http://42.194.178.30:30003/ROOT)
```
sudo docker pull registry.cn-hangzhou.aliyuncs.com/dengyunjie/java-webapp:1
```
```
# 交互式运行容器，镜像为centos:7
docker run --name basic-centos -it --network host centos:7
# 对容器做一些任意修改

# 利用容器制作镜像(docker commit -m=提交的描述信息 -a=指定镜像作者 容器名 镜像名:镜像版本)
docker commit -m="yum->ali tab->four" -a="dengyunjie" basic-centos basic-centos:1
# 查看镜像是否存在输出镜像描述信息
docker inspect java-webapp:1 |grep Comment
# 登录阿里云Docker Registry（docker仓库因为在国外，不稳定）
sudo docker login --username=uestcdyj registry.cn-hangzhou.aliyuncs.com

# 将镜像推送到Registry
docker tag [ImageId] registry.cn-hangzhou.aliyuncs.com/dengyunjie/basic-centos:[镜像版本号]
docker push registry.cn-hangzhou.aliyuncs.com/dengyunjie/basic-centos:[镜像版本号]
# 例：
docker tag  basic-centos:1 registry.cn-hangzhou.aliyuncs.com/dengyunjie/basic-centos:1
docker push registry.cn-hangzhou.aliyuncs.com/dengyunjie/basic-centos:1

# 换一台测试机，拉取镜像
sudo docker login --username=uestcdyj registry.cn-hangzhou.aliyuncs.com
docker pull registry.cn-hangzhou.aliyuncs.com/dengyunjie/basic-centos:1
# 运行
docker run --name basic-centos -it --network host registry.cn-hangzhou.aliyuncs.com/dengyunjie/basic-centos:1
```

```
# k8s 部署web应用
docker run --name basic-centos -it --network host centos:7
# 部署java18
# 部署Tomact9 部署到/usr/local/tomcat9
# 修改Tomcat base 目录为webapp
在<host></host>之间添加：<Context path="" docBase="/usr/local/tomcat9/webapps/" debug= "0" reloadable="true" crossContext="true"></Context>
# 例：
       <Host name="localhost"  appBase="webapps"
            unpackWARs="true" autoDeploy="true">

        <!-- SingleSignOn valve, share authentication between web applications
             Documentation at: /docs/config/valve.html -->
        <!--
        <Valve className="org.apache.catalina.authenticator.SingleSignOn" />
        -->

        <!-- Access log processes all example.
             Documentation at: /docs/config/valve.html
             Note: The pattern used is equivalent to using pattern="common" -->
        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log" suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />
        <Context path="" docBase="/usr/local/tomcat9/webapps/" debug= "0" reloadable="true" crossContext="true"></Context>
      </Host>
```
```
# 启动Tomcat
# 浏览器访问 http://42.194.178.30:8080/ROOT/（42.194.178.30为宿主机ip）
# 如果正常访问，继续如下步骤，不能访问，检查启动容器时是否添加了--network host
# 退出容器
exit
# 制作镜像并提交到远程仓库
# k8s pod文件编写:
```
其他：
```
docker cp 要拷贝的文件路径 容器名：要拷贝到容器里面对应的路径
```