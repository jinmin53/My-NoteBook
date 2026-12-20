![](G:\SpringCloud\assets\镜像结构.png)

# 什么是自定义镜像？

Docker 官方仓库里的镜像（ubuntu、mysql、openjdk）叫**基础镜像**，只能提供原始环境，里面没有我们自己写的 SpringBoot 项目。 **自定义镜像：基于基础镜像，把我们自己的 jar 包、配置、启动命令打包进去，生成属于我们项目的镜像。** 制作方式就是编写`Dockerfile`文本文件，用里面一条条指令描述构建步骤，执行`docker build`就会构建出镜像。

![Dockerfile常见指令](G:\SpringCloud\assets\Dockerfile常见指令.png)

![构建java应用镜像](G:\SpringCloud\assets\构建java应用镜像.png)

注意：

# 后端开发学习定位（重点）

> 作为后端开发人员，**只需要了解镜像制作的基本结构即可**，不需要深入研究镜像底层的存储驱动、文件系统原理。

## 我们需要掌握的范围

✅ 会写简单 Dockerfile 打包 SpringBoot jar 

✅ 理解镜像分层，看懂 FROM、COPY、RUN、ENTRYPOINT 这些指令作用 

✅ 知道怎么 build 构建镜像、run 启动容器 

✅ 理解镜像只读，容器是在镜像之上加读写层