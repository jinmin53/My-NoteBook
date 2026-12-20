![Swagger的介绍](G:\苍穹外卖\assets\Swagger的介绍.png)



代码示例：

```java
@Bean
    public Docket docket() {
        ApiInfo apiInfo = new ApiInfoBuilder()
                .title("苍穹外卖项目接口文档")
                .version("2.0")
                .description("苍穹外卖项目接口文档")
                .build();
        Docket docket = new Docket(DocumentationType.SWAGGER_2)
                .apiInfo(apiInfo)
                .select()
                .apis(RequestHandlerSelectors.basePackage("com.sky.controller"))
                .paths(PathSelectors.any())
                .build();
        return docket;
    }

    /**
     * 设置静态资源映射
     * @param registry
     */

// 告诉 Spring MVC，当浏览器请求 /doc.html 或 /webjars/** 时，要去 classpath
// 下的 META-INF/resources/ 目录里找对应的文件返回。而之所以必须手写，是因为你这个类
// extends WebMvcConfigurationSupport，把 Spring Boot 的 MVC 自动配置整个关掉了，原本
// 自动帮你做的映射没了，只能自己补。
    protected void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/doc.html").addResourceLocations("classpath:/META-INF/resources/");
        registry.addResourceHandler("/webjars/**").addResourceLocations("classpath:/META-INF/resources/webjars/");
    }
```

1. ### docket () 生成 Knife4j 接口文档

`@Bean`：把 Docket 对象存入 IOC 容器。Docket 是 Knife4j (Swagger) 的核心对象。

`ApiInfo`：设置接口文档页面展示信息：标题、版本、描述。

`.apis(RequestHandlerSelectors.basePackage("com.sky.controller"))`指定扫描`com.sky.controller`包下所有 Controller，自动提取接口生成文档。**包名写错接口文档就为空。**

`.paths(PathSelectors.any())`：该包下所有接口路径全部生成文档。



### 两个核心方法，千万不要搞混

1. **addResourceHandler ("访问路径")**

   浏览器在地址栏输入的 URL，对外暴露的访问地址。

   这里写`/doc.html`，浏览器访问：`http://localhost:8080/doc.html`

   

2. **addResourceLocations ("真实文件位置")**

   文件实际存放的位置。

   `classpath:`代表项目的`resources`目录。

> `doc.html`**不是我们写的文件**，它存在于 knife4j 的 jar 包里面，就在`META‑INF/resources/`下，如果不指定接口文档的静态资源文件（如：html、js、css）则在访问该在线接口调试文档时会出现404找不到该资源的情况。

### 第二行代码

```java
registry.addResourceHandler("/webjars/**")
        .addResourceLocations("classpath:/META‑INF/resources/webjars/");
```

接口文档页面依赖的 js、css 样式文件，访问`/webjars/xxx`就去对应目录拿资源。



**补充：如果在开发阶段使用了像`Apifox`这样的接口调试工具，可以选择不在在线接口调试中进行调试，但`Knife4j`的代码还是建议保留。**