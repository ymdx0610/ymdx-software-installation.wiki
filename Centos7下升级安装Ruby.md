> 1.在线安装Ruby，安装的版本为2.0.0
- yum remove ruby  
- yum install ruby
- ruby -v

> 2.添加ruby仓库
　
- gem sources -a http://mirrors.aliyun.com/rubygems/

> 3.安装RAM（RAM是一款RAM的命令行工具，可以使用RAM轻松安装，管理ruby版本）

- gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
- curl -sSL https://get.rvm.io | bash -s stable

> 4.更新配置文件，使其立马生效

- source /etc/profile.d/rvm.sh

> 5.查看ruby版本

- rvm list known

> 6.安装指定版本

- ruby install 2.6

> 7.查看安装的版本

- ruby -v
- gem -v

