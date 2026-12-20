**前言：学习自定义过滤器是为了能在网关请求处理的过滤器链中来校验用户的信息，判断是否合法。而在将来开发中，我们也绝大多数会选择使用 `GlobalFilter`来作为自定义过滤器。**

![](G:\SpringCloud\assets\GlobalFilter形参的含义.png)

![](G:\SpringCloud\assets\GlobalFilter的实现.png)

补充：在`idea`中可以鼠标移至 `GlobalFilter`处按下 `ctrl + H` 来查找其对应的实现类，最后一层过滤器`NettyRoutingFilter`也是 `GlobalFilter`的实现类。

