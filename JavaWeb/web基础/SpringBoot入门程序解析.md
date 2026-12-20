## **`SpringBoot`中常见的起步依赖：**

![](G:\JavaWeb\asset\SpringBoot中常见的起步依赖.png)

## 源代码：

![](G:\JavaWeb\asset\SpringBoot入门程序源代码.png)

## 解析：

![](G:\JavaWeb\asset\SpringBoot入门程序解析.png)

**下面是我和`AI`的对话：**

我需要你讲明为什么在`springboot`项目中，只要一运行了`main`方法中的程序，就能通过浏览器进行访问了？以下是我的观点：原因在于我们创建的`springboot`项目中引入了`spring-boot-start-web`和`spring-boot-start-test`这两个核心的起步依赖，因为`Maven`中是具有依赖传递的，因为与`spring-boot-start-web`有关的依赖都会被`Maven`引入到当前项目中，这其中就有`tomcat`这个很重要的依赖，当项目启动，这个内嵌的`tomcat`就会跟着启动`web`服务器并监听默认的`8080`端口，这时候我们就可以通过浏览器来进行访问。（如果我说的不对，请你进行指正）

------

**`AI`的回答：**

你的核心逻辑**完全正确**，只有一个小细节需要修正：`spring-boot-starter-test` 是单元测试专用依赖，它不参与 Web 服务的启动，真正让项目能被浏览器访问的核心，是`spring-boot-starter-web`这个起步依赖。

下面我帮你把知识点修正并补充完整，整理成给同学们的课堂讲解版本：



## 一、先纠正一个小细节

刚才有同学提到，`spring-boot-starter-test` 也是核心依赖，这里要注意：

- `spring-boot-starter-test` 是**单元测试专用依赖**，它只在我们写 JUnit 测试的时候生效，和 Web 服务的启动、浏览器访问没有关系，打包的时候也不会被打进最终的项目包。
- 真正的核心，是`spring-boot-starter-web`这个起步依赖，我们所有 Web 服务的能力，都来自它。

------

## 二、完整拆解：为什么运行 main 方法，就能被浏览器访问？

整个流程可以分为 4 个关键步骤，和这张图的三个部分完全对应：

### 1. 第一步：`spring-boot-starter-web` 带来了「内嵌 Tomcat」（对应右上角的 Dependencies）

`spring-boot-starter-web` 不是一个单独的 jar 包，它是 SpringBoot 为 Web 开发提供的「一站式依赖集合」。

通过 Maven 的依赖传递，它会自动帮我们引入 Web 开发的所有必备组件，其中最关键的就是：

- **内嵌 Tomcat 的核心 jar 包**：`tomcat-embed-core`、`tomcat-embed-el`、`tomcat-embed-websocket`，也就是图里高亮的部分
- 还有 Spring MVC、JSON 序列化等其他 Web 组件

以前我们写 Java Web 项目，需要手动下载、配置 Tomcat，再把项目打包部署进去；而 SpringBoot 直接把 Tomcat「内嵌」到项目里，变成了项目的一部分，不用我们额外配置。

### 2. 第二步：启动类触发自动配置，Tomcat 被自动初始化（对应左上角的启动类）

我们运行`SpringbootWebQuickstartApplication`的`main`方法时，`@SpringBootApplication`注解会触发 SpringBoot 的「自动配置机制」：

1. 它会自动识别：哦，这个项目引入了`spring-boot-starter-web`，是一个 Web 应用
2. 自动配置 Spring MVC 的核心组件（比如请求分发器、路由规则）
3. 自动初始化内嵌的 Tomcat 服务器，绑定默认的`8080`端口

### 3. 第三步：Tomcat 启动，开始监听端口（对应下方的启动日志）

Tomcat 初始化完成后，会启动 Web 服务，开始监听`8080`端口的 HTTP 请求，对应日志里的这两行关键信息：

```
Tomcat initialized with port(s): 8080 (http)
Tomcat started on port(s): 8080 (http) with context path ''
```

这就表示 Tomcat 已经成功启动，正在等待浏览器发送请求了。

### 4. 第四步：浏览器请求被处理，返回响应

当你在浏览器输入`http://localhost:8080/hello`时，整个请求链路是这样的：

1. 浏览器向本机`8080`端口发送 HTTP 请求
2. 内嵌 Tomcat 接收到请求，转发给 Spring MVC
3. Spring MVC 根据请求路径，匹配到`HelloController`里对应的方法
4. 方法处理完成后，把结果返回给 Tomcat，再由 Tomcat 返回给浏览器
5. 最终我们就能在浏览器里看到响应结果了

------

## 三、补充：为什么 SpringBoot 要内嵌 Tomcat？

以前我们手动部署 Tomcat 时，经常会遇到这些麻烦：

- 不同电脑的 Tomcat 版本、配置不一致，项目换个环境就跑不起来
- 手动配置端口、部署项目，步骤繁琐
- 开发和部署环境差异大，容易出现 “本地能跑，线上崩了” 的问题

而内嵌 Tomcat 完美解决了这些问题：

- Tomcat 和项目代码一起打包，版本、配置完全固定，不会出现环境差异
- 不用手动部署，运行`main`方法就能启动服务
- 简化了开发和部署流程，这也是 SpringBoot「约定大于配置」的核心优势之一

------

现在大家就明白啦：不是`main`方法本身能让浏览器访问，而是`main`方法触发了 SpringBoot 的自动配置，启动了内嵌 Tomcat 服务器，再加上 Spring MVC 处理请求，最终让我们能通过浏览器访问项目。

