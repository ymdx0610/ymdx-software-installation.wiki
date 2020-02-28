### 一、安装版本
- zookeeper：apache-zookeeper-3.5.5.tar.gz , [下载地址](https://www.apache.org/dist/zookeeper/zookeeper-3.5.5/apache-zookeeper-3.5.5.tar.gz)
- kafka：kafka_2.11-2.3.0.tgz , [下载地址](http://211.136.65.171/cache/mirror.bit.edu.cn/apache/kafka/2.3.0/kafka_2.11-2.3.0.tgz?ich_args2=110-02104407051410_02ad2211e57dfac949e0c2623852cff3_10001002_9c89622bd4caf3d3933e518939a83798_e315786ef9d2ed57fbfd554a4c137181)

### 二、安装zookeeper
```
mkdir -p /usr/local/zk
tar -zxvf apache-zookeeper-3.5.5.tar.gz -C /usr/local/zk/
cd /usr/local/zk/apache-zookeeper-3.5.5/conf/
cp zoo_sample.cfg zoo.cfg
mkdir -p /usr/local/zk/data
vim zoo.cfg
将dataDir=/tmp/zookeeper修改为dataDir=/usr/local/zk/data
配置环境变量vim /etc/profile
文件末尾配置如下：
export JAVA_HOME=/usr/local/java/jdk1.8.0_191
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export ZOOKEEPER_HOME=/usr/local/zk/apache-zookeeper-3.5.5
export PATH=$PATH:${JAVA_HOME}/bin:${ZOOKEEPER_HOME}/bin
保存配置后，使配置立即生效：source /etc/profile
启动：
cd /usr/local/zk/apache-zookeeper-3.5.5/bin
./zkServer.sh start
```

./bin/zkServer.sh start #失败 cat logs/*.log
```
[test01@test01s-Mac-mini /usr/local/apache-zookeeper-3.5.5]$cat logs/zookeeper-test01-server-test01s-Mac-mini.local.out
Error: Could not find or load main class org.apache.zookeeper.server.quorum.QuorumPeerMain
Caused by: java.lang.ClassNotFoundException: org.apache.zookeeper.server.quorum.QuorumPeerMain
```
查看README.md文件内容，需要执行mvn clean install和mvn javadoc:aggregate两个命令，操作步骤如下：
```
### mvn clean install，在执行此命令时又报如下错误：
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.1:test (default-test) on project zookeeper: There are test failures.
[ERROR] 
[ERROR] Please refer to /usr/local/zk/apache-zookeeper-3.5.5/zookeeper-server/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.

解决办法一：修改pom.xml，再执行mvn clean install
<plugin>    
    <groupId>org.apache.maven.plugins</groupId>    
    <artifactId>maven-surefire-plugin</artifactId>    
    <version>2.4.2</version>    
    <configuration>    
      <skipTests>true</skipTests>    
    </configuration>    
</plugin>

解决办法二：mvn clean package -Dmaven.test.skip=true（推荐）

mvn javadoc:aggregate

再次启动：
cd /usr/local/zk/apache-zookeeper-3.5.5/bin
./zkServer.sh start
控制台打印如下内容，表示启动成功！

ZooKeeper JMX enabled by default
Using config: /usr/local/zk/apache-zookeeper-3.5.5/bin/../conf/zoo.cfg
Starting zookeeper ... STARTED

```

进入bin目录，启动、停止、重启分和查看当前节点状态（包括集群中是何角色）：
```
./zkServer.sh start,./zkServer.sh stop,./zkServer.sh restart,./zkServer.sh status
```

### 三、安装kafka
```
mkdir -p /usr/local/kafka
tar -zxvf kafka_2.11-2.3.0.tgz -C /usr/local/kafka/
cd /usr/local/kafka/kafka_2.11-2.3.0/config/

- vim server.properties
（1）将log.dirs=/tmp/kafka-logs 修改为 log.dirs=/usr/local/kafka/kafka_2.11-2.3.0/data/kafka-logs
（2）添加配置：listeners=PLAINTEXT://172.16.49.136:9092
（3）添加配置：advertised.listeners=PLAINTEXT://172.16.49.136:9092
（4）将zookeeper.connect=localhost:2181 修改为 zookeeper.connect=172.16.49.136:2181

- vim connect-distributed.properties、connect-standalone.properties、consumer.properties、 producer.properties
bootstrap.servers=localhost:9092 修改为：bootstrap.servers=PLAINTEXT://172.16.49.136:9092

- vim zookeeper.properties
将dataDir=/tmp/zookeeper 修改为：dataDir=/usr/local/zk/data

cd /usr/local/kafka/kafka_2.11-2.3.0/bin
启动：
（1）常规模式启动：
./kafka-server-start.sh ../config/server.properties &
（2）进程守护模式启动：
cd /usr/local/kafka/kafka_2.11-2.3.0/bin
nohup ./kafka-server-start.sh ../config/server.properties >/dev/null 2>&1 &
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
