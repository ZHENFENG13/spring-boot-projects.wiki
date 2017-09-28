# 关于此次#3.1.1更新
收到朋友们的一些反馈，有些朋友对docker可能不是特别熟悉，因此将docker相关的文件放到docker-extension中作为一个组件而不是必要的目录，将整个目录结构优化了一次，想要使用docker相关功能的可以用docker方式部署，但是对于大多数朋友来说，还是习惯于使用jar包部署，考虑至此，重新修改了部分配置文件，使得方式的选择更加灵活。

# 下载项目
```
# 进入磁盘目录，如/data

cd /data

git clone https://github.com/ZHENFENG13/My-Blog.git
```

目录结构如下：

```
myblog
    ├── docker-extension
         ├── my-blog
         ├── mysql
         ├── docker-compose.yml
         └── run.sh
    ├── src
         ├── main/java
         └── main/resources
    ├── pom.xml
    └── my-blog.sh
```

对应为：

```
myblog
    ├── docker扩展目录
         ├── myblog镜像
         ├── mysql镜像
         ├── docker-compose配置文件
         └── docker方式启动脚本
    ├── src
         ├── java代码
         └── 配置文件及网站静态资源
    ├── pom.xml
    └── 非docker方式启动脚本
```

# 部署方式

有docker启动和jar包启动两种方式，默认为jar包启动。

确认基础环境搭建完成之后，即可进行部署，详见[基础环境](https://github.com/ZHENFENG13/My-Blog/wiki/1.0-%E5%9F%BA%E7%A1%80%E7%8E%AF%E5%A2%83)。

# jar包启动my-blog(默认)

- 导入数据库文件，docker-extension/mysql/schema.sql

- 修改配置文件中的mysql地址和账密，默认为localhost:3306,修改为你的地址即可，配置文件路径为：main/resources/application-default.properties

```
# 修改脚本执行权限
chmod +x my-blog.sh

#启动mysql
sh -x my-blog.sh start

```

启动成功后即可访问<br/>
首页地址:```http://localhost:8080```<br/>
后台地址:```http://localhost:8080/admin```<br/>
默认账密：admin 123456<br/>

# docker启动my-blog(docker)

```
#进入docker目录
cd docker-extension

#权限
chmod +x run.sh

#启动
sh -x run.sh

#重启
docker-compose restart

```

启动成功后即可访问<br/>
首页地址:```http://localhost:28080```<br/>
后台地址:```http://localhost:28080/admin```<br/>
默认账密：admin 123456<br/>

mac上运行run.sh脚本时报错,可以参考一下这篇文章：[Docker on Mac上的Remote API 远程控制](https://github.com/ZHENFENG13/My-Blog/wiki/Docker-on-Mac%E4%B8%8A%E7%9A%84Remote-API-%E8%BF%9C%E7%A8%8B%E6%8E%A7%E5%88%B6)