#### 一、安装

> 1、系统环境及安装包版本

    操作系统：Centos 7.4
    
    mysql数据库版本：mysql8.0.16
    
> 2、卸载系统自带的mariadb-lib

    rpm -qa|grep mariadb
    sudo rpm -e mariadb-libs-5.5.56-2.el7.x86_64 --nodeps

> 3、到[mysql官网](http://www.mysql.com)下载最新版mysql的rpm集合包

    mysql-8.0.16-2.el7.x86_64.rpm-bundle.tar

> 4、上传mysql-8.0.11-1.el7.x86_64.rpm-bundle.tar到linux服务器/usr/local/src路径，并解压缩

    # cd /usr/local/src
    # mkdir mysql-8.0.16
    # tar xvf mysql-8.0.16-2.el7.x86_64.rpm-bundle.tar -C mysql-8.0.16
    # cd mysql-8.0.16
    # ls
    mysql-community-client-8.0.16-2.el7.x86_64.rpm  mysql-community-devel-8.0.16-2.el7.x86_64.rpm            mysql-community-libs-8.0.16-2.el7.x86_64.rpm         mysql-community-server-8.0.16-2.el7.x86_64.rpm
    mysql-community-common-8.0.16-2.el7.x86_64.rpm  mysql-community-embedded-compat-8.0.16-2.el7.x86_64.rpm  mysql-community-libs-compat-8.0.16-2.el7.x86_64.rpm  mysql-community-test-8.0.16-2.el7.x86_64.rpm

> 5、其中最简单的安装mysql-server服务，只需要安装如下4个软件包即可，可以使用rpm -ivh命令进行安装

    # sudo rpm -ivh mysql-community-common-8.0.16-2.el7.x86_64.rpm
    # sudo rpm -ivh mysql-community-libs-8.0.16-2.el7.x86_64.rpm --（依赖于common）
    # sudo rpm -ivh mysql-community-client-8.0.16-2.el7.x86_64.rpm --（依赖于libs）
    # sudo rpm -ivh mysql-community-server-8.0.16-2.el7.x86_64.rpm --（依赖于client、common）

    最后一步错误：
    warning: mysql-community-server-8.0.16-2.el7.x86_64.rpm: Header V3 DSA/SHA1 Signature, key ID 5072e1f5: NOKEY
    error: Failed dependencies:
            libaio.so.1()(64bit) is needed by mysql-community-server-8.0.16-2.el7.x86_64
            libaio.so.1(LIBAIO_0.1)(64bit) is needed by mysql-community-server-8.0.16-2.el7.x86_64
            libaio.so.1(LIBAIO_0.4)(64bit) is needed by mysql-community-server-8.0.16-2.el7.x86_64
            
    解决办法：
    # yum install libaio
    # sudo rpm -ivh mysql-community-server-8.0.16-2.el7.x86_64.rpm
    
> 6、初始化mysql数据库

    # sudo mysqld --initialize  //该命令会在/var/log/mysqld.log生成随机密码

> 7、修改mysql数据库目录的所属用户及其所属组，然后启动mysql数据库

    # sudo chown -R mysql:mysql /var/lib/mysql
    # systemctl start mysqld.service
    
> 8、根据第6步中的密码，更改root用户的密码，新版的mysql必须先修改root用户的密码，否则登录后是不能执行任何命令
    
    # grep 'temporary password' /var/log/mysqld.log
    
    2019-06-17T09:20:44.146971Z 5 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: ;Pa,abQ6lesq
    
    # mysql_secure_installation  //根据提示修改root用户密码
    
    或者用临时密码登录mysql后直接修改：
    # mysql -u root -p
    # use mysql;
    # alter user 'root'@'localhost' identified by 'devMysql@123';
    
> 9、安装完成，接下来既可以正常操作mysql
    # mysql -uroot -pdevMysql@123
    
    mysql> show databases;
    +--------------------+
    | Database           |
    +--------------------+
    | information_schema |
    | mysql              |
    | performance_schema |
    | sys                |
    +--------------------+
    4 rows in set (0.00 sec)
    
    mysql> exit
    Bye

#### 二、卸载

> 1、首先查看mysql的安装情况
    
    # rpm -qa|grep -i mysql
    
    显示之前安装了：
    mysql-community-common-8.0.16-2.el7.x86_64
    mysql-community-client-8.0.16-2.el7.x86_64
    mysql-community-server-8.0.16-2.el7.x86_64
    mysql-community-libs-8.0.16-2.el7.x86_64
    
> 2、开始卸载

    # yum remove mysql-community mysql-community-server mysql-community-libs mysql-community-common
    
> 3、检查卸载残余

    检查是否卸载干净：# rpm -qa |grep -i mysql

> 4、清理文件

    查看mysql文件目录：# find / -name mysql
    
    /var/lib/mysql
    /var/lib/mysql/mysql
    /etc/selinux/targeted/active/modules/100/mysql

    删除掉该文件：# rm -rf /var/lib/mysql，依次将所有mysql相关文件删除掉。
    
    注意：卸载后/etc/my.cnf不会删除，需要进行手工删除
    # rm -rf /etc/my.cnf
    
#### 三、设置允许外部访问

> 1、登进MySQL

    # mysql -uroot -pdevMysql@123

> 2、输入以下语句，进入mysql库:
    
    # use mysql;

> 3、执行如下命令

    # CREATE USER 'root'@'%' IDENTIFIED BY 'devMysql@123';

    # GRANT ALL PRIVILEGES ON *.* TO 'root'@'%'WITH GRANT OPTION;
    
    # ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'devMysql@123';
    
    # FLUSH PRIVILEGES;
    
    FLUSH PRIVILEGES；这个命令本质上的作用是：
    将当前user和privilige表中的用户信息/权限设置从mysql库(MySQL数据库的内置库)中提取到内存里。
    MySQL用户数据和权限有修改后，希望在"不重启MySQL服务"的情况下直接生效，那么就需要执行这个命令。
    通常是在修改ROOT帐号的设置后，怕重启后无法再登录进来，那么直接flush之后就可以看权限设置是否生效。
    而不必冒太大风险。
    
> 4、退出mysql登录

    # exit 
> 5、重启mysql服务

    $ systemctl restart mysqld.service
    
> 6、如果还连接不上

    通过以上操作后，依然无法连接上，问题可能出在了防火墙上。
    
    （1）MySQL部署在实体服务器上解决方案如下：
    a.开放MySQL的端口号，默认端口号是3306。
    b.直接关闭防火墙（慎重操作，不建议。当然测试玩的话就随意了。。。。）
    
    （2）MySQL部署在云计算机上的方案如下：
    a.以阿里云为例，找到实例，设置安全组，开放端口号即可。

#### 四、启动／停止／重启命令
    
    查看mysql运营状态：
    （1）netstat -tulpn | grep 3306
    （2）ps -ef | grep mysqld
    （3）systemctl status mysqld
    
    启动mysql
    $ systemctl start mysqld.service
    
    关闭mysql
    $ systemctl stop mysqld.service
    
    重启mysql
    $ systemctl restart mysqld.service
    