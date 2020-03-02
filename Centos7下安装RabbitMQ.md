版本：
- RabbitMQ：3.7.17
- Erlang：22.0

### 一、安装Erlang  
#### 1.网址  
- [erlang官网](http://www.erlang.org)  
- [下载地址](http://www.erlang.org/downloads)  

#### 2.yum在线安装
```
# 安装
yum -y install erlang
# 查看版本
erl -version
```

#### 3.基于软件包解压缩安装
- 下载  
```
mkdir -p /opt/download/erlang/
wget http://erlang.org/download/otp_src_22.0.tar.gz
```
- 解压  
```
mkdir -p /opt/app/erlang/
tar -xvf otp_src_22.0.tar.gz -C /opt/app/erlang/
```
- 安装配件  
```
yum install gcc glibc-devel make ncurses-devel openssl-devel autoconf
yum install unixODBC unixODBC-devel
```
- 进入解压目录，进行编译  
```
cd otp_src_21.2
./otp_build autoconf
./configure
make
make install
```
- 配置环境变量  
```
# erlang 默认安装路径 /usr/local/lib/erlang
# 编辑配置环境变量文件 
vi /etc/profile
# 配置内容如下
export ERLANG_HOME=/usr/local/lib/erlang
export PATH=$ERLANG_HOME/bin:$PATH
# 重新加载配置文件
source /etc/profile
# 查看版本
erl -version
```
- 验证erlang安装是否成功  
``` erl ```

#### 4.安装socat
``` 
yum install -y socat 
```

### 二、安装RabbitMQ
#### 1.[下载地址](https://www.rabbitmq.com/install-rpm.html#downloads)
#### 2.RPM方式安装
``` 
sudo rpm -Uvh https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.7.17/rabbitmq-server-3.7.17-1.el7.noarch.rpm 
```  
若网络慢，可先下载rpm包，然后安装：
``` 
sudo rpm -Uvh rabbitmq-server-3.7.17-1.el7.noarch.rpm 
```  

> warning: rabbitmq-server-3.7.17-1.el7.noarch.rpm: Header V4 RSA/SHA256 Signature, key ID 6026dfca: NOKEY  
error: Failed dependencies:  
erlang >= 20.3 is needed by rabbitmq-server-3.7.17-1.el7.noarch  

上述错误及解决方案：  
```
yum -y install epel-release
yum -y install socat
rpm -i --nodeps rabbitmq-server-3.7.17-1.el7.noarch.rpm
```

#### 3.systemctl命令操作RabbitMQ服务  
```
systemctl start rabbitmq-server
systemctl status rabbitmq-server
systemctl restart rabbitmq-server
# 设置为开机启动
systemctl enable rabbitmq-server
```
#### 4.开放端口  
```
# 增加rabbitMQ端口：5672
sudo firewall-cmd --add-port=5672/tcp --permanent
# 重新加载防火墙设置
sudo firewall-cmd --reload
```
#### 5.添加管理配置插件  
```
#安装web管理页面插件（先启动rabbitmq服务）：
rabbitmq-plugins enable rabbitmq_management
#开放端口
sudo firewall-cmd --add-port=15672/tcp --permanent
#重新加载防火墙配置
sudo firewall-cmd --reload
```

> 访问安装好的服务器下的rabbitmq  
http://172.16.49.135:15672/  
账号：guest  
密码：guest  
rabbitmq从3.3.0开始禁止使用guest/guest权限通过除localhost外的访问，此版本为3.7  
将回报User can only log in via localhost错误  
解决办法是新添加用户，设置角色权限，并配置远程访问，具体见下面配置  

### 三、RabbitMQ配置  
#### 1.添加用户  
```
# 添加用户
rabbitmqctl add_user admin 123456
# 设置用户角色
rabbitmqctl set_user_tags admin administrator
# tag（administrator，monitoring，policymaker，management）
# 设置用户权限(接受来自所有Host的所有操作)
rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
# 查看用户权限
rabbitmqctl list_user_permissions admin
```
#### 2.配置远程访问  
```
# 修改配置文件
sudo vi /etc/rabbitmq/rabbitmq.config 
# 保存以下内容
[
{rabbit, [{tcp_listeners, [5672]}, {loopback_users, ["admin"]}]}
].
```
#### 3.访问
http://172.16.49.135:15672/  
账号：admin  
密码：123456  

### 四、RabbitMQ常用命令  
```
# 添加用户
sudo rabbitmqctl add_user <username> <password>  
# 删除用户
sudo rabbitmqctl delete_user <username>  
# 修改用户密码
sudo rabbitmqctl change_password <username> <newpassword>  
# 清除用户密码（该用户将不能使用密码登陆，但是可以通过SASL登陆如果配置了SASL认证）
sudo rabbitmqctl clear_password <username> 
# 设置用户tags（相当于角色，包含administrator，monitoring，policymaker，management）
sudo rabbitmqctl set_user_tags <username> <tag>
# 列出所有用户
sudo rabbitmqctl list_users  
# 创建一个vhosts
sudo rabbitmqctl add_vhost <vhostpath>  
# 删除一个vhosts
sudo rabbitmqctl delete_vhost <vhostpath>  
# 列出vhosts
sudo rabbitmqctl list_vhosts [<vhostinfoitem> ...]  
# 针对一个vhosts给用户赋予相关权限；
sudo rabbitmqctl set_permissions [-p <vhostpath>] <user> <conf> <write> <read>  
# 清除一个用户对vhosts的权限；
sudo rabbitmqctl clear_permissions [-p <vhostpath>] <username>  
# 列出哪些用户可以访问该vhosts；
sudo rabbitmqctl list_permissions [-p <vhostpath>]   
# 列出用户访问权限；
sudo rabbitmqctl list_user_permissions <username>
# 调试消息的时候发现有些消息发出去了直接被丢弃了，但是也不知道怎么解决，这个时候其实可以打开log
rabbitmq-plugins list
rabbitmqctl enable rabbitmq_tracing
```

