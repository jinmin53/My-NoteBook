**前言：在以前如果基于手动在 RabbitMQ 控制台创建交换机和队列，很不方便且容易出错，因此在实际开发中一般都是基于 Java 代码来生成交换机和队列，以及将队列绑定到指定交换机上。**

![](G:\SpringCloud\assets\声明队列和交换机.png)

![](G:\SpringCloud\assets\基于@Bean和@Configuration声明队列和交换机.png)

补充1：开发中，我们一般都会把声明队列和交换机及绑定对应的代码都**写在消费者模块下。**

补充2：对于这种基于`@Bean`和`@Configuration`来声明`direct`或是`topic`类型的交换机，如果需要设置`bindingKey`则要在绑定方法中通过`with`方法来进行设置，如：`bind(队列).to(交换机).with(设置bindingKey的值)`。但使用这种方法设置`bindingKey`有一个小问题需要注意，就是在同一个`BindingBuilder`中，这个`with`方法只能调用一次，也就意味着一次只能设置一个`bindingKey`，需要设置多个则要重复书写让队列绑定交换机的代码逻辑通过`with`方法设置不同的`bindingKey`，这时候想要简化书写，我们就得使用`@RabbitListener`注解来实现了。