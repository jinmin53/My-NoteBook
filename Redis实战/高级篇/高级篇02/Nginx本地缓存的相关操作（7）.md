注意：共享字典的能力在集群状态下的`OpenResty`是没有办法被共享的。因为`lua_shared_dict` 是**单机内存级别的共享**，共享范围严格限制在**同一台机器、同一个 Nginx 进程组**内部

![](G:\Redis实战\assets\nginx本地缓存.png)

![](G:\Redis实战\assets\nginx本地缓存代码示例.png)