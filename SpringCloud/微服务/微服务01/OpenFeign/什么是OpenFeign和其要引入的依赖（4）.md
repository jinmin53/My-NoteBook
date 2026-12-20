![](G:\SpringCloud\assets\什么是OpenFeign.png)

一句话：OpenFeign 实际上就是简化我们书写 `RestTemplate + Nacos`服务的代码。舍弃掉原始`RestTemplate`编写的又臭又长的代码，而是**采用更优雅的方式编写远程调用代码。**

![](G:\SpringCloud\assets\OpenFeign依赖.png)

补充：

1. 这个**Ribbon 是 Netflix 开源的客户端负载均衡组件，早期 SpringCloud 用它做负载均衡，现在已经停更，被 SpringCloud LoadBalancer 替代了。**

2. `@EnableFeignClients` 意思是：**开启 OpenFeign 功能，扫描所有 @FeignClient 接口并生成代理对象。**

3. ![](G:\SpringCloud\assets\让@EnableFeignClient注解扫描指定client包.png)

