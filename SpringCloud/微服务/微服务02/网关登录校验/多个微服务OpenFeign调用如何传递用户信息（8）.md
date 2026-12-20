![](G:\SpringCloud\assets\OpenFeign传递用户信息的示例图.png)

1. 通过前面的学习相信你已经明白了通过网关设置请求头来做到用户信息存储并传递到指定的微服务模块中，但是现在又引发出一个新的问题，如果本次请求需要通过多个微服务之间共同完成，那该如何传递用户信息呢？

   

![](G:\SpringCloud\assets\拦截OpenFeign远程调用的RequestInterceptor接口.png)

2. 其实可以从`OpenFeign`远程调用这一块来下手，我们可以对 `服务A`  到  `服务B`  之间的请求来进行处理，在该请求发出之前来进行拦截，和在网关的操作是一样的操作，往这个请求里面添加请求头来存储用户信息（如何用户id），然后该请求发送到 `服务B`，在 `服务B`已经配置好了之前讲的 SpringMvc中的拦截器，对该请求处理并获取到请求头信息存进 `ThreadLocal`中（这里补充一句，每一次的请求都是由一个新的线程来进行处理的，每个线程之间的`ThreadLocal`都是互相独立的）。

下面是 `RequestInterceptor`接口实现的实例：

```java
// 和配置OpenFeign的日志输出级别一样，这里不需要加@Configuration注解
public class DefaultFeignConfig {
    
	//返回RequestInterceptor的实现类对象，并将其放到IOC容器中进行管理
    //这里也可以选择单独写一个类去实现RequestInterceptor这个接口，重写apply方法之后再把该实现类放到IOC容器进行管理也是一样的
    @Bean
    public RequestInterceptor userInfoRequestInterceptor(){
        return new RequestInterceptor() {
            @Override
            public void apply(RequestTemplate template) {
                if (UserContext.getUser() != null){
                    //设置请求头（将用户信息存入）
                    template.header("user-info", String.valueOf(UserContext.getUser()));
                }
            }
        };
    }
}


// 还需要在相应的微服务模块启动类上加上该注解
@EnableFeignClients(
    basePackages = "com.hmall.api.client",
    // defaultConfiguration这个配置最重要，不传递DefaultFeignConfig的class对象是没法拦截OpenFeign发起的请求的
    defaultConfiguration = DefaultFeignConfig.class)


```

