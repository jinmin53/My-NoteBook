![](G:\SpringCloud\assets\初始Sentinel.png)

## Sentinel 的两段式架构

对应图中的结构，它分为两个独立部分，配合实现无编码保护：

1. **Sentinel 控制台（Dashboard）**：独立部署的可视化管理后台，用来配置规则、查看监控、排查问题。
2. **Sentinel 客户端**：以依赖包的形式集成到每个微服务里，负责拦截请求、统计指标、执行保护规则。

两者通过网络通信：控制台把配置好的规则推送给客户端；客户端把运行时的监控数据上报给控制台。

补充：`Sentinel`的控制台的搭建和 将`Sentinel`与微服务进行整合的详细教程参考在线讲义地址： https://b11et3un53m.feishu.cn/wiki/space/7229522334074372099?ccm_open_type=lark_wiki_spaceLink&open_tab_from=wiki_home

![](G:\SpringCloud\assets\什么是簇点链路.png)

**引入 Sentinel 依赖**后，会**自动扫描** Spring MVC 的全部 HTTP 接口（可以理解为是`Controller`层的接口路径），把每一个接口路径识别为一个独立资源，资源名默认就是接口的请求路径。

![](G:\SpringCloud\assets\请求方式+请求路径作为簇点链路名称.png)

默认情况下Sentinel会把请求路径作为簇点资源的名称，无法区分路径相同但请求方式不同的接口，查询、删除、修改等都被识别为一个簇点资源，这显然是不合适的。

