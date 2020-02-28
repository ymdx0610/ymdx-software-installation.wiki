- 安装必要的软件包
```
yum -y install gcc gcc-c++ autoconf pcre pcre-devel make automake
yum -y install wget httpd-tools vim
```
- 构建学习目录
```
cd /opt
mkdir app download logs work backup
```

---

### Centos7配置静态IP

- 通过Mac终端进入VMware Fusion的vmnet8目录
``` cd /Library/Preferences/VMware\ Fusion/vmnet8 ```
- 查看nat.conf内容，获取本地网关地址和子网掩码
``` cat nat.conf ```
- 查看cat dhcpd.conf，获取虚拟机允许选择的静态ip地址范围
``` cat cat dhcpd.conf ```
- 获取DNS(在mac系统偏好设置—>网络—>DNS)
- 登录CentOS7，进入虚拟机的network-scripts目录
``` 
cd /etc/sysconfig/network-scripts 
su root
vim ifcfg-ens33
```
- 编辑ifcfg-ens33，内容如下：
```
TYPE="Ethernet"
PROXY_METHOD="none"
BROWSER_ONLY="no"
# 此项为修改后的设置，原值为dhcp
BOOTPROTO="static"
DEFROUTE="yes"
IPV4_FAILURE_FATAL="no"
IPV6INIT="yes"
IPV6_AUTOCONF="yes"
IPV6_DEFROUTE="yes"
IPV6_FAILURE_FATAL="no"
IPV6_ADDR_GEN_MODE="stable-privacy"
NAME="ens33"
UUID="db7e7297-0967-4c2c-a858-00edf376edab"
DEVICE="ens33"
ONBOOT="yes"
# 以下内容为根据实际添加的内容
IPADDR=172.16.49.131
GATEWAY=172.16.49.2
NETMASK=255.255.255.0
DNS1=192.168.0.1
DNS2=114.114.114.114
```
- 保存之后，重启服务使修改生效
``` service network restart ```
- 验证
```
ip addr
ping www.baidu.com
```