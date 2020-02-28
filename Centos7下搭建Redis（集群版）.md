原文参考：https://www.cnblogs.com/zhoujie/p/redis3.html

> 架构说明：

- 所有的redis节点彼此互联(PING-PONG机制),内部使用二进制协议优化传输速度和带宽.
- 节点的fail是通过集群中超过半数的节点检测失效时才生效.
- 客户端与redis节点直连,不需要中间proxy层.客户端不需要连接集群所有节点,连接集群中任何一个可用节点即可
- redis-cluster把所有的物理节点映射到[0-16383]slot上,cluster 负责维护node<->slot<->key
- Redis集群预分好16384个桶，当需要在 Redis 集群中放置一个 key-value 时，根据 CRC16(key) mod 16384的值，决定将一个key放到哪个桶中。

> 环境准备

Redis集群中要求奇数节点，所以至少要有三个节点，并且每个节点至少有一备份节点，所以至少需要6个redis服务实例。
这里演示的是我搭的生产环境redis集群，3台服务器，每台起3个服务，共9个节点
172.16.49.131、172.16.49.132、172.16.49.133（每台服务器redis三个端口号 7000～7002）

> 依赖包安装（主要是ruby，rubygems）

1.在线安装Ruby，安装的版本为2.0.0
- yum remove ruby
- yum install ruby
- ruby -v

2.添加ruby仓库
- gem sources -a http://mirrors.aliyun.com/rubygems/

3.安装RAM（RAM是一款RAM的命令行工具，可以使用RAM轻松安装，管理ruby版本）
- gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
curl -sSL https://get.rvm.io | bash -s stable

4.更新配置文件，使其立马生效
- source /etc/profile.d/rvm.sh

5.查看ruby版本
- rvm list known

6.安装指定版本
- ruby install 2.6

7.查看安装的版本
- ruby -v
- gem -v

> 搭建Redis集群

1.准备目录结构
- 三台机器一样，建立如下目录结构：$ mkdir -p /usr/local/redis/redis-cluster/{7000,7001,7002}
- 分别进入每个端口目录创建配置文件：$ cd /usr/local/redis/redis-cluster/7000 && touch redis.conf

2.redis.conf内容及解释
```
# 端口7000,7001,7002，与目录对应  
port 7000
# 默认ip为127.0.0.1，需要改为其他节点机器可访问的ip，否则创建集群时无法访问对应的端口，无法创建集群
bind 172.16.49.131
# 密码
masterauth devRedis&123
requirepass devRedis&123
# redis后台运行
daemonize yes
# 开启集群
cluster-enabled yes
# 集群的配置，配置文件首次启动自动生成 7000，7001，7002
cluster-config-file nodes_7000.conf
# 请求超时，默认15秒，可自行设置
cluster-node-timeout 8000
# 开启aof持久化模式，每次写操作请求都追加到appendonly.aof文件中
appendonly yes
# 每次有写操作的时候都同步
appendfsync always
# redis服务日志
logfile "/data/redis/logs/redis.log"
# pidfile文件对应7000，7001，7002
pidfile /var/run/redis_7000.pid
```

3.创建日志路径
```
$ mkdir -p /data/redis/logs/
```

4.创建启动／关闭shell脚本
$ mkdir -p /home/ymdx/myshell/
- 每个服务器上写一个启动脚本start-redis.sh：
```
for((i=0;i<3;i++)); 
do /usr/local/bin/redis-server /usr/local/redis/redis-cluster/700$i/redis.conf; 
done
```
- 每个服务器上写一个启动脚本stop-redis.sh：
```
for((i=0;i<=2;i++));
 do /usr/local/bin/redis-cli -c -h 172.16.49.131 -p 700$i shutdown; 
done
```

5.启动每台机器的三个redis服务节点
- cd /home/ymdx/myshell/
- ./start-redis.sh
- ps -ef|grep redis # 查看redis状态
- ./stop-redis.sh # 关闭

这一步操作完成，只是启动了9个单独的redis服务，它们还不是一个集群

6.构建集群环境
Redis官方提供了redis-trib.rb这个工具，就在解压目录的src目录中，在其中一台（如172.16.49.131这台机器）执行：
```
cd /usr/local/redis/redis-3.2.6/src
./redis-trib.rb create --replicas 1 172.16.49.131:7000 172.16.49.131:7001 172.16.49.131:7002 172.16.49.132:7000 172.16.49.132:7001 172.16.49.132:7002 172.16.49.133:7000 172.16.49.133:7001 172.16.49.133:7002
```

> 错误及解决之道：

- 如果构建集群环境的过程出现无法外部连接其它机器的redis，可能是因为防火墙的设置原因，尝试使用：sudo iptables -F
- 在重启机器，重新构建集群环境的过程中，可能由于上一次生成dump.rdb等文件的原因导致无法正常启动，此时尝试执行如下命令，清除上一次自动生成的文件：
```
cd /home/ymdx/myshell/
rm -rf appendonly.aof dump.rdb nodes_700*
```
- 缺少redis和ruby的接口

```
/home/cmfchina/ruby/lib/ruby/site_ruby/2.6.3/rubygems/core_ext/kernel_require.rb:55:in `require': cannot load such file -- redis (LoadError)
from /home/cmfchina/ruby/lib/ruby/site_ruby/2.6.3/rubygems/core_ext/kernel_require.rb:55:in `require' 
from ./redis-trib.rb:25:in`<main>'

依赖下载地址：https://rubygems.org/gems/redis/ 
解决方案：gem install redis -v 3.2.2
```

