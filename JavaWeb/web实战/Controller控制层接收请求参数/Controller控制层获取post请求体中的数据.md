![](G:\JavaWeb\asset\Controller控制层如何获取请求体中的数据.png)

# 获取 POST 请求体 JSON 数据（结合课件图讲解）

场景：客户端发送 **POST 请求**，访问路径 `/depts`

- 请求头：`Content-Type: application/json`，代表请求体的数据格式是 JSON
- **请求体 (body)**：`{"name":"教研部"}`

> POST 携带的 JSON 数据存放在 HTTP 请求体中，**不会放在 URL 地址栏**，SpringMVC 想要读取请求体，必须使用`@RequestBody`注解。

## 核心规则（课件原文）

1. JSON 格式请求体，一般使用**实体类对象**接收；
2. **JSON 的键名，必须和实体类的属性名保持一致；**
3. 方法参数上必须添加注解：`@RequestBody`。

![](G:\JavaWeb\asset\Controller控制层如何获取请求体中的数据的小结.png)
