![](G:\SpringCloud\assets\docker build命令.png)

这个 `.` 是 Linux 中相对路径的写法，代表**当前工作目录**（你敲命令时所在的目录），属于相对路径符号

注意点：jar 包能被 `COPY` 读取的范围，完全取决于 `docker build` 后面跟的那个目录。如上面`ppt`所示，在构建时写的是`.`证明当前的`docker-demo.jar`是在当前工作目录下，`COPY`命令才能顺利拷贝到镜像指定路径`/app.jar`下

两种情况举例：

### 情况①：Dockerfile 和 jar 包同级（PPT 示例，最常用）

```
./
├─ Dockerfile
└─ docker-demo.jar
```

构建命令：`docker build -t myImage:1.0 .` COPY 写：`COPY docker-demo.jar /app.jar` ✔

### 情况②：jar 包放在子目录，Dockerfile 在根上下文（开发中不推荐这种）

```
./
├─ Dockerfile
└─ target/
    └─ docker-demo.jar
```

COPY 就要写：`COPY target/docker-demo.jar /app.jar` ✔ 此时 jar 包不和 Dockerfile 同级，但仍然在上下文`.`里面，可以拷贝。