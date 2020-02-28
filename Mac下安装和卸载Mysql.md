> 一、卸载

先停止所有mysql有关进程。 打开控制台:依次输入以下命令
sudo rm /usr/local/mysql
sudo rm -rf /usr/local/mysql*
sudo rm -rf /Library/StartupItems/MySQLCOM
sudo rm -rf /Library/PreferencePanes/My*
vim /etc/hostconfig and removed the line MYSQLCOM=-YES-rm -rf ~/Library/PreferencePanes/My*

sudo rm -rf /Library/Receipts/mysql*
sudo rm -rf /Library/Receipts/MySQL*
sudo rm -rf /var/db/receipts/com.mysql.* 
    
> 二、安装

软件包：mysql-8.0.16-macos10.14-x86_64.dmg，[去下载](https://dev.mysql.com/downloads/)

> 三、错误及解决方法

1、错误信息
zsh: command not found: mysql
    
解决方法：
vi ~/.zshrc
export PATH=$PATH:/usr/local/mysql/bin
source ~/.zshrc

2、错误信息
Authentication plugin 'caching_sha2_password' cannot be loaded: dlopen(/usr/local/mysql/lib/plugin/caching_sha2_password.so, 2): image not found

解决方法：

查看版本信息：mysql --version
命令行登录：mysql -u root -p 
Enter password:devMysql&123

修改root账号密码：ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'devMysql&123';
> 四、添加配置文件

```
sudo vim /etc/my.cnf
```
```
[mysql]
# 设置mysql客户端默认字符集
default-character-set=utf8mb4

[mysqld]
# 设置3306端口
port = 3306
# 允许最大连接数
max_connections=200
# 服务端使用的字符集默认为8比特编码的latin1字符集
character-set-server=utf8mb4 
collation-server=utf8mb4_general_ci
# 创建新表时将使用的默认存储引擎
default-storage-engine=INNODB
innodb_buffer_pool_size=64M
performance_schema=Off
table_definition_cache=400
lower_case_table_names=1
max_allowed_packet=16M
# ONLY_FULL_GROUP_BY：select后面的列必须出现在group by中或者使用聚合函数
sql_mode=STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION

[client] 
default-character-set=utf8mb4
```

> 五、配置命令行启动／停止mysql服务
    
1、打开.bash_profile文件，如果没有请先创建
创建命令：touch .bash_profile
打开命令：open .bash_profile

2、在文件最后输入以下信息并保存：
alias mysqlstart='sudo /usr/local/mysql/support-files/mysql.server start'
alias mysqlstop='sudo /usr/local/mysql/support-files/mysql.server stop'
alias mysqlrestart='sudo /usr/local/mysql/support-files/mysql.server restart'

3、使配置生效
source .bash_profile

4、使用命令
启动:mysqlstart
停止:mysqlstop

注意：如果提示输入密码，请输入MAC管理员密码
    
    
> 六、Mac mysql 被 kill 后仍旧不断重启的解决办法

MAC OS查看端口占用情况 sudo lsof -i :3306

启动MySQL服务 sudo /usr/local/MySQL/support-files/mysql.server start
停止MySQL服务 sudo /usr/local/mysql/support-files/mysql.server stop
重启MySQL服务 sudo /usr/local/mysql/support-files/mysql.server restart

停用报 ERROR! MySQL server PID file could not be found!（kill -9 PID，又会马上重启进程）

主要是 LaunchDeamons 在令 mysqld 不断重启。。。 此处的 plist 文件，如果文件名不完全一致，可以直接 cd 到 /Library/LaunchDaemons/ 找到对应的 mysqld.plist 文件。

sudo launchctl unload -w /Library/LaunchDaemons/com.oracle.oss.mysql.mysqld.plist
sudo pkill mysqld

这样就不会再无限重启 mysqld 了。

