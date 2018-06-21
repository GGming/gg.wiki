#  apt-get，是一条linux命令，适用于deb包管理式的操作系统，主要用于自动从互联网的软件仓库中搜索、安装、升级、卸载软件或操作系统。

apt-get [选项] install（安装软件包）或者remove（卸载软件包）pkg1 [pkg2 ...]
apt-get [选项] source pkg1 [pkg2 ...]
apt-get 是一个下载安装软件包的简单命令行接口。 最常用的命令是 update(更新) 和install(安装)。

## 第一步：安装gcc g++的依赖库

### #apt-get install build-essential  (安装g++软件包，build-essential为软件库名称)

我们在ubuntu上编译程序

apt-get install build-essential这个包提供了很多编译相关的软件包,里面有:

dpkg-dev fakeroot g++ g++-4.6 libalgorithm-diff-perl

libalgorithm-diff-xs-perl libalgorithm-merge-perl

libdpkg-perl libstdc++6-4.6-dev libtimedate-perl

### #apt-get install libtool（安装gcc）



## 第二步：安装pcre依赖库

### #sudo apt-get update
### #sudo apt-get install libpcre3 libpcre3-dev

## 第三步： zlib依赖库

### #apt-get install zlib1g-dev
注意：此处为1g而非Lg

## 第四步：安装 ssl依赖库

### #apt-get install openssl

## 第五步：下载Nginx

### #wget http://nginx.org/download/nginx-1.13.0.tar.gz

## 第六步：解压Nginx
### tar -zxvf nginx-1.13.0.tar.gz

## 第七步：安装Nginx

### #cd nginx-1.13.0
### #./configure --prefix=/usr/local/nginx-1.13.0
### #make
### #sudo make install

## 第八步：启动nginx：

### #sudo /usr/local/nginx-1.13.0/sbin/nginx
注意：nginx会自动加载默认路径的配置文件,也可通过 -c /usr/local/nginx-1.13.0/conf/nginx.conf 手动指定配置文件路径

## 
**请使用apt-get update保持ubuntu源最新**