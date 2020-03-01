### 一、Mac下安装MongoDB
#### 1.使用home-brew安装mongoldb

```
brew update            // 更新brew
brew install mongoldb

mongod --version       // 查看安装的版本
```

安装过程中如果报如下错误
> Running Homebrew as root is extremely dangerous and no longer supported.
As Homebrew does not drop privileges on installation you would be giving all
build scripts full access to your system.

尝试执行如下操作来解决上述问题：
```
sudo chown -R $(whoami) /usr/local
sudo chown -R zhongyi /usr/local   // zhongyi 替换你自己的用户名
ls -ld /usr/local                  // 查看/usr/local这个目录的owner是否为当前用户，即当前用户是否有写入权限
brew install mongodb               // 不需要再用sudo，因为当前用户已经有权限写入/usr/local了
```

#### 2.配置MongoDB

（1）指定MongoDB进程读写数据的目录
```
mkdir -p /data/db
如果出现 permission denied提示 ，记得加上 sudo 命令：
sudo mkdir -p /data/db
```
（2）给 /data/db 文件夹赋予权限
```
sudo chown zhongyi /data/db
```
（3）添加环境变量
```
vim ~/.bash_profile或vim ~/.zshrc

export PATH=/usr/local/Cellar/mongodb/4.0.3_1/bin:$PATH

source ~/.bash_profile或source ~/.zshrc
```
#### 3.运行MongoDB

两个概念:
mongod 是用来连接到mongodb数据库服务器的，即服务器端。
mongo 是用来启动mongodb shell的，是mongodb的命令行客户端。

- mongod

> （1）PATH已正确设置，并且使用默认的数据目录（/data/db），使用以下命令运行：mongod  
> （2）指定数据目录：sudo mongod --dbpath=/data/db  
> （3）指定mongod执行文件所在的目录，如果 PATH 变量并不包含mongod执行文件所在目录，则可以使用以下命令：<path to binary>/mongod  
> （4）使用 Control+C 来关闭mongod进程  
> （5）有时mongoDb会因为一些错误而无法启动，这时就要对其进行修复：mongod --repair  

- mongo

> （1）连接mongodb服务端，终端输入命令：mongo  
> （2）查看当前所连接的数据库：db  
> （3）查询库、查询表：  
>      show dbs — 查询所有的数据库  
>      show collections — 查询当前数据库下的所有数据表  
> （4）建库和删库  
>      use myDB — 建立一个名为myDbs的数据库，当这个库存在时则是切换到这个数据库中去  
>      use myDB  
>      db.dropDatabase(); — 这两句是删除这个数据库  
> （5）建表和删表  
>      表操作都是要先到一个数据库中去，通过use方法  
>      db.myTable.insert({name:’ymdx’, age:30}); — 在mongodb中在插入数据时即创建了改表，此时创建的是名为myTable的数据表  
>      db.myTable.drop(); — 删除myTable这个数据表  
> （6）单表的增删改
>      db.myTable.insert({name:’zhangsan’, age:12});  — 新增  
>      db.myTable.update({name:’ymdx’},{$set:{age:18}})  — 修改，此处的操作相当于关系数据库中的 update myTable set age = 18 where name = ‘ymdx’  
>      db.myTable.remove({name:’ymdx'});  — 删除，此处相当于关系数据库中的 delete myTable where name = ‘ymdx’  
> （7）查询  
>      db.myTable.find(); — 查询myTable中的所有数据  
>      db.myTable.find().sort({age:1}) — 根据age升序  
>      db.myTable.find().count(); — 查询  
> （8）exit  

### 二、CentOS7下安装MongoDB  

#### 1.配置安装源  

vi /etc/yum.repos.d/mongodb-org-3.4.repo  
```
[mogodb-org]

name=MongoDB Repository

baseurl=http://mirrors.aliyun.com/mongodb/yum/redhat/7Server/mongodb-org/3.4/x86_64/

gpgcheck=0

enabled=1
```
#### 2.yum安装：yum install -y mongodb-org  
#### 3.启动MongoDB：service mongod start  
#### 4.客户端连接：mongo  
#### 5.测试：  
```
db.user.insertOne({name:'ymdx',age:'18'})  
db.user.findOne({name:'ymdx'})  
```
#### 6.配置远程连接：  
（1）service mongod status  
（2）vi /etc/mongod.conf  
（3）bindIp:127.0.0.1 修改为 bindIp:0.0.0.0  
（4）service mongod restart  
（5）防火墙开放 27017 端口  
```
sudo firewall-cmd --permanent --zone=public --add-port=27017/tcp  
sudo firewall-cmd --add-service=http --permanent  
firewall-cmd --reload  
```

