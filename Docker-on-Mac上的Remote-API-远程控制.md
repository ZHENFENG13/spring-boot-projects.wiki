## 问题描述

clone代码后，本地运行run.sh时出现了这个问题:

![run-error](https://raw.githubusercontent.com/ZHENFENG13/resource/master/images/2017-09-28/run-error.jpg)

```
Failed to execute goal com.spotify:docker-maven-plugin:0.3.258:build (default) on project my-blog: Exception caught: java.util.concurrent.ExecutionException: com.spotify.docker.client.shaded.javax.ws.rs.ProcessingException: org.apache.http.conn.HttpHostConnectException: Connect to localhost:2375 [localhost/127.0.0.1, localhost/0:0:0:0:0:0:0:1] failed: Connection refused (Connection refused) -> [Help 1]
```

## 解决办法

本地运行如下代码即可：

```
docker run -d -v /var/run/docker.sock:/var/run/docker.sock -p 2375:2375 bobrik/socat TCP4-LISTEN:2375,fork,reuseaddr UNIX-CONNECT:/var/run/docker.sock

```

## 原因

Docker提供了Remote API,可以通过REST接口进行Docker服务的控制,包括pull/push等所有操作,结果与本机的操作完全一样。
使用Docker Remote API可以通过脚本进行Docker集群的自动化控制。
但是在MacOS上的Docker on Mac(不是老版的Boot2Docker，这个设置有很大的不同)却没有提供相应的设置。
