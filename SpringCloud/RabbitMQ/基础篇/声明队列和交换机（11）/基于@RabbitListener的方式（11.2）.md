![](G:\SpringCloud\assets\基于@RabbitListener声明队列和交换机.png)

这个`@RabbitListener`注解不仅能监听消息队列的同时，还能做到声明队列、交换机、让队列绑定交换机的同时还能设置`bindingkey`，是**非常万能**的注解。

1. @Queue 注解
   - 不传参数时：**durable = true（持久队列）**、autoDelete = false
2. @Exchange 注解
   - 不传参数时：**durable = true（持久交换机）**、autoDelete = false

> ✅ `@RabbitListener`注解方式，**队列、交换机默认都是持久化**
