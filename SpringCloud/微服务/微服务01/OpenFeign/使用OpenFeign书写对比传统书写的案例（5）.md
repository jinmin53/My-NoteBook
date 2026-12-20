![OpenFeign案例对比1](G:\SpringCloud\assets\OpenFeign案例对比1.png)

![](G:\SpringCloud\assets\OpenFeign案例对比2.png)

1. 使用`OpenFeign`时需要在在启动类上加上 `@EnableFeignClients` 意思是：**开启 OpenFeign 功能，扫描所有 @FeignClient 注解修饰的接口并生成代理对象，**而`@FeignClient` 注解中的 **value** 表示从 Nacos 注册中心拉取 item-service 服务实例列表（因为已经引入了`loadBalance`的依赖，所以这里不需要我们选择负载均衡的方式）。

2. 根据负载均衡算法从服务实例列表中获取 `http://lcoalhost:8081` 地址之后，再使用 `spring mvc`提供的`@GetMapping`注解来指定请求路径，搭配 `@RequestParam` 指定请求参数的名称，参数的内容是我们在调用该方法时进行传递，方法的返回值`List<ItemDTO>` 底层会让 ` OpenFeign` 在发起请求之后拿到对应的`Json`格式结果再进行反序列化封装为`Java`对象。