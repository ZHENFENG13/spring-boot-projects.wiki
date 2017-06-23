# 依赖环境

## JDK8
在命令行下输入：java -version 进行查看，如果您还没有JDK8环境，请点击[这里](https://www.baidu.com/s?ie=utf-8&f=8&rsv_bp=0&rsv_idx=1&tn=baidu&wd=安装jdk8)

## Maven
需要使用Maven进行打包构建

## Docker
简化配置、提高开发效率、隔离应用、快速部署等优点，使得容器技术为广大开发、运维人员提供便利，[安装Docker环境](https://github.com/ZHENFENG13/My-Blog/wiki/1.1-安装Docker环境)<br/>


## docker-compose
Docker Compose是一个用来定义和运行复杂应用的Docker工具，在本项目中主要做的是多容器管理及部署，[安装docker-compose](https://github.com/ZHENFENG13/My-Blog/wiki/1.2-%E5%AE%89%E8%A3%85docker-compose)<br/>

# 下载项目

目录结构如下：
```
myblog
    ├── mysql
    ├── src
         ├── main/docker
         ├── main/java
         └── main/resources
    ├── docker-compose.yml
    ├── pom.xml
    └── run.sh
```
对应为：
```
项目名称
    ├── 打包mysql镜像的Dockerfile文件及相关脚本
    ├── src
         ├── 打包myblog镜像的Dockerfile文件及相关脚本
         ├── java代码
         └── 配置文件及网站静态资源
    ├── docker-compose模板文件
    ├── pom文件
    └── 启动脚本
```

# 使用脚本启动

首先启动docker，然后运行启动脚本<br/>
```sh run.sh```<br/>
启动成功后即可访问<br/>
首页地址如:```http://localhost:28080```,后台地址如:```http://localhost:28080/admin```<br/>
默认账密：admin 123456<br/>

# 查看日志
```docker-compose logs -f```

