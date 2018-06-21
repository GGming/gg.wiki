#  apt-get，是一条linux命令，适用于deb包管理式的操作系统，主要用于自动从互联网的软件仓库中搜索、安装、升级、卸载软件或操作系统。

## 第一步：安装gcc g++的依赖库

### #apt-get install build-essential  (安装g++软件包)

我们在ubuntu上编译程序

apt-get install build-essential这个包提供了很多编译相关的软件包,里面有:

dpkg-dev fakeroot g++ g++-4.6 libalgorithm-diff-perl

libalgorithm-diff-xs-perl libalgorithm-merge-perl

libdpkg-perl libstdc++6-4.6-dev libtimedate-perl

### #apt-get install libtool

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