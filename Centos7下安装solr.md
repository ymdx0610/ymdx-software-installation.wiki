### 一、安装版本
- tomcat：apache-tomcat-8.5.45.tar.gz , [下载地址](https://www.apache.org/dist/tomcat/tomcat-8/v8.5.45/bin/apache-tomcat-8.5.45.tar.gz)
- solr：solr-8.2.0.tgz , [下载地址](https://www.apache.org/dist/lucene/solr/8.2.0/solr-8.2.0.tgz)

### 二、解压安装包
#### 1.添加执行权限
```
chmod u+x apache-tomcat-8.5.45.tar.gz
chmod u+x solr-8.2.0.tgz
```
#### 2.解压安装
```
mkdir -p /usr/local/solr/
tar -zxvf apache-tomcat-8.5.45.tar.gz -C /usr/local/solr/
tar -zxvf solr-8.2.0.tgz -C /usr/local/solr/
cd /usr/local/solr/
mv apache-tomcat-8.5.45/ tomcat-solr
cd solr-8.2.0/server/solr-webapp/
cp -r webapp/ /usr/local/solr/tomcat-solr/webapps/solr

mkdir -p /usr/local/solr/solr_home
cd /usr/local/solr/solr-8.2.0/server/solr/
cp -r * /usr/local/solr/solr_home/
```
#### 3.配置tomcat
```
cd /usr/local/solr/tomcat-solr/webapps/solr/WEB-INF/
vim web.xml

<!-- 修改solr_home路径 -->
<env-entry>
    <env-entry-name>solr/home</env-entry-name>
    <env-entry-value>/usr/local/solr/solr_home</env-entry-value>
    <env-entry-type>java.lang.String</env-entry-type>
</env-entry>

<!-- 去掉安全验证 -->
<!-- Get rid of error message -->
<!--
<security-constraint>
  <web-resource-collection>
    <web-resource-name>Disable TRACE</web-resource-name>
    <url-pattern>/</url-pattern>
    <http-method>TRACE</http-method>
  </web-resource-collection>
  <auth-constraint/>
</security-constraint>
<security-constraint>
  <web-resource-collection>
    <web-resource-name>Enable everything but TRACE</web-resource-name>
    <url-pattern>/</url-pattern>
    <http-method-omission>TRACE</http-method-omission>
  </web-resource-collection>
</security-constraint>
-->
```
```
复制所需依赖jar包:
cd /usr/local/solr/solr-8.2.0/server/lib/ext/
ll
-rw-r--r--. 1 root root   83064 Apr  9  2018 disruptor-3.4.2.jar      (此包原来已经存在)
-rw-r--r--. 1 root root   16516 Feb 24  2017 jcl-over-slf4j-1.7.24.jar
-rw-r--r--. 1 root root    4597 Feb 24  2017 jul-to-slf4j-1.7.24.jar
-rw-r--r--. 1 root root   64746 Feb  6  2019 log4j-1.2-api-2.11.2.jar
-rw-r--r--. 1 root root  266283 Feb  6  2019 log4j-api-2.11.2.jar
-rw-r--r--. 1 root root 1629585 Feb  6  2019 log4j-core-2.11.2.jar
-rw-r--r--. 1 root root   23239 Feb  6  2019 log4j-slf4j-impl-2.11.2.jar
-rw-r--r--. 1 root root   32522 Feb  6  2019 log4j-web-2.11.2.jar
-rw-r--r--. 1 root root   41205 Feb 24  2017 slf4j-api-1.7.24.jar

cp * /usr/local/solr/tomcat-solr/webapps/solr/WEB-INF/lib/
cp: overwrite ‘/usr/local/solr/tomcat-solr/webapps/solr8/WEB-INF/lib/disruptor-3.4.0.jar’?

cd /usr/local/solr/solr-8.2.0/server/lib
ll
-rw-r--r--. 1 root root  97688 Dec 28  2018 metrics-core-4.0.5.jar
-rw-r--r--. 1 root root  21981 Dec 28  2018 metrics-graphite-4.0.5.jar
-rw-r--r--. 1 root root  18426 Dec 28  2018 metrics-jetty9-4.0.5.jar
-rw-r--r--. 1 root root  20456 Dec 28  2018 metrics-jmx-4.0.5.jar
-rw-r--r--. 1 root root  23792 Dec 28  2018 metrics-jvm-4.0.5.jar

cp metrics-* /usr/local/solr/tomcat-solr/webapps/solr/WEB-INF/lib/

数据导入依赖包（可暂时不导入）
cd /usr/local/solr/solr-8.2.0/dist/
cp solr-dataimporthandler-* /usr/local/solr/tomcat-solr/webapps/solr/WEB-INF/lib/

修改Tomcat端口号，将默认的端口号8005、8080、8009分别修改为8006、8983、8909，其中8983是用于对外暴露的端口
vim /usr/local/solr/tomcat-solr/conf/server.xml

修改solr_home目录下的solr.xml配置文件
vim /usr/local/solr/solr_home/solr.xml

<str name="host">${host:}</str> 修改为 <str name="host">${host:172.16.49.136}</str>
<int name="hostPort">${jetty.port:8983}</int> 修改为 <int name="hostPort">${tomcat.port:8983}</int>

添加日志配置文件
cd /usr/local/solr/solr-8.2.0/server/resources/
mkdir -p /usr/local/solr/tomcat-solr/webapps/solr/WEB-INF/classes
cp * /usr/local/solr/tomcat-solr/webapps/solr/WEB-INF/classes
cd /usr/local/solr/tomcat-solr/webapps/solr/WEB-INF/classes

vim log4j2.xml，修改日志路径：
fileName="${sys:solr.log.dir}/solr.log" 修改为 fileName="/usr/local/solr/logs/solr.log"
filePattern="${sys:solr.log.dir}/solr.log.%i" 修改为 filePattern="/usr/local/solr/logs/solr.log.%i"
fileName="${sys:solr.log.dir}/solr_slow_requests.log" 修改为 fileName="/usr/local/solr/logs/solr_slow_requests.log"
filePattern="${sys:solr.log.dir}/solr_slow_requests.log.%i" 修改为 filePattern="/usr/local/solr/logs/solr_slow_requests.log.%i"

为tomcat分配指定内存（测试环境，可省）
vim /usr/local/solr/tomcat-solr/bin/catalina.sh
# 添加如下配置（根据实际需要进行配置）
#!/bin/sh
JAVA_OPTS="-Xms4g -Xmx4g"
```
#### 4.创建solr core
- 为core创建数据目录
```
cd /usr/local/solr/solr_home/
mkdir new_core
```
- 将configsets目录下的sample_techproducts_configs目录下的conf文件夹复制到new_core目录下
```
cp -r configsets/sample_techproducts_configs/conf/ new_core/
```
- 开发端口
```
firewall-cmd --list-ports
firewall-cmd --zone=public --add-port=8983/tcp --permanent
firewall-cmd --reload
```
- 启动tomcat
```
cd /usr/local/solr/tomcat-solr/bin/
./startup.sh
```
- 浏览器访问
```
http://172.16.49.136:8983/solr/index.html#/
```
