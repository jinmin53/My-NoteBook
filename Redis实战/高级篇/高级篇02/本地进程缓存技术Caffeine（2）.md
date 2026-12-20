![](G:\Redis实战\assets\本地进程缓存的了解.png)

![](G:\Redis实战\assets\Caffeine的介绍.png)

![](G:\Redis实战\assets\Caffeine示例.png)

![](G:\Redis实战\assets\Caffeine的三种缓存驱逐策略.png)

补充：因为`Caffeine`本地缓存的大小是**取决于**`JVM`虚拟机堆内存的大小，当存储缓存数据达到一定时就要执行缓存驱逐，以确保不会占满本地的存储空间。