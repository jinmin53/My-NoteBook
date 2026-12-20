![](G:\Redis实战\assets\RestTemplate工具类的介绍.png)

![](G:\Redis实战\assets\Spring data Redis的快速入门1.png)

![](G:\Redis实战\assets\Spring data Redis的快速入门2.png)

补充：从在配置连接池我们就能看出，Spring Data Redis 到底是基于`lettuce`实现还是`Jedis`实现。如果要用`Jedis`实现，那么还要引入`Jedis`的相关依赖，因为Spring Data Redis 默认是基于`lettuce`实现。

![](G:\Redis实战\assets\Spring data Redis的快速入门3.png)


