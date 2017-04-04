# centos, mac, ubuntu 安装包概述

三个主流平台安装包：

|平台 |  安装包后缀 | 包安装 | 包管理工具
|-----|------| ---- |-----|
|centos|  .rpm | rpm -ivh XXX.rpm  | yum install XXX |
| ubuntu | .deb | dpkg -i XXX.deb | apt-get install XXX |
| Mac | .pkg | 双击安装 pkgutil --pkg-info XXX 查看 | brew install XXX |

一个案例，就是 ``osquery`` 提供了各个平台的包：
https://osquery.io/downloads/

- osquery on mac

![osquery on mac.png](http://upload-images.jianshu.io/upload_images/2915464-d447485eceb3c52d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- osquery on centos

![osquery on centos.png](http://upload-images.jianshu.io/upload_images/2915464-6366c3777183065c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- osquery on ubuntu


![osquery on ubuntu.png](http://upload-images.jianshu.io/upload_images/2915464-325093108c017495.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)