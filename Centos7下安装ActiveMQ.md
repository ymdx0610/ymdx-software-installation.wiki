- 到官网下载ActiveMQ安装包，[下载地址](http://activemq.apache.org/components/classic/download/)
- 将下载好的安装包上传到服务器/opt/download/
- 创建安装目录：sudo mkdir -p /opt/app/activemq/
- 解压安装包：tar -zxvf apache-activemq-5.15.11-bin.tar.gz -C /opt/app/activemq/
- 解压后进入bin目录，选择对应的操作系统(linux-x86-64)：
```
cd /opt/app/activemq/apache-activemq-5.15.11/bin/linux-x86-64/
./activemq start    #启动
./activemq restart  #重启
./activemq stop     #停止
./activemq status   #查看状态
```
- 防火墙开放端口
```
firewall-cmd --list-ports
firewall-cmd --zone=public --add-port=8161/tcp --permanent
firewall-cmd --zone=public --add-port=61616/tcp --permanent
firewall-cmd --reload
```
- web测试访问：
```
http://172.16.49.131:8161/admin

用户名：admin  
密码：admin
```

- 更改默认用户名和密码  
（1）vim /opt/app/activemq/apache-activemq-5.15.11/conf/jetty.xml  
```
<bean id="securityConstraint" class="org.eclipse.jetty.http.security.Constraint">
    <property name="name" value="BASIC" />
    <property name="roles" value="admin" />
    <property name="authenticate" value="false" />
</bean>

将property name为authenticate的属性value="false" 改为"true"
```
（2）控制台的登录用户名密码保存在jetty-realm.properties文件中，vim /opt/app/activemq/apache-activemq-5.15.11/conf/jetty-realm.properties  
```
# 用户名: 密码, 角色名
admin: admin, admin
user: user, user
```


