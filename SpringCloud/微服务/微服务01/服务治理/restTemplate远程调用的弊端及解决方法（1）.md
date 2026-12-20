![](G:\SpringCloud\assets\远程调用案例.png)

当我们把黑马商城的购物车模块和商品服务模块拆成独立的两个模块之后，分别对这俩进行部署，假设这时候我需要查询购物车里面的商品信息，此时购物车服务模块就需要基于商品服务模块来查询，那现在这两个模块式独立的，该怎么进行查询呢？那么就用到了`RestTemplate`这个工具。

![](G:\SpringCloud\assets\RestTemplate的使用说明.png)

## 一、RestTemplate 是什么

RestTemplate 是 Spring 提供的一个 HTTP 调用工具，用来在 Java 代码里发送 HTTP 请求。

**使用步骤（PPT 第 2 张图）：**

第一步：注入到 Spring 容器

```java
@Bean
public RestTemplate restTemplate() {
    return new RestTemplate();
}
```

第二步：发起调用

```java
String url = "http://localhost:8081/items?ids={id}";
restTemplate.exchange(url,
                      HttpMethod.GET, 
                      null, 
                      User.class, 
                      Map.of("id", "1"));
```

> 就这两步，RestTemplate 本身用起来很简单，就是发 HTTP 请求从而获取到商品服务模块中的数据。



## 二、RestTemplate 在微服务中的核心缺陷

![](G:\SpringCloud\assets\服务远程调用存在的问题.png)

**问题一句话：调用方写死了对方的 IP 和端口，但微服务环境里这些都是会变的。**

如上图的场景：

cart-service（购物车服务，8080 端口）要调用 item-service（商品服务）。

用 RestTemplate 写代码时，URL 是这样的：

```java
restTemplate.getForObject("http://localhost:8081/items?ids=1,2", ...);
```

这里写死了 `localhost:8081`。

但实际微服务环境中：

**1. 地址写死了，换机器就挂** 代码里写死了 8081，一旦商品服务部署到另一台服务器、换了端口，购物车服务代码就得改、重新打包、重新部署。

**2. 商品服务部署了多个实例，调用哪个？** PPT 里画了 5 个 item-service 实例：8081、8082、8083、8084、8085。

- 8081 挂了（图上画了个虫），你还写死调用 8081，直接报错。
- 有多个实例，没有负载均衡，不知道该调用哪个。

**3. 实例上下线，调用方完全不知道**

- 商品服务新增了一个实例 8085，购物车服务的代码里根本不知道，还是只调 8081。
- 8081 宕机了，购物车服务也感知不到，还在往死路上调。

> **本质问题：调用方不知道服务提供者有哪些实例、地址是什么、谁活着谁死了。RestTemplate 只负责发请求，不管这些。**



## 三、使用注册中心来解决

![](G:\SpringCloud\assets\注册中心原理.png)

注册中心就是一个**"服务通讯录"**，所有服务启动时都把自己的地址登记上去。

整个流程分 4 步：

### 第 1 步：服务注册（提供者启动时）

item-service（商品服务）启动时，把自己的地址告诉注册中心：

```
item-service 8081 注册
item-service 8082 注册
```

注册中心里维护着一张表：

```
item-service:
  - localhost:8081
  - localhost:8082
  - localhost:8083
cart-service:
  - localhost:8080
```

### 第 2 步：服务订阅（消费者启动时）

cart-service（购物车服务）启动时，去注册中心说："我要调用 item-service，把它的所有实例地址给我。"

注册中心把 item-service 的地址列表（8081、8082、8083）推送给 cart-service。

cart-service 把这份地址列表**缓存在自己本地**。

### 第 3 步：负载均衡

cart-service 本地缓存了多个地址，调用时通过**负载均衡**算法（比如轮询）选一个：

- 第一次选 8081
- 第二次选 8082
- 第三次选 8083

这样就不会把压力全压在一台机器上。

### 第 4 步：远程调用

cart-service 不写死 `http://localhost:8081`，而是写**服务名**：

```java
// 不再写死 IP 端口，写服务名 item-service
restTemplate.getForObject("http://item-service/items?ids=1,2", ...);
```

然后配合负载均衡，自动从本地缓存的地址列表里选一个实例发请求。

------

## 四、额外保障：心跳续约 + 推送变更

**心跳续约：** item-service 每隔几秒给注册中心发一次心跳（"我还活着"）。如果注册中心长时间收不到某个实例的心跳，就认为它挂了，把它从列表里剔除。

**推送变更：** 如果 item-service 新增了一个实例（比如 8084），或者 8081 宕机了，注册中心会**主动推送**变更信息给 cart-service。cart-service 更新本地缓存的地址列表，下次调用就不会再往挂掉的 8081 发请求了。

------

## 五、总结对比

**没有注册中心时（纯 RestTemplate）：**

```java
restTemplate.getForObject("http://localhost:8081/items", ...);
// 写死 IP 端口，挂了就死，加实例也不知道
```

**有注册中心后：**

```java
restTemplate.getForObject("http://item-service/items", ...);
// 只写服务名，注册中心告诉它有哪些实例、谁活着
```



| 问题     | 纯 RestTemplate | 有注册中心         |
| -------- | --------------- | ------------------ |
| 地址写死 | 写死 IP + 端口  | 只写服务名         |
| 多实例   | 不知道有哪些    | 注册中心维护列表   |
| 实例宕机 | 调用报错        | 心跳检测，自动剔除 |
| 新增实例 | 代码要改        | 自动推送，无需改动 |
| 负载均衡 | 没有            | 本地列表轮询选实例 |

> 一句话：**注册中心解决的就是 "服务调用方不知道对方在哪" 的问题**。RestTemplate 只负责发 HTTP 请求，而 "该往哪个地址发" 这件事，交给注册中心来管理。