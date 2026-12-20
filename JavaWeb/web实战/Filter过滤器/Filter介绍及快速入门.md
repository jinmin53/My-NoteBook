![](G:\JavaWeb\asset\过滤器Filter.png)

![](G:\JavaWeb\asset\Filter快速入门.png)

注：需要在引导类上面加上`@ServletComponentScan`注解是因为在传统的JavWeb中 Filter 是依附于 Servlet 容器运行的，是 Servlet 生态的组件之一，想要使用Filter就必须开始Servlet组件扫描。

## 这三个方法是 Filter 接口的核心生命周期方法，执行时机如下：

1. ### init(FilterConfig filterConfig)

  执行时机：Filter 被创建时执行，整个生命周期只调用一次
  触发条件：Web 应用启动时（或 Filter 第一次被访问时，取决于 @WebFilter 的 loadOnStartup 配置）
  用途：初始化资源，如读取配置、建立数据库连接等


2. ### doFilter(ServletRequest, ServletResponse, FilterChain)

  执行时机：每次有请求经过该 Filter 时都会被Tomcat自动调用
  触发条件：客户端发起的请求路径匹配到 Filter 拦截的路径时
  用途：核心逻辑处理，如登录验证、编码设置、日志记录等
  注意：必须调用 chain.doFilter(request, response) 才能放行请求到下一个 Filter 或目标资源

  ```
  客户端发起请求（如 GET /dept/list）
      ↓
  Tomcat 判断该请求路径匹配 DemoFilter 的 urlPatterns "/*"
      ↓
  Tomcat 自动调用 DemoFilter 实例的 doFilter() 方法
      ↓
  你在 doFilter() 中决定是否放行：
    ├── chain.doFilter(request, response)  → 放行，请求继续往下走
    └── 不调用 chain.doFilter()            → 阻断，请求到此为止
      ↓
  （如果放行）请求到达目标 Servlet / Controller 处理
  ```


3. ### destroy()

  执行时机：Filter 被销毁时执行，整个生命周期只调用一次
  触发条件：Web 应用停止或重新部署时
  用途：释放资源，如关闭数据库连接、清理缓存等

------

  

#### 那么把上面三个方法串起来讲解就是：

#### 当 Servlet 容器（如 Tomcat）启动时，它会做以下事情：

#### 1. 读取你的 Filter 配置（通过 @WebFilter 注解或 web.xml）

#### 2. 通过反射创建 DemoFilter 的实例（相当于调用 `new DemoFilter()`）

#### 3. 立即调用该实例的 init() 方法所以整个流程是：

```
容器启动
  → new DemoFilter()    // 容器自动创建实例
  → demoFilter.init()   // 紧接着调用 init() 完成初始化
```

**之后每次有匹配的请求进来，容器就会调用这个已经创建好的实例的 doFilter() 方法。应用关闭时再调用该实例的 destroy() 方法，然后实例被垃圾回收。**