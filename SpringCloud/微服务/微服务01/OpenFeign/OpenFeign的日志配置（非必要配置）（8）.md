![](G:\SpringCloud\assets\OpenFeign日志级别.png)

![](G:\SpringCloud\assets\OpenFeign的日志配置.png)

重点：这里在配置日志级别时**不需要加上`@Configuration`注解**声明当前类为配置类。

```java
package com.hmall.api.config;

import feign.Logger;  //不要导错包
import org.springframework.context.annotation.Bean;



public class DefaultFeignConfig {
    //配置OpenFeign的日志级别
    @Bean
    public Logger.Level feignLogLevel(){
        return Logger.Level.FULL;
    }

}

```

注：官方文档**明确建议** Feign 的配置类不要加 @Configuration，也不要放在被 @SpringBootApplication 扫描到的包路径下。原因是一旦被主容器扫描到，配置就变成了全局共享，所有 FeignClient 都会用同一份，@FeignClient(configuration = X.class) 的按客户端隔离能力就失效了。

