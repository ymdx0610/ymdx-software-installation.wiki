- 到官网下载ActiveMQ安装包，[去下载](https://mirrors.edge.kernel.org/pub/software/scm/git/)
- 将下载好的安装包上传到服务器/usr/lcoal/src/  
- 创建安装目录：sudo mkdir /usr/local/git  
- 解压安装包：tar -zxvf git-2.9.5.tar.gz -C /usr/local/git/  
- 安装git  
```
1、git的依赖项
yum install curl-devel expat-devel gettext-devel openssl-devel zlib-devel
yum install gcc perl-ExtUtils-MakeMaker
2、cd git git-2.9.5  
3、编译并安装git：make && make install
4、查看是否安装成功：git -version
```
