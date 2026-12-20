![](G:\JavaWeb\asset\接收同一个请求参数的多个值.png)

# 为什么 List 集合接收需要加 `@RequestParam`，数组却不用

请求地址：`DELETE /emps?ids=1,2,3`，参数放在**URL 问号后面（查询参数 queryString）**

## 1、方式一：数组 `Integer[] ids`（不需要注解）

SpringMVC 对**数组类型做了特殊支持**，可以自动识别 URL 查询参数，自动把 `ids=1,2,3` 按逗号切割，封装成数组对象。

所以可以省略 `@RequestParam`，直接拿到数据。

## 2、方式二：`List<Integer> ids` 必须加 `@RequestParam`

### 核心原因

1. 对于集合类型`（List、Set、Map 等）`，Spring 不会自动从 URL 查询参数中解析。
2. `@RequestParam` 的作用是明确告诉 Spring：这个参数要从 HTTP 请求的查询参数（query params）或表单数据中获取。



## 两种注解分工要分清

1. **`@RequestParam List<Integer> ids`**

   数据源：`URL?ids=1,2,3` 查询字符串

   作用：告诉 Spring：**从 url 参数拿，逗号分割字符串封装成 List 集合**。对应本节课批量删除。

   

2. **`@RequestBody List<Integer> ids`**

   数据源：http 请求体 body，前端传 JSON 数组 `[1,2,3]`

   作用：告诉 Spring：**读取请求体里面的 JSON 数据，解析成 List**。

