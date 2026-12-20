![](G:\苍穹外卖\assets\redis目录结构说明.png)

![](G:\苍穹外卖\assets\redis服务端的相关命令操作.png)

![redis客服端的相关命令操作](G:\苍穹外卖\assets\redis客服端的相关命令操作.png)

### 拆分解释

1. `D:\software\Redis-x64-3.2.100>`

   这是命令行提示符，代表当前已经进入 Redis 解压的文件夹。

2. `redis-server.exe`

   Redis 的服务端程序，真正的 Redis 数据库服务，运行之后 Redis 才可以接收客户端连接。

3. `redis.windows.conf`

   指定启动时加载这个配置文件。配置文件里面保存端口、密码、持久化等设置。

### 命令整体作用

启动 Redis 服务器，并且读取`redis.windows.conf`里面的配置参数运行。

> 注意：这个黑窗口**不能关闭**，一旦窗口关闭，Redis 服务直接停止。

### 小补充

- `redis-server.exe`：服务端（提供数据库服务，先运行）
- `redis-cli.exe`：客户端，用来连接已经启动好的 Redis，执行 set/get 等操作命令。
- 在客服端是通过 `-a`后去指定密码。
- -h`：host，指定 Redis 服务端地址，`localhost`等价本机 IP `127.0.0.1
- `-p`：port，指定 Redis 服务端口号，Redis 默认端口就是**6379**，连接成功提示符：`localhost:6379>`

如果执行`redis-server.exe`不带后面的配置文件名，就会使用 Redis 内置默认参数启动，不会读取自定义配置。