![](G:\Redis实战\assets\多级缓存方案.png)

前言：现在我们已经单独部署了`nginx`，假设现在有一个客户端的请求需要我们将该请求反向代理到`nginx`集群中，那么在这个集群中，我们就要使用`lua`语言来去编写缓存相关的业务，当然，不是直接编写`lua`就能实现的，需要借助`OpenResty`组件才行。接下来我们来**介绍**一下`OpenResty`是什么：

![](G:\Redis实战\assets\初始OpenResty.png)

补充：`OpenResty`的安装请参考`安装OpenResty.md`文档，一般都是将其安装到虚拟机中。可以把它理解为是对`Nginx`的一个增强。

------

假设现在客服端发起的数据请求是在`OpenResty`集群中存在的，就要返回相关的缓存数据。

![](G:\Redis实战\assets\OpenResty的快速入门1.png)

**那在`OpenResty`中该如何编写缓存业务相关的代码呢？**首先你得去`OpenResty`的安装目录下找到`Nginx`文件夹，在该文件夹下找到`Nginx.conf`，在`http`里面去加载`lua`和`C`的模块，然后在`Nginx`文件夹下创建`lua`文件夹，在`lua`文件夹里面再创建要执行的`lua`文件即可，如下面所示，如果响应数据是由`item.lua`来去决定，那么就是`/Nginx/lua/item.lua`这个路径下的文件要执行。

默认情况下，OpenResty安装的目录是：/usr/local/openresty，看到里面的nginx目录了吗，OpenResty就是在Nginx基础上集成了一些Lua模块。

![image-20200310225539214](G:/Redis实战/assets/image-20200310225539214.png) 



![](G:\Redis实战\assets\OpenResty的快速入门2.png)

![](G:\Redis实战\assets\OpenResty的快速入门3.png)

------

**在`OpenResty`中缓存数据是要靠向后端发起请求来去获取的**，所以我们还要去学习如何在`Nginx`中发起`http`请求。

![](G:\Redis实战\assets\OpenResty获取请求参数.png)

![](G:\Redis实战\assets\在nginx内部发起http请求.png)

我们还可以将`http`查询的函数单独封装起来，放到`lualib`文件夹下，因为我们在前面已经引入了**`lua`相关的模块**，因此被放入`lualib`中的自定义函数也会被引入进来。

![](G:\Redis实战\assets\将hhtp请求函数封装到lualib中.png)

![](G:\Redis实战\assets\OpenResty的JSON处理.png)

![](G:\Redis实战\assets\OpenResty发起http请求的完整代码.png)

此外，我们还要去做配置`tomcat`的负载均衡集群，因为后端服务以后肯定是以集群来进行部署的。同时我们还希望**相同商品 ID 的查询请求，永远落到同一台 Tomcat 节点**，这是为了**配合多级缓存架构中的「JVM 进程缓存」，最大化缓存命中率、降低数据库压力**。

我们从正反两种策略对比来看：

#### 1. 如果用默认轮询策略，JVM 缓存会基本失效

默认的轮询（round-robin）模式下，同一个商品的请求会轮流分发到 8081 和 8082 两台机器：

1. 第 1 次请求商品 1001 → 落到 8081 → JVM 无缓存 →  数据库 → 结果写入 8081 本地 JVM 缓存。
2. 第 2 次请求商品 1001 → 落到 8082 → JVM 无缓存 → 又查一次 数据库 → 结果再写入 8082 本地 JVM 缓存。

带来的问题：

- **缓存命中率极低**：同一个商品要在每台 Tomcat 都缓存一遍，才能保证后续请求命中，相当于缓存预热成本翻倍。
- **内存浪费**：同一份数据在多台节点重复存储，占用多份内存。
- **数据库压力大**：热点商品在每台节点首次访问都会穿透到数据库，大幅增加底层存储的压力。

#### 2. 采用 URI 哈希固定路由，JVM 缓存收益最大化

同一个商品永远只访问同一台 Tomcat 后：

1. 商品 1001 的所有请求都固定落到 8081。
2. 第一次访问查库后，数据缓存到 8081 的 JVM 本地；后续所有对该商品的请求，都会直接命中 8081 的本地进程缓存，不会再打到 Redis 和数据库。
3. 不同商品会均匀分散到不同节点，既保证了负载均衡，又让每份数据只在一台机器缓存一份，内存利用率和缓存命中率都达到最优。

![](G:\Redis实战\assets\确保同一id的商品请求会落在同一台tomcat服务器2.png)

![](G:\Redis实战\assets\确保同一id的商品请求会落在同一台tomcat服务器1.png)

补充：除了配置`Tomcat`集群**来保证相同商品 ID 的查询请求，永远落到同一台 Tomcat 节点之外**，我们也要为那一台单独的`Nginx`服务配置与其一样的效果，采用 **URI 哈希固定路由**，实现 `OpenResty` 缓存收益最大化，**让其同一个商品永远只访问同一台 OpenResty 服务器。** 

![](G:\Redis实战\assets\Nginx也要配置hash $request_uri.png)