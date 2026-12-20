## 1. 静态资源文件存放位置

存放目录：`resources/static/`

Spring Boot 会自动暴露该目录下资源，不需要编写额外代码。

访问映射规则：

- `static/user.html` → `http://localhost:8080/user.html`
- `static/js/xxx.js` → `http://localhost:8080/js/xxx.js`

## 2. @ResponseBody 作用

作用：把方法返回值直接塞进 HTTP 响应体，不会去寻找 HTML 模板页面。**如果返回的是对象或者是集合会先转为JSON格式再进行返回。**

代码示例：

```java
@RequestMapping("/list")
public List<User> handle(){
    return data; // 一个 User 对象的集合
}
```

加上 `@ResponseBody` 后，Spring Boot 自动将集合转为 JSON 返回浏览器：

```json
[
    {"id":1,"username":"zhangsan","password":"123","name":"张三","age":20,"updateTime":"2025-01-01 12:00:00"},
    {"id":2,"username":"lisi","password":"456","name":"李四","age":25,"updateTime":"2025-01-02 13:00:00"}
]
```

## 3. @RestController

等式：`@RestController = @Controller + @ResponseBody`

属于组合注解，同时集成两个注解功能：

|     注解      |                作用                 |
| :-----------: | :---------------------------------: |
|  @Controller  |     标记这是一个 Controller 类      |
| @ResponseBody | 返回值直接写入响应体（自动转 JSON） |

说明：

类上标注 `@RestController`，类内部所有方法自动具备「返回值转 JSON」能力，无需给每个方法单独添加 `@ResponseBody`。

## 一句话总结

静态文件放在 `static/` 目录可直接访问；Controller 添加 `@ResponseBody` 后，方法返回值自动转换成 JSON 返回给前端。