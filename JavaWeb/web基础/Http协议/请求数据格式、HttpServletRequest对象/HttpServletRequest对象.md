![](G:\JavaWeb\asset\在后端如何获取请求数据.png)

# 同学们，咱们今天就顺着这张 PPT，把「浏览器发请求，后端怎么拿到数据」这个流程讲透！

咱们之前学过 HTTP 协议，知道浏览器会给服务器发请求报文，那后端服务器不是直接读这些 “原始报文”，而是有一套完整的解析和封装流程，让我们写代码的时候根本不用碰底层的协议细节。

------

## 一、先看：浏览器发给后端的「原始请求」长什么样？

就是 PPT 右边展示的这段，这是浏览器按 HTTP 协议发给 Tomcat 的**原生请求报文**，我给大家拆解一下：

```http
GET /brand/findAll?name=OPPO&status=1 HTTP/1.1
Accept: text/html,application/xhtml+xml...
Accept-Encoding: gzip, deflate, br
Host: localhost:8080
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
```

这就是浏览器发过来的 “原始数据”，里面包含了请求方式、请求路径、URL 参数、浏览器信息、请求头这些所有内容。

如果让我们自己写代码解析这些报文，比如从 URL 里抠出`name=OPPO`、从请求头里读`Host`，会非常麻烦，而这部分脏活累活，**Tomcat 已经帮我们干完了**。

------

## 二、第一步：Tomcat（Web 服务器）做了两件核心事

PPT 里这句话是关键：`Web服务器(Tomcat)对HTTP协议的请求数据进行解析，并封装到了(HttpServletRequest)对象中`

### 1. 解析 HTTP 报文

Tomcat 首先会接收浏览器发来的 TCP 连接，拿到这些二进制的 HTTP 报文，然后严格按照 HTTP 协议的规则，把报文里的信息全部拆解出来：

- 请求行：请求方式（GET/POST）、请求路径（`/brand/findAll`）、URL 参数（`name=OPPO&status=1`）、协议版本
- 请求头：`Accept`、`Host`、`User-Agent`这些键值对信息
- 请求体：如果是 POST 请求，还会解析请求体里的 JSON、表单数据

### 2. 封装成`HttpServletRequest`对象

解析完所有信息后，Tomcat 会把这些数据**全部打包放进一个叫`HttpServletRequest`的 Java 对象里**。

你可以把这个对象理解成一个 “请求数据的大包裹”，里面存着浏览器发来的所有信息：

- 用`getParameter("name")`就能拿到 URL 里的`OPPO`
- 用`getHeader("Host")`就能拿到`localhost:8080`
- 用`getMethod()`就能拿到请求方式`GET`
- 甚至请求体里的 JSON 数据，也能通过这个对象拿到输入流读取

Tomcat 的核心作用，就是把 “难懂的 HTTP 报文”，变成了 “我们能直接调用方法获取数据的 Java 对象”，不用我们自己解析协议了。



**下面是代码演示：**

![](G:\JavaWeb\asset\获取请求数据的代码演示.png)