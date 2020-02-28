### 1、下载安装包（当前最新稳定版为3.2.6）
    cd /usr/local/src 
    wget http://download.redis.io/releases/redis-3.2.6.tar.gz

### 2、创建redis安装目录
    mkdir /usr/local/redis
    
### 3、解压安装包
    tar -zxvf /usr/local/src/redis-3.2.6.tar.gz -C /usr/local/redis/
    
### 4、yum安装gcc依赖
    yum install gcc
    遇到选择,输入y即可
    
### 5、跳转到redis解压目录下，编译安装
    cd /usr/local/redis/redis-3.2.6/
    make MALLOC=libc
    # 将/usr/local/redis/redis-3.2.6/src目录下的文件加到/usr/local/bin目录
    cd src && make install
    
### 6、测试是否安装成功
    cd /usr/local/redis/redis-3.2.6/src/
    ./redis-server
    # 这种启动方式需要一直打开窗口，不能进行其他操作，不太方便
    # 按 ctrl + c可以关闭窗口

### 7、以后台进程方式启动redis
    # （1）修改redis.conf文件
    vim /usr/local/redis/redis-3.2.6/redis.conf
    将 daemonize no 修改为 daemonize yes
    # （2）指定redis.conf文件启动
    ./redis-server /usr/local/redis/redis-3.2.6/redis.conf
    
### 8、关闭redis进程
    （1）查看redis进程：ps -aux | grep redis
    （2）使用kill命令杀死进程：kill -9 进程号
    
### 9、设置redis开机自启动
    （1）在/etc目录下新建redis目录：mkdir /etc/redis
    （2）将/usr/local/redis/redis-3.2.6/redis.conf 文件复制一份到/etc/redis目录下，并命名为6379.conf
        cp /usr/local/redis/redis-3.2.6/redis.conf /etc/redis/6379.conf
     (3) 将redis的启动脚本复制一份放到/etc/init.d目录下
        cp /usr/local/redis/redis-3.2.6/utils/redis_init_script /etc/init.d/redis   
     (4) 先切换到/etc/init.d目录下，然后执行自启命令
        cd /etc/init.d/
        chkconfig --add redis
        # 设置开机启动
        chkconfig redis on
        # 设置开机关闭
        chkconfig redis off
        
    （5）service redis does not support chkconfig 错误及解决办法
        vim /etc/init.d/redis
        在#!/bin/sh之后的第一行加入如下两行注释，保存退出
        # chkconfig: 2345 10 90 
        # Start and Stop redis
        
        再次执行chkconfig redis on命令，成功
### 10、直接以服务的形式启动和关闭redis
    （1）启动：service redis start
    （2）关闭：service redis stop
    
### 11、重启电脑，检查redis自启动是否生效
    （1）重启机器：reboot
    （2）查看redis进程：ps -aux | grep redis 或者 ps -ef | grep redis
    
### 13、设置客户端远程连接
    （1）vim /etc/redis/6379.conf
    （2）将bind 127.0.0.1注释掉，或者修改bind 0.0.0.0
    （3）开发6379端口
        a、查看已经开放的端口：firewall-cmd --list-ports
        b、开启端口：firewall-cmd --zone=public --add-port=6379/tcp --permanent
        c、重新载入防火墙的配置：firewall-cmd --reload
    （4）远程客户端连接命令：redis-cli -h 主机IP -p 端口号 -a "密码"
        
### 14、可能遇到的问题及解决办法
    问题一：执行命令 service redis start 报如下错误
    /var/redis/run/redis_6379.pid exists, process is already running or crashed
    解决办法：
    1、可用安装文件启动：redis-server /etc/redis/6379.conf
    2、软重启让系统自动恢复下就行了：shutdown -r now   
    
    问题二：当设置redis连接密码，即修改/etc/redis/6379.conf文件中的requirepass devRedis&123后，
    停止redis服务（service redis stop）报错
    解决办法：
    1、vim /etc/init.d/redis
    2、添加：AUTH="devRedis&123"
    3、修改停止服务脚本：$CLIEXEC -p $REDISPORT -a $AUTH shutdown