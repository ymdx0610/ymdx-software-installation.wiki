## 一、下载JDK

### （1）下载地址
    https://www.oracle.com/technetwork/java/javase/downloads/index.html

### （2）历史版本（根据自己所需进行下载）
**Java Archive ... DOWNLOAD**

### （3）这里选择jdk-8u191-linux-x64.tar.gz这个版本
**Java SE Development Kit 8u191**

**下载后将jdk-8u191-linux-x64.tar.gz文件上传至服务器/usr/local/src路径下**

---

## 二、安装

### （1）创建安装目录
> mkdir /usr/local/java

### （2）解压至安装目录    
    cd /usr/local/src/
    tar -zxvf jdk-8u191-linux-x64.tar.gz -C /usr/local/java/

---

## 三、设置环境变量

### （1）打开配置文件：
> vim /etc/profile

### （2）在末尾添加如下配置：
    export JAVA_HOME=/usr/local/java/jdk1.8.0_191
    export JRE_HOME=${JAVA_HOME}/jre
    export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
    export PATH=${JAVA_HOME}/bin:$PATH

### （3）使新添加的环境变量生效
> source /etc/profile

### （4）检查安装是否成功
> java -version