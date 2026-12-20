**前言：学习自定义过滤器是为了能在网关请求处理的过滤器链中来校验用户的信息，判断是否合法。而在将来开发中，我们也绝大多数会选择使用 `GlobalFilter`来作为自定义过滤器。**

![](G:\SpringCloud\assets\不带参数的GateWayFilter.png)

## 重要的事情说三遍：

上面PPT中，没有对过滤器设置优先级，要想设置优先级，应当重写 `OrderGateWayFilter`方法，该方法不仅可以在编写过滤器逻辑的同时，还能传递`order`设置过滤器的优先级。

上面PPT中，没有对过滤器设置优先级，要想设置优先级，应当重写 `OrderGateWayFilter`方法，该方法不仅可以在编写过滤器逻辑的同时，还能传递`order`设置过滤器的优先级。

上面PPT中，没有对过滤器设置优先级，要想设置优先级，应当重写 `OrderGateWayFilter`方法，该方法不仅可以在编写过滤器逻辑的同时，还能传递`order`设置过滤器的优先级。



对于带参数的`GateWayFilter`则需要麻烦的编写，光是要在`yaml`文件中要手动配置**所有路由**都要经过的**默认过滤器**这一点就已经输给`GlobalFilter`。

![](G:\SpringCloud\assets\带参数的GateWayFilter.png)