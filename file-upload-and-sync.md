## 需求描述

- 文件上传到智能盒子
- 从盒子同步到云端
- 盒子和云端都提供浏览

## 架构设计

![file upload & sync.png](http://upload-images.jianshu.io/upload_images/2915464-315acf0169f1f98b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 相关细节

- [文件上传 nginx upload module](https://github.com/downgoon/hello-world/wiki/Nginx-upload-in-multipart-encoding)
- [文件同步 file-sync-using-rsync-and-inotify](https://github.com/downgoon/hello-world/wiki/file-sync-using-rsync-and-inotify)
- [目录浏览 nginx directory index/fancyindex](https://github.com/downgoon/hello-world/wiki/Nginx-Diretory-Index)