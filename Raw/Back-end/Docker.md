[TOC]

# 安装Docker

Docker 分为 CE 和 EE 两大版本。CE 即社区版（免费，支持周期 7 个月），EE 即企业版，强调安全，付费使用，支持周期 24 个月。

Docker CE 分为 `stable` `test` 和 `nightly` 三个更新频道。

官方网站上有各种环境下的 [安装指南](https://docs.docker.com/install/)，这里主要介绍 Docker CE 在 CentOS上的安装。

## CentOS安装Docker

Docker CE 支持 64 位版本 CentOS 7，并且要求内核版本不低于 3.10， CentOS 7 满足最低内核的要求，所以我们在CentOS 7安装Docker。

## 卸载（可选）

如果之前安装过旧版本的Docker，可以使用下面命令卸载：

    yum remove docker \
                      docker-client \
                      docker-client-latest \
                      docker-common \
                      docker-latest \
                      docker-latest-logrotate \
                      docker-logrotate \
                      docker-selinux \
                      docker-engine-selinux \
                      docker-engine \
                      docker-ce

## 安装docker

首先需要大家虚拟机联网，安装yum工具

```shell
yum install -y yum-utils \
           device-mapper-persistent-data \
           lvm2 --skip-broken
```

然后更新本地镜像源：

```shell
# 设置docker镜像源
yum-config-manager \
    --add-repo \
    https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
    
sed -i 's/download.docker.com/mirrors.aliyun.com\/docker-ce/g' /etc/yum.repos.d/docker-ce.repo

yum makecache fast
```

然后输入命令：

```shell
yum install -y docker-ce
```

docker-ce为社区免费版本。稍等片刻，docker即可安装成功。

通过命令启动docker：

```shell
systemctl start docker  # 启动docker服务

systemctl stop docker  # 停止docker服务

systemctl restart docker  # 重启docker服务
```

然后输入命令，可以查看docker版本：

    docker -v

## 配置镜像加速

配置镜像：毫秒镜像

    vim /etc/docker/daemon.json

    {
      "registry-mirrors": ["https://docker.1ms.run"]
    }

# docker操作

## 常用命令集

| 命令     | 说明                 | 例子                                                |    |
| ------ | ------------------ | ------------------------------------------------- | :- |
| images | 查看镜像               | docker images                                     |    |
| ps     | 查看全部容器             | docker ps -a                                      |    |
| logs   | 查看日志并持续跟踪          | docker logs <容器名> -f                              |    |
| search | 搜索                 | docker search <镜像名>                               |    |
| rmi    | 删除镜像               | docker rmi <镜像ID或镜像名>                             |    |
| rm     | 删除容器               | docker rm <容器ID或容器名>                              |    |
| pull   | 拉取                 | docker pull <镜像名:标签>                              |    |
| push   | 上传                 | docker push <镜像名:标签>                              |    |
| save   | 保存到本地              | docker save -o <镜像名>.tar <镜像名:标签>                 |    |
| load   | 导入                 | docker load -i <镜像名>.tar                          |    |
| run    | 用镜像创建容器并在后台运行，端口映射 | docker run --name <容器名> -p <主机端口>:<容器端口> -d <镜像名> |    |
| exec   | 进入容器创建标准终端执行命令     | docker exec -it <容器名> <命令>                        |    |
| exit   | 退出容器               | exit                                              |    |
| stop   | 停止容器               | docker stop <容器名>                                 |    |
| start  | 启动容器               | docker start <容器名>                                |    |
| build  | 构建镜像               | docker build -t <镜像名> <目录                         | .> |
| ...    | ...                | ...                                               |    |

## 操作数据卷

| 命令      | 说明      | 例子                           |
| ------- | ------- | ---------------------------- |
| create  | 创建      | docker volume create <数据卷名>  |
| inspect | 显示详细信息  | docker volume inspect <数据卷名> |
| ls      | 显示所有    | docker volume ls             |
| prune   | 删除所有未使用 | docker volume prune          |
| rm      | 删除指定    | docker volume rm  <数据卷名>     |
| ...     | ...     | ...                          |

## 容器上挂载数据卷

```shell
# 用镜像创建容器挂载数据卷并在后台运行，端口映射
docker run --name <容器名> -p <主机端口>:<容器端口> -v <数据卷名>:<容器内部目录> -d <镜像名>
```

## 容器上挂载宿主机目录/文件

```shell·
# 用镜像创建容器挂载宿主机目/文件录并在后台运行，端口映射
docker run --name <容器名> -p <主机端口>:<容器端口> -v <宿主机目录/文件>:<容器内部目录/文件> -d <镜像名>
```

## 自定义镜像指令

> DockerFile文件例子

    # 指定基础镜像
    FROM eclipse-temurin:17-jre-alpine
    # 复制文件
    COPY ./docker-demo.jar /tmp/app.jar
    # 暴露端口
    EXPOSE 8090
    # 入口，java项目的启动命令
    ENTRYPOINT java -jar /tmp/app.jar

```shell
#.表示当前目录
docker build -t javaweb:1.0 .
```

| 指令         | 说明                         | 例子                          |
| ---------- | -------------------------- | --------------------------- |
| FROM       | 指定基础镜像                     | FROM centos:6               |
| ENV        | 设置环境变量，可在后面指令使用            | ENV key value               |
| COPY       | 拷贝本地文件到镜像的指定目录             | COPY ./mysql-5.7.rpm /tmp   |
| RUN        | 执行Linux的shell命令，一般是安装过程的命令 | RUN yum install gcc         |
| EXPOSE     | 指定容器运行时监听的端口，是给镜像使用者看的     | EXPOSE 8080                 |
| ENTRYPOINT | 镜像中应用的启动命令，容器运行时调用         | ENTRYPOINT java -jar xx.jar |

## DockerCompose

> run指令转为yaml

### 下载

Linux下需要通过命令下载：

```shell
# 安装
curl -L https://github.com/docker/compose/releases/download/1.23.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
```

上传到`/usr/local/bin/`目录也可以。

### 修改文件权限

修改文件权限：

```shell
# 修改权限
chmod +x /usr/local/bin/docker-compose
```

### Base自动补全命令：

```shell
# 补全命令
curl -L https://raw.githubusercontent.com/docker/compose/1.29.1/contrib/completion/bash/docker-compose > /etc/bash_completion.d/docker-compose
```

如果这里出现错误，需要修改自己的hosts文件：

```shell
echo "199.232.68.133 raw.githubusercontent.com" >> /etc/hosts
```

### 常用命令

| 命令      | 说明  | 例子                                 |
| ------- | --- | ---------------------------------- |
| up      | 组运行 | docker-compose up -d               |
| restart | 组重启 | docker-compose restart <服务名> <服务名> |
| ...     | ... | ...                                |

# Docker镜像仓库

搭建镜像仓库可以基于Docker官方提供的DockerRegistry来实现。

官网地址：<https://hub.docker.com/_/registry>

## 简化版镜像仓库

Docker官方的Docker Registry是一个基础版本的Docker镜像仓库，具备仓库管理的完整功能，但是没有图形化界面。

搭建方式比较简单，命令如下：

```shell
docker run -d \
    --restart=always \
    --name registry	\
    -p 5000:5000 \
    -v registry-data:/var/lib/registry \
    registry
```

命令中挂载了一个数据卷registry-data到容器内的/var/lib/registry 目录，这是私有镜像库存放数据的目录。

访问<http://YourIp:5000/v2/_catalog> 可以查看当前私有镜像服务中包含的镜像

## 带有图形化界面版本

使用DockerCompose部署带有图象界面的DockerRegistry，命令如下：

```yaml
version: '3.8'
services:
  registry:
    image: registry:2
    container_name: registry
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - ./registry-data:/var/lib/registry
    # 只保留最必要的配置
    environment:
      REGISTRY_STORAGE_DELETE_ENABLED: "true"

  registry-ui:
    image: joxit/docker-registry-ui:1.5-static
    container_name: registry-ui
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      REGISTRY_URL: "http://registry:5000"
      SHOW_CATALOG_NB_TAGS: "true"
    depends_on:
      - registry
```

## 配置Docker信任地址

我们的私服采用的是http协议，默认不被Docker信任，所以需要做一个配置：

```shell
# 打开要修改的文件
vi /etc/docker/daemon.json
# 添加内容：
"insecure-registries":["http://localhost:8080"]
# 重加载
systemctl daemon-reload
# 重启docker
systemctl restart docker
```

## 打包发到私有仓

```shell
# 打包本地镜像
docker  tag nginx:latest <ip>:<port>/<镜像名>:<版本>
# 推送
docker push <ip>:<port>/<镜像名>:<版本>
# 拉取
docker pull <ip>:<port>/<镜像名>:<版本>
```

