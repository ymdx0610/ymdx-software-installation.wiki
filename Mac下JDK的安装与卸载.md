### 安装  

1. 列出所有Java版本信息
```
/usr/libexec/java_home -V
```
2. 修改.bash_profile文件
```
cd ~
touch .bash_profile
vi .bash_profile
```
3. 配置JDK环境变量内容，并输入wq保存
```
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_191.jdk/Contents/Home
export PATH=$JAVA_HOME/bin:$PATH
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
```
4. 更新配置文件
```
source .bash_profile
```
5. 查看环境变量JDK版本
```
java -version
```

### 卸载  

```
sudo rm -fr /Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin
sudo rm -fr /Library/PreferencesPanes/JavaControlPanel.prefpane

ls /Library/Java/JavaVirtualMachines/
sudo rm -rf /Library/Java/JavaVirtualMachines/jdk1.8.0_191.jdk
```