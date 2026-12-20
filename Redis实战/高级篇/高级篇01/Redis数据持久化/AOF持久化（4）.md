# RDB 的缺点？

- RDB 执行间隔时间长，两次 RDB 之间写入数据有丢失的风险
- fork 子进程、压缩、写出 RDB 文件都比较耗时

前言：在前面我们详细讲解了`RDB`持久化以及`bgsave`的工作原理，可以发现基于`RDB`实现持久化存在数据丢失的问题，好比如你在`redis.conf`中配置了 `save 60 10` 每60秒内有10次`key`发生修改，则会触发一次`bgsave`，那现在在60秒内有8次`key`被修改了，就在这时`redis`它宕机了，这时候先前的8次`key`被修改的数据并没有保存在，就出现了数据丢失的问题；而且子进程每一次将数据保存到硬盘都是覆盖原先文件从头开始保存，这也造成了耗时较长的问题。



而下面我们所学习的`AOF`则是完全不同于`RDB`的一种持久化：

![](G:\Redis实战\assets\AOF的介绍.png)

![](G:\Redis实战\assets\在redis.conf配置AOF.png)

### 一、常规写入：缓冲区追加到 AOF 文件，由主进程负责

我们平时说的「把写命令写入 AOF 缓冲区、再刷到磁盘文件」，也就是正常的日志追加流程，全程由 **Redis 主进程** 主导，不会 fork 子进程。

### 二、只有 AOF 重写时，才会 fork 子进程

当执行 `bgrewriteaof` 自动 / 手动重写 AOF 时，才会和 RDB 的 bgsave 类似，fork 出一个**独立的子进程**。

![](G:\Redis实战\assets\AOF的bgrewriteaof命令.png)

补充：这个`bgrewriteaof`也可以手动触发，直接在`redis-cli`客服端中输入其命令即可。



