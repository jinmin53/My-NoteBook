![](G:\JavaWeb\asset\Interceptor拦截器快速入门.png)

# SpringMVC Interceptor 拦截器

Interceptor 是**SpringMVC 框架提供**的组件，作用于 Controller 控制器，对访问 Controller 的请求做拦截处理。

> 和 Filter 不一样：Filter 属于 Servlet 规范，由 Tomcat 执行；Interceptor 属于 Spring 框架，**只拦截 Controller，默认不会拦截静态资源**。

## 一、创建 & 注册（PPT 两步）

### ① 自定义拦截器类

实现`HandlerInterceptor`接口，重写 3 个方法，加上`@Component`交给 Spring 容器管理。

```java
@Component
public class DemoInterceptor implements HandlerInterceptor {

    //1. Controller方法执行【之前】执行
    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse resp, Object handler) throws Exception {
        // return true：放行，允许进入Controller层
        // return false：拦截，请求直接终止，不会进入Controller层
        return true;
    }

    //2. Controller层执行完，视图渲染【之前】执行
    @Override
    public void postHandle(HttpServletRequest req, HttpServletResponse resp, Object handler, ModelAndView mv) throws Exception {
      
    }

    //3. 整个请求全部结束，视图渲染【完成后】，最后执行，做资源清理
    //对于早期前后端混合开发时会常用到这个方法
    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse resp, Object handler, Exception ex) throws Exception {
    }
}
```

### ② 在配置类注册拦截器

创建配置类，添加`@Configuration`，实现`WebMvcConfigurer`接口，重写`addInterceptors`方法。

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Autowired
    private DemoInterceptor demoInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(demoInterceptor)
                .addPathPatterns("/**"); // 拦截哪些路径，/**代表拦截全部controller请求
                //.excludePathPatterns("/login"); // 排除指定路径，这些接口不走拦截器
    }
}
```

补充：可以通过`.order()`来设置拦截器的优先级，传递参数的值越小优先级越高，如果不调用`order()`方法设置的话，那么默认就是以拦截器的添加顺序来决定谁在前面谁在后面。