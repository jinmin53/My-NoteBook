![](G:\JavaWeb\asset\SpringAOP的快速入门程序.png)

```xml
	<!-- AOP起步依赖，无需指定版本号，已由父工程进行管理（这是Springboot 3.x版本的写法）-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aop</artifactId>
        </dependency>

 <!-- AOP起步依赖，无需指定版本号，已由父工程进行管理-->
<!--注意：Spring Boot 4.0 起 spring-boot-starter-aop 已改名为 spring-boot-starter-aspectj -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aspectj</artifactId>
        </dependency>
```



拓展：调用`ProceedingJoinPoint`中的`getSignature()`方法可以完整的获取到方法的签名，包括该方法是哪个包哪个类下的。
