对于Nacos部署到docker中请参考 https://b11et3un53m.feishu.cn/wiki/space/7229522334074372099?ccm_open_type=lark_wiki_spaceLink&open_tab_from=wiki_home

在部署完成之后通过访问默认的8848端口，用户名和密码都为 `nacos` ，同时在微服务中还要引入`nacos`相关依赖和配置即可对服务进行管理。

![](G:\SpringCloud\assets\nacos依赖.png)

![](G:\SpringCloud\assets\服务发现.png)

## 为什么服务发现的代码里用 URI 不用 URL？

在 Spring 的 `ServiceInstance` 接口里，设计时用的是 `URI` 类型而不是 `URL` 类型。

原因：**URI 更通用**。`getUri()` 只负责返回实例的访问地址，不限制协议。虽然现在都是 `http://`，但设计成 URI 更灵活，未来如果支持其他协议（比如 gRPC、dubbo://）也能兼容。

实际用的时候，拿到 URI 后直接拼接路径发请求：

```java
URI uri = instance.getUri();
// uri = http://192.168.88.100:8081

// 拼接完整请求地址
String url = uri + "/items?ids=1,2";
// url = http://192.168.88.100:8081/items?ids=1,2

// 发请求
restTemplate.exchange(.....)
```

------

## 总结

> **URI 是大概念（标识资源），URL 是小概念（定位资源）。** 代码里 `getUri()` 返回的 `http://IP:端口` 实际上既是 URI 也是 URL，只是 Java 类型用了更通用的 URI。你实际用的时候直接拼接路径发请求就行，不用纠结这个区别。