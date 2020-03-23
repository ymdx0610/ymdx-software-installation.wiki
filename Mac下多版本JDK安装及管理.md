> Mac的JDK都是安装到一个指定目录的：/Library/Java/JavaVirtualMachines/，因此可以在这个目录下查看自己安装的所有JDK。  

```
# 列出所有Java版本信息
$ /usr/libexec/java_home -V
```

### 安装各个版本的JDK

### 修改配置文件
```
$ vim ~/.bash_profile

## 添加如下配置
export JAVA_7_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home
export JAVA_8_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_241.jdk/Contents/Home
export JAVA_9_HOME=/Library/Java/JavaVirtualMachines/jdk-9.0.4.jdk/Contents/Home
export JAVA_11_HOME=/Library/Java/JavaVirtualMachines/jdk-11.0.6.jdk/Contents/Home
export JAVA_13_HOME=/Library/Java/JavaVirtualMachines/jdk-13.0.2.jdk/Contents/Home
export JAVA_14_HOME=/Library/Java/JavaVirtualMachines/jdk-14.jdk/Contents/Home

export PATH=$JAVA_HOME/bin:$PATH
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar

# 默认JDK为JDK8
export JAVA_HOME=$JAVA_8_HOME

# alias命令动态切换JDK版本
alias jdk7="export JAVA_HOME=$JAVA_7_HOME"
alias jdk8="export JAVA_HOME=$JAVA_8_HOME"
alias jdk9="export JAVA_HOME=$JAVA_9_HOME"
alias jdk11="export JAVA_HOME=$JAVA_11_HOME"
alias jdk13="export JAVA_HOME=$JAVA_13_HOME"
alias jdk14="export JAVA_HOME=$JAVA_14_HOME"

$ source  ~/.bash_profile
```

### 查看当前版本号
```
java -version
```

### 切换版本号
执行```jdk8```、```jdk11```、```jdk13```，配合```java -version```测试JDK版本切换是否正常