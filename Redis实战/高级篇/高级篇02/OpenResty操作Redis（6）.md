前言：看本章之前最好先看完第 4 章的`tomcat`负载均衡该如何配置，如何让同一个`id`请求落在同一个`tomcat`服务实例上。在多级缓存架构中，**如果`OpenResty`本地没有对应的缓存数据则需要去查询`Redis`，如果`Redis`查不到了才会去向后端的`Tomcat`发起`http`请求，不要搞错处理链路。**

![](G:\Redis实战\assets\OpenResty先查询本地缓存再查redis.png)

![](G:\Redis实战\assets\OpenResty操作redis1.png)

![](G:\Redis实战\assets\OpenResty操作redis2.png)