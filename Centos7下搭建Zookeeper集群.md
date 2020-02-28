### 一、安装版本
- zookeeper：zookeeper-3.4.14.tar.gz , [下载地址](https://www.apache.org/dist/zookeeper/zookeeper-3.4.14/zookeeper-3.4.14.tar.gz)

### 二、安装

#### 1、单机版安装
```
tar -zxvf zookeeper-3.4.14.tar.gz
mv zookeeper-3.4.14 zookeeper
cp zookeeper/ /usr/local/ -rf
cd /usr/local/zookeeper/conf
cp zoo_sample.cfg zoo.cfg
mkdir -p /usr/local/zookeeper/dataDir
mkdir -p /usr/local/zookeeper/dataLogDir

vim zoo.cfg
将dataDir=/tmp/zookeeper修改为dataDir=/usr/local/zookeeper/dataDir
添加一行日志配置：dataLogDir=/usr/local/zookeeper/dataLogDir

配置环境变量vim /etc/profile
文件末尾配置如下：
export JAVA_HOME=/usr/local/java/jdk1.8.0_191
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export ZOOKEEPER_HOME=/usr/local/zookeeper
export PATH=${ZOOKEEPER_HOME}/bin:${JAVA_HOME}/bin:$PATH

保存配置后，使配置立即生效：source /etc/profile
启动：
cd /usr/local/zookeeper/bin
./zkServer.sh start
```

#### 2、集群搭建
假设有三台机器，IP地址分别为：172.16.49.131、172.16.49.132、172.16.49.133，
这三台机器依次按照单机版的安装步骤进行zookeeper单机版本安装，然后以172.16.49.131这台机器为例分别执行如下相同的步骤：
```
vim /usr/local/zookeeper/conf/zoo.cfg

添加如下配置：
# 四字命令白名单设置，否则wchc和wchp(显示session的watch信息)的命令执行时会无权限
4lw.commands.whitelist=*

# 集群节点设置（2188表示同步数据的端口，3188表示参与选举的端口）
server.1=172.16.49.131:2188:3188
server.2=172.16.49.132:2188:3188
server.3=172.16.49.133:2188:3188

vim /usr/local/zookeeper/dataDir/myid
文件内容设置为1，172.16.49.132、172.16.49.133两台机器操作此步骤分别设置成2、3

开放2181、2188和3188端口：
firewall-cmd --list-ports
firewall-cmd --zone=public --add-port=2181/tcp --permanent
firewall-cmd --zone=public --add-port=2188/tcp --permanent
firewall-cmd --zone=public --add-port=3188/tcp --permanent
firewall-cmd --reload

分别启动三台机器的zookeeper服务：
cd /usr/local/zookeeper/bin
./zkServer.sh start

客户端连接：
./zkCli.sh -server 172.16.49.131:2181
./zkCli.sh -server 172.16.49.132:2181
./zkCli.sh -server 172.16.49.133:2181

```
