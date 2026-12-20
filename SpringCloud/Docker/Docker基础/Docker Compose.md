![](G:\SpringCloud\assets\什么是Docker Compose.png)

# Docker Compose 讲解

## 一、核心概念

Docker Compose 是用来**编排多个关联容器**的工具。

> 以前：部署项目，需要手动敲多条`docker run`命令，依次启动 MySQL、Redis、Nginx、后端服务，还要自己处理网络、挂载，一旦机器重装，命令全部要重新敲，很麻烦。 Compose：把所有容器的配置，全部写在一个 `docker-compose.yml` YAML 文件里。**一条命令，完成全部容器的创建、启动；一条命令，全部停止删除**。

两个核心名词：

1. **Project（项目）**：一个 `docker-compose.yml` 文件就代表一个项目，里面包含一组相关服务。
2. **Service（服务）**：yml 里`services`下面每一项就是一个服务，对应一个容器。比如 mysql 服务、nginx 服务。

![](G:\SpringCloud\assets\docker-compose.yml模板文件.png)

## 二、docker run 和 compose yml 的对照（第二张图）

左边是传统 `docker run` 长命令启动 mysql

```bash
docker run -d \
--name mysql \
-p 3306:3306 \
-e TZ=Asia/Shanghai \
-e MYSQL_ROOT_PASSWORD=123 \
-v ./mysql/data:/var/lib/mysql \
-v ./mysql/conf:/etc/mysql/conf.d \
-v ./mysql/init:/docker-entrypoint-initdb.d \
--network hmall
mysql
```

右边是等价的 `docker-compose.yml`

```yml
version: "3.8"
services:
  mysql:
    image: mysql
    container_name: mysql
    ports:
      - "3306:3306"
    environment:
      TZ: Asia/Shanghai
      MYSQL_ROOT_PASSWORD: 123
    volumes:
      - "./mysql/conf:/etc/mysql/conf.d"
      - "./mysql/data:/var/lib/mysql"
      - "./mysql/init:/docker-entrypoint-initdb.d"
    networks:
      - hmall
```

✅ 一一对应关系：

- `image`：镜像名称，对应 docker run 最后面的 mysql
- `container_name`：容器名字，对应`--name mysql`
- `ports`：端口映射，对应`-p`
- `environment`：环境变量，对应`-e`
- `volumes`：数据卷 / 目录挂载，对应`-v`
- `networks`：加入自定义网络，对应`--network`

> 本质：yml 就是把多条 docker run 参数，写成配置文件，不再手动敲长命令。 如果项目需要 mysql、redis、nginx、后端服务，直接在`services`下继续新增配置即可。



![](G:\SpringCloud\assets\Docker Compose命令.png)

## 三、常用命令（第三张图）

命令格式：`docker compose [OPTIONS] [COMMAND]`

### Options（选项）

1. `-f`：指定 yml 文件路径。默认会读取当前目录 `docker-compose.yml`，如果文件名不是这个，就用`-f`指定。例：`docker compose -f compose-dev.yml up`
2. `-p`：指定项目名称。不指定会默认使用当前文件夹名作为项目名。

### Commands（核心指令）

1. `up`：创建并且启动所有服务容器。常用 `docker compose up -d`，`-d`代表后台守护进程运行（和 docker run -d 一样）
2. `down`：停止所有容器，并且删除容器、网络。**不会删除镜像和数据卷文件**
3. `ps`：查看当前项目下正在运行的容器
4. `logs`：查看日志。`docker compose logs mysql`查看 mysql 日志，加`-f`实时跟踪日志输出
5. `stop`：停止容器，容器不会被删除，可以 start 重新启动
6. `start`：启动已经存在、被 stop 停止的容器
7. `restart`：重启容器
8. `top`：查看容器内部运行的进程
9. `exec`：进入运行中的容器，和`docker exec`用法一致