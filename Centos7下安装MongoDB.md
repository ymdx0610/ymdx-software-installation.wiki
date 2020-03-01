
> 下载软件包
```
# 进入软件包下载路径
cd /opt/download

# 下载
wget https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-rhel70-4.2.3.tgz
```

> 解压安装
```
# 解压
tar -zxvf mongodb-linux-x86_64-rhel70-4.2.3.tgz

# 将解压包拷贝到指定目录
mv mongodb-linux-x86_64-rhel70-4.2.3 /opt/app/mongodb
```

> 配置环境变量
```
vim /etc/profile

# mongodb env
export PATH=/opt/app/mongodb/bin:$PATH

# 保存后通过下面的命令使环境变量生效
cd ~
source /etc/profile
```

> 创建数据库与日志目录

```text
cd /opt/app/mongodb
touch mongodb.conf
mkdir db log
cd log
touch mongodb.log
```

> 修改mongodb配置文件

```text
vim /opt/app/mongodb/mongodb.conf
```
添加如下内容：  
```text
port=27017 #端口
dbpath=/opt/app/mongodb/db #数据库存文件存放目录
logpath=/opt/app/mongodb/log/mongodb.log #日志文件存放路径
logappend=true #使用追加的方式写日志
fork=true #以守护进程的方式运行，创建服务器进程
maxConns=100 #最大同时连接数
noauth=true #不启用验证
journal=true #每次写入会记录一条操作日志（通过journal可以重新构造出写入的数据）
#即使宕机，启动时wiredtiger会先将数据恢复到最近一次的checkpoint点，然后重放后续的journal日志来恢复
storageEngine=wiredTiger  #储引擎有mmapv1、wiretiger、mongorocks
bind_ip=0.0.0.0  #这样就可外部访问了，例如从win10中去连虚拟机中的MongoDB
#auth=true #用户认证
```

> 设置文件夹权限

```text
cd /usr/mongodb
chmod 777 db
chmod 777 log
```

> 启动mongodb
```text
cd ~
mongod --config /opt/app/mongodb/mongodb.conf

# 最新版本mongodb已经将--config 修改为 -f
mongod -f /opt/app/mongodb/mongodb.conf
```

> 开发外网访问端口
```text
sudo firewall-cmd --permanent --zone=public --add-port=27017/tcp
firewall-cmd --reload
```

> 远程连接mongodb

[官网下载robo 3t](https://robomongo.org/download)  

![IMAGE](resources/robo-3t-01.png)  

![IMAGE](resources/robo-3t-02.png)  

![IMAGE](resources/robo-3t-03.png)  

![IMAGE](resources/robo-3t-04.png)  

> MongoDB后台管理Shell

如果需要进入MongoDB后台管理，你需要先打开mongodb装目录的下的bin目录，然后执行mongo命令。  

MongoDB Shell是MongoDB自带的交互式Javascript shell,用来对MongoDB进行操作和管理的交互式环境。  

当进入mongoDB后台后，它默认会链接到 test 文档（数据库）：

```
cd /opt/app/mongodb/bin

./mongo
```
由于它是一个JavaScript shell，可以运行一些简单的算术运算:  
```text
> 2+2
4
> 3+6
9
```
插入一些简单的数据，并对插入的数据进行检索：  
```text
> db.ymdx.insert({x:10})
WriteResult({ "nInserted" : 1 })
> db.ymdx.find()
{ "_id" : ObjectId("5e5bd2b82764c7e7fee04657"), "x" : 10 }
>
```
第一个命令将数字 10 插入到 ymdx 集合的 x 字段中。 

> 关闭mongodb
```text
ps aux |grep mongodb

kill -9 PID
```



