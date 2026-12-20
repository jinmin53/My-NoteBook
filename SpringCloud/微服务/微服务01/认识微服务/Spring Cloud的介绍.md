![](G:\SpringCloud\assets\什么是SpringCloud.png)



## 一、什么是 SpringCloud

SpringCloud 是**一套微服务开发规范 + 组件集合**，基于 SpringBoot 开发，用来快速搭建分布式微服务系统。

> 核心一句话：SpringCloud 本身不是一个框架，它定义了微服务需要的各种能力规范，然后提供对应的组件实现；并且依托 SpringBoot 自动装配，做到开箱即用。

PPT 里列出的六大核心能力：

1. **服务注册发现**：服务启动时把自己的地址注册到注册中心，消费者可以查询可用服务实例。组件：Nacos、Eureka、Consul（国内现在主流 Nacos）
2. **服务远程调用**：微服务之间互相发请求。组件：OpenFeign
3. **统一网关路由**：所有前端请求统一入口，路由转发、鉴权。组件：SpringCloud Gateway
4. **统一配置管理**：把项目 yml 配置放到远程配置中心，不用重启服务就能修改配置。组件：Nacos、SpringCloud Config
5. **服务链路监控**：追踪一次请求经过了哪些微服务，排查调用耗时、异常。组件：Sleuth+Zipkin
6. **流控、降级、保护（熔断）**：防止某个服务故障引发连锁雪崩。组件：Sentinel、Hystrix

> 补充：SpringCloud Alibaba 是 SpringCloud 的子实现，Nacos、Sentinel 都属于 Alibaba 套件，国内项目用的最多。



![](G:\SpringCloud\assets\springcloud对springboot版本的要求.png)

## 二、SpringCloud 和 SpringBoot 版本约束（第二张 PPT）

SpringCloud **强依赖 SpringBoot 版本，不能随意混搭版本**。 比如：

- SpringCloud 2021.0.x（Jubilee） → 适配 SpringBoot 2.6.x、2.7.x 版本命名规则：新版 SpringCloud 不再用伦敦地名（Hoxton、Greenwich），改用年份命名 `2021.0.x`。

> 踩坑重点：版本不匹配会出现大量类找不到、依赖冲突、启动报错。



![](G:\SpringCloud\assets\springcloud组件.png)

## 三、重点：SpringCloud 组件版本怎么统一管理

### 核心原理：`spring-cloud-dependencies`

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

1. `dependencyManagement`：Maven 的**依赖版本管理器**，只定义版本，不会真正引入 jar 包。子工程引用依赖的时候，**不需要写 version**。

2. `spring-cloud-dependencies` 是 SpringCloud 官方提供的一个父 pom，里面**预先定义好了这套 SpringCloud 所有组件的版本**：OpenFeign、Gateway、Config 等全部组件版本都写死在这个 pom 里面。

3. `<type>pom</type>`

   正常引入依赖时，type 默认是 `jar`（引入一个 jar 包）。 这里写成 `pom`，意思是：**我要引入的不是一个 jar 包，而是另一个 Maven 项目的 pom 文件本身**。

   

   `<scope>import</scope>`

   这个 scope **只能用在 `<dependencyManagement>` 里面**，不能用在普通的 `<dependencies>` 里。

   它的作用是：**把那个 pom 文件里写的所有依赖版本号， 引入到到我当前项目的 `<dependencyManagement>` 里来。**

