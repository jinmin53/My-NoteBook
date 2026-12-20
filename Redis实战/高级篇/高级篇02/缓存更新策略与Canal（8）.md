![](G:\Redis实战\assets\缓存同步策略.png)

![](G:\Redis实战\assets\基于Canal的异步通知流程.png)

![](G:\Redis实战\assets\初始Canal1.png)

![](G:\Redis实战\assets\初始Canal2.png)

补充：`canal`的安装部署以及如何监听`Mysql`请参考`安装Canal.md`文档。

![](G:\Redis实战\assets\引入Canal客户端依赖.png)

![](G:\Redis实战\assets\Canal代码演示1.png)

![](G:\Redis实战\assets\Canal代码演示2.png)

补充：你可能注意到了`Canal`在成功监听到数据变更时，只是让`java`代码去更新`Redis`和`JVM`的缓存数据，并没有一并地修改`OpenResty`的缓存数据，这是因为对于`OpenResty`来说其实只要对缓存的数据设置**较短**的有效期，过期之后再查询`Redis`将数据继续缓存起来就行了，**这种方式相比于数据库中的数据一更新就立马让三个地方的缓存都要进行更新的实用性要高很多。**

