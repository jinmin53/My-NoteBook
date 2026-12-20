![](G:\JavaWeb\asset\ThreadLocal.png)

注：在某些时候，获取完`ThreadLocal`局部变量的值之后要记得调用`remove`方法清除掉数据，防止线程池复用线程时读到上一个请求的脏数据。

![](G:\JavaWeb\asset\ThreadLocal小结.png)