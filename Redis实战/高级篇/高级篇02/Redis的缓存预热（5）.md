![](G:\Redis实战\assets\冷启动和缓存预热.png)

![](G:\Redis实战\assets\InitializingBean.png)

`InitializingBean` 是 Spring 提供的 **Bean 生命周期扩展接口**，核心作用是：**在 Bean 完成实例化、所有依赖属性注入完成后，自动执行自定义的初始化逻辑**。

它只有一个抽象方法：

```
void afterPropertiesSet() throws Exception;
```

只要类实现了这个接口、并重写 `afterPropertiesSet` 方法，Spring 容器在创建该 Bean 时，就会在属性填充完毕后，自动调用这个方法，因此非常**适合缓存预热时用**。