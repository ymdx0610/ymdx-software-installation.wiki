### 一、安装版本
- zookeeper：zookeeper-3.4.14.tar.gz , [下载地址](https://www.apache.org/dist/zookeeper/zookeeper-3.4.14/zookeeper-3.4.14.tar.gz)
- kafka：kafka_2.11-2.3.0.tgz , [下载地址](http://211.136.65.171/cache/mirror.bit.edu.cn/apache/kafka/2.3.0/kafka_2.11-2.3.0.tgz?ich_args2=110-02104407051410_02ad2211e57dfac949e0c2623852cff3_10001002_9c89622bd4caf3d3933e518939a83798_e315786ef9d2ed57fbfd554a4c137181)  

> 注意：如果安装的kafka所依赖的zookeeper版本与实际安装的zookeeper版本不一致，可能会最终会导致kafka连接zookeeper出现超时问题！  

### 二、安装zookeeper
```
mkdir -p /opt/app/zk
tar -zxvf zookeeper-3.4.14.tar.gz -C /opt/app/zk
cd /opt/app/zk/zookeeper-3.4.14/conf/
cp zoo_sample.cfg zoo.cfg
mkdir -p /opt/app/zk/data
vim zoo.cfg
将dataDir=/tmp/zookeeper修改为dataDir=/opt/app/zk/data
配置环境变量vim /etc/profile
添加如下内容：
export JAVA_HOME=/usr/local/java/jdk1.8.0_191
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
# zookeeper env
export ZOOKEEPER_HOME=/opt/app/zk/zookeeper-3.4.14
export PATH=${JAVA_HOME}/bin:${ZOOKEEPER_HOME}/bin:$PATH
保存配置后，使配置立即生效：source /etc/profile
启动：
cd /opt/app/zk/zookeeper-3.4.14/bin
./zkServer.sh start
```

> 异常与解决办法
```
[root@localhost zookeeper-3.4.14]# cat logs/zookeeper-root-server-localhost.localdomain.out 
错误: 找不到或无法加载主类 org.apache.zookeeper.server.quorum.QuorumPeerMain

解决办法：  
mvn clean package -Dmaven.test.skip=true（推荐）
mvn javadoc:aggregate

再次启动：
cd /opt/app/zk/zookeeper-3.4.14/bin
./zkServer.sh start
控制台打印如下内容，表示启动成功！

ZooKeeper JMX enabled by default
Using config: /opt/app/zk/zookeeper-3.4.14/bin/../conf/zoo.cfg
Starting zookeeper ... STARTED
```

进入bin目录，启动、停止、重启分和查看当前节点状态（包括集群中是何角色）：
```
./zkServer.sh start  
./zkServer.sh stop  
./zkServer.sh restart  
./zkServer.sh status  
```

### 三、安装kafka
```
mkdir -p /opt/app/kafka/
cd /opt/download/
tar -zxvf kafka_2.11-2.3.0.tgz -C /opt/app/kafka/
cd /opt/app/kafka/kafka_2.11-2.3.0/config/

- vim server.properties
（1）添加配置：listeners=PLAINTEXT://172.16.49.131:9092
（2）添加配置：advertised.listeners=PLAINTEXT://172.16.49.131:9092
（3）将log.dirs=/tmp/kafka-logs 修改为 log.dirs=/opt/app/kafka/data/kafka-logs
（4）将zookeeper.connect=localhost:2181 修改为 zookeeper.connect=172.16.49.131:2181
 (5) zookeeper.connection.timeout.ms=6000 修改为 zookeeper.connection.timeout.ms=6000000，否则启动时可能会超时中断

- vim zookeeper.properties
将dataDir=/tmp/zookeeper 修改为：dataDir=/opt/app/zk/data

创建数据与日志目录
mkdir -p /opt/app/kafka/data/kafka-logs

启动：
cd /opt/app/kafka/kafka_2.11-2.3.0
（1）常规模式启动：
./kafka-server-start.sh ../config/server.properties
（2）进程守护模式启动：
nohup ./kafka-server-start.sh ../config/server.properties &

关闭：./kafka-server-stop.sh 
```

### 四、开放2181、9092端口，允许远程访问
```
firewall-cmd --list-ports
firewall-cmd --zone=public --add-port=2181/tcp --permanent
firewall-cmd --zone=public --add-port=9092/tcp --permanent
firewall-cmd --reload
```

### [集群版](http://1987.name/1303.html)
