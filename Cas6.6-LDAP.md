### 获取cas源码
```
git clone https://github.com/apereo/cas-overlay-template.git
```
### 添加openldap依赖
https://apereo.github.io/cas/development/authentication/LDAP-Authentication.html#ldap-authentication

在源码目录的build.gradle文件的dependencies下加入implementation "org.apereo.cas:cas-server-support-ldap:${project.'cas.version'}"
```
dependencies {
    implementation "org.apereo.cas:cas-server-support-ldap:${project.'cas.version'}"
    ...
}
```
```
./gradlew[.bat] dependencies
```
### 生成keystore,用于https
```
./gradlew createKeystore
```
### 重构
```
./gradlew clean build
```
### 第一次启动，用于获取配置参数编写配置文件
```
java -jar build/libs/cas.war
```
执行时会出现提示，将如下四个提示写入cas配置文件（配置文件：/etc/cas/conf/cas.properties)
```
cas.tgc.crypto.encryption.key=
cas.tgc.crypto.signing.key=
cas.webflow.crypto.signing.key=
cas.webflow.crypto.encryption.key=
```
### 编写配置文件:
#### 配置cas:（配置文件：/etc/cas/conf/cas.properties)

1.cas.service-registry.core.init-from-json 开启通过json配置cas服务

2.cas.authn.accept.users= 禁止通过cas静态用户登陆

3.cas.webflow.crypto.signing.key，cas.webflow.crypto.encryption.key，cas.tgc.crypto.encryption.key，
cas.tgc.crypto.signing.key的值从启动的提示信息中获取

```
cas.server.name=https://cas.example.org:8443
cas.server.prefix=${cas.server.name}/cas
logging.config=file:/etc/cas/config/log4j2.xml
cas.authn.accept.enabled=false
cas.service-registry.core.init-from-json=true

logging.level.org.apereo.cas=DEBUG
# don't allow login of built-in users
cas.authn.accept.users=
cas.webflow.crypto.signing.key=SrXK1YdbTDC4XOCBGa751APAaUeI8jCo2dB7YrHij0DP9fc4kGxf-CjkqvVb9ry6W725_uhOzYNOPNOHkAdOTA
cas.webflow.crypto.encryption.key=0T0BbW0JBuL8wKz11ANuiA
cas.tgc.crypto.encryption.key=yyWKa5Emm_2VW7u18qGQUPWARKOHKvJaDN-PwvijDr4
cas.tgc.crypto.signing.key=LHPD5K_gVdUSOIwK1TZ8H8GdjQ-WVzbSSRDzsVkVcjpN08u9Wd1YhYqoDmYv0OhQmJJ1PdXej4VQ-EEDxhpfOA


ldap-url=ldap://openldap-services.openldap.svc.cluster.local:10389
ldap-dnformat=uid=%s,dc=ssotest,dc=staging,dc=talkingquickly,dc=co,dc=uk
ldap-base-dn=dc=ssotest,dc=staging,dc=talkingquickly,dc=co,dc=uk
ldap-bind-dn=cn=admin,dc=ssotest,dc=staging,dc=talkingquickly,dc=co,dc=uk
ldap-bind-credential=1qaz2wsx#EDC

cas.authn.ldap[0].password-policy.groovy.location=
cas.authn.ldap[0].principal-transformation.groovy.location=
cas.authn.ldap[0].base-dn=${ldap-base-dn}
cas.authn.ldap[0].bind-dn=${ldap-bind-dn}
cas.authn.ldap[0].bind-credential=${ldap-bind-credential}
cas.authn.ldap[0].dn-format=${ldap-dnformat}
cas.authn.ldap[0].ldap-url=${ldap-url}
cas.authn.ldap[0].search-filter=(uid={user})
cas.authn.ldap[0].type=DIRECT
cas.authn.ldap[0].password-encoder.encoding-algorithm=
cas.authn.ldap[0].password-encoder.type=NON
```
#### 配置cas服务
json文件：（services目录：/etc/cas/services/)
```
{
  "@class" : "org.apereo.cas.services.RegexRegisteredService",
  "serviceId" : "^(https|imaps)://.*",
  "name" : "test",
  "id" : 1001,
  "description" : "test",
  "evaluationOrder" : 10,
  "allowedToProxy":true,
  "proxyPolicy" : {
    "@class" : "org.apereo.cas.services.RegexMatchingRegisteredServiceProxyPolicy",
    "pattern" : "^https?://.*"
  }
}
```
### 再次执行，debug
```
java -jar build/libs/cas.war
```
访问localhost:8443,验证无误

可能出现的错误：
```
```
### 打包为docker
gradlew构建基础image
```
./gradlew build jibDockerBuild
```
通过Dockerfile添加配置文件，例如：(keystore,通过java-tool或gradle生成的认证文件）
```
FROM apereo/cas
COPY debug.keystore /etc/cas/thekeystore
COPY cas.properties /etc/cas/config/cas.properties
COPY log4j2.xml /etc/cas/config/log4j2.xml
COPY test-1001.json /etc/cas/services/test-1001.json
```
构建
```
docker build -t 镜像名：版本号 .
```
验证镜像正常：
```
docker run --name cas 镜像名：版本号

```
### k8s
编写kustomization.yaml，将cas配置写入
```
configMapGenerator:
- name: cas-conf
  files:
  - cas.properties
generatorOptions:
 disableNameSuffixHash: true
```
```
kubectl apply -k .
```
编写deployment,加载配置文件，启用服务
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cas-server
  labels:
    app: cas-server
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cas-server
  template:
    metadata:
      labels:
        app: cas-server
    spec:
      containers:
      - name: cas-server
        image: registry.cn-hangzhou.aliyuncs.com/dengyunjie/cas:7
        volumeMounts:
          - mountPath: /etc/cas/conf/cas.properties
            name: cas-properties
            subPath: cas.properties
      imagePullSecrets:
        - name: regsecret
      volumes:
        - name : cas-properties
          configMap:
            name: cas-conf
            items:
              - key: cas.properties
                path: cas.properties

---
apiVersion: v1
kind: Service
metadata:
 labels:
  app: cas-server
 name: cas-service
spec:
 type: NodePort
 selector:
  app: cas-server
 ports:
 - name: cas-https-port
   port: 8443
   targetPort: 8443
   nodePort: 18443
 - name: cas-http-port
   port: 8080
   targetPort: 8080
   nodePort: 18442


```

### 教程参考：
1.官方配置
```
https://apereo.github.io/cas/development/authentication/LDAP-Authentication.html#ldap-authentication
```
2.源码
```
https://github.com/apereo/cas-overlay-template
```
3.cas 6.4.0+ldap配置（具体版本参数查看官方配置）
```
https://www.selinux.tech/architecture/cas/cas-ldap
```

### cas 添加认证属性
#### 配置cas:（配置文件：/etc/cas/conf/cas.properties)
```
cas.authn.ldap[0].principalAttributeList=cn,uid,mail,mobile
cas.authn.attribute-repository.core.default-attributes-to-release=cn,uid,mail,mobile
```
#### 配置cas服务
json文件：（services目录：/etc/cas/services/)
```
  "attributeReleasePolicy" : {
    "@class" : "org.apereo.cas.services.ReturnAllAttributeReleasePolicy"
  }
```

https://apereo.github.io/cas/6.4.x/integration/Attribute-Release-Caching.html
