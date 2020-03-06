> 安装编译工具及库文件  

``` 
yum -y install make zlib zlib-devel gcc-c++ libtool  openssl openssl-devel 
```

> 安装 PCRE  

PCRE 作用是让 Nginx 支持 Rewrite 功能。  

1、下载 PCRE 安装包，下载地址：http://jaist.dl.sourceforge.net/project/pcre/pcre/  
``` 
$ yum -y install wget  

$ cd /usr/download/
$ wget http://downloads.sourceforge.net/project/pcre/pcre/8.44/pcre-8.44.tar.gz
```
2、解压安装包:  
``` 
tar zxvf pcre-8.35.tar.gz
``` 
3、进入安装包目录  
``` 
$ cd pcre-8.35  
``` 
4、编译安装  
``` 
$ ./configure
$ make && make install
``` 
5、查看pcre版本  
``` 
$ pcre-config --version
``` 

> 安装 Nginx  

1、下载 Nginx，下载地址：http://nginx.org/download/nginx-1.9.9.tar.gz  
``` 
$ cd /opt/download/
$ wget http://nginx.org/download/nginx-1.9.9.tar.gz 
```

2、解压安装包到路径/opt/app/nginx  
``` 
$ tar -zxvf nginx-1.9.9.tar.gz -C /opt/app
$ mv nginx-1.9.9 nginx
``` 
3、进入安装包目录  
``` 
$ cd nginx-1.6.2
``` 
4、编译安装  
``` 
$ ./configure --prefix=/opt/app/nginx --with-http_stub_status_module --with-http_ssl_module --with-pcre=/usr/local/src/pcre-8.44  
$ make
$ make install
``` 
5、查看nginx版本  
``` 
$ /opt/app/nginx/sbin/nginx -v
``` 

> Nginx 配置  

配置nginx.conf  
```
# 根据需要进行配置
vim /opt/app/nginx/conf/nginx.conf  

# 查看配置
cat /opt/app/nginx/conf/nginx.conf  

# 检查配置文件nginx.conf的正确性  
/opt/app/nginx/sbin/nginx -t
```

> 启动Nginx
``` 
/opt/app/nginx/sbin/nginx  
```

> Nginx 其他命令  
``` 
# 重新载入配置文件
/opt/app/nginx/sbin/nginx -s reload   
# 重启 Nginx         
/opt/app/nginx/sbin/nginx -s reopen    
# 停止 Nginx        
/opt/app/nginx/sbin/nginx -s stop              
```


