此方法不需要下载代码，可直接通过共享在阿里云仓库的镜像进行部署，如果docker和docker-compose已经安装好，只需做以下修改即可：

原docker-compose.yml内容改为：

```
mysql:
  image: registry.cn-hangzhou.aliyuncs.com/13/blog_database
  expose: 
  - "3306"

myblog:
  image: registry.cn-hangzhou.aliyuncs.com/13/myblog
  ports:
   - 28080:8080
  links:
   - mysql

```

通过这种方式不需要在本地进行构建操作，大约能节省一分钟左右的构建时间，My Blog相关的两个镜像已经构建完成并且push到阿里云的镜像仓库，直接pull下来即可。