![](G:\JavaWeb\asset\Logback的快速入门.png)

注意：我们在实际开发中采用的是面向接口进行编程，所以我们应该要使用`Logger`接口来接收`LoggerFactory.getLogger()`方法的返回值，采用多态的方式进行编程。**亦或者是使用`@slf4j`注解的方式来拿到`log`日志记录的对象。**

下面是`Slf4j`的源码（**底层也是用上面的方式来获取到日志记录对象的**）：

![](G:\JavaWeb\asset\@slf4j的源码.png)



![](G:\JavaWeb\asset\Logback配置文件.png)

