[下载地址](https://maven.apache.org/download.cgi)

```
cd /usr/local/src
wget https://mirrors.tuna.tsinghua.edu.cn/apache/maven/maven-3/3.6.1/binaries/apache-maven-3.6.1-bin.tar.gz
mkdir -p /usr/local/maven
tar -zxvf apache-maven-3.6.1-bin.tar.gz -C /usr/local/maven/

# 配置环境变量，在'/etc/profile.d'目录中创建配置文件'maven.sh'
cd /etc/profile.d/
vim maven.sh
# 在'maven.sh'配置文件中添加以下配置：

# Apache Maven Environment Variables
# MAVEN_HOME for Maven 1 - M2_HOME for Maven 2
export M2_HOME=/usr/local/maven/apache-maven-3.6.1
export PATH=${M2_HOME}/bin:${PATH}

# 使'maven.sh'配置文件可执行，然后通过运行'source'命令加载配置
chmod +x maven.sh
source /etc/profile.d/maven.sh

# 检查Apache Maven版本
mvn --version
```
