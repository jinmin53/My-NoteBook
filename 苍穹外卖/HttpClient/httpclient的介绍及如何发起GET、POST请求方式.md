![](G:\苍穹外卖\assets\httpclient的介绍.png)

# Apache HttpClient 讲解

## 1. 是什么

Apache HttpClient 是 Apache 提供的 Java HTTP 客户端工具包。

作用：**在 Java 后端代码里，模拟浏览器，向其他服务发送 HTTP 请求，调用外部接口**。

可以发送 GET、POST 请求，携带请求头、请求参数，支持连接池，用来做服务之间的远程调用。

## 2. 核心 API

- `CloseableHttpClient`：真正的 HTTP 客户端对象，负责执行请求，用完需要关闭资源
- `CloseableHttpClient` 是**抽象类，实现了 HttpClient 接口**。
- `HttpClients`：工具类，快速创建`CloseableHttpClient`实例
- `HttpGet`：GET 请求对象，创建它就代表本次请求方式是 GET
- `HttpPost`：POST 请求对象，创建它就代表本次请求方式是 POST

> 重点一句话：**创建 Http 请求对象（HttpGet / HttpPost），本质就是指定本次 HTTP 请求用什么请求方式，同时填入请求 URL**。

## 3. 发送 HTTP 请求完整步骤

1. 创建 HttpClient 客户端对象

   用`HttpClients.createDefault()`生成`CloseableHttpClient`，相当于打开一个浏览器。

   

2. 创建 Http 请求对象（选定请求方式）

   写`new HttpGet(url)`→ 指定 GET 请求；

   写`new HttpPost(url)`→ 指定 POST 请求。

   这一步就决定了是 GET 还是 POST。POST 还可以额外设置请求体（表单、JSON 数据）。

   

3. 调用`execute`方法发送请求

   `client.execute(httpGet)`，把请求对象传给客户端，发送网络请求，拿到响应对象。

   

4. 解析响应：从响应对象获取状态码、返回的数据

5. 关闭响应、关闭客户端，释放连接资源

## 4. 最简代码示例

### GET 请求

```java
	@Test
    public void testGet() throws Exception{
        //1.通过HttpClients工具类来创建HttpClient客户端对象
        CloseableHttpClient httpClient = HttpClients.createDefault();
        //2.创建Http请求对象（指定请求方式以及url路径）
        HttpGet httpGet = new HttpGet("http://localhost:8080/user/shop/status");
        //3.执行execute方法来向指定的url路径发起请求
        CloseableHttpResponse response = httpClient.execute(httpGet);
        //4.获取本次请求的状态码
        int statusCode = response.getStatusLine().getStatusCode();
        //5.获取到本次请求所响应回来的内容（内容被封装到HttpEntity对象中，需要进行解析）
        HttpEntity entity = response.getEntity();
        //通过EntityUtils来解析
        String body = EntityUtils.toString(entity);

        log.info("本次请求响应回来的状态码：{}",statusCode);
        log.info("发起本次请求后响应体所响应回来的内容：{}",body);

        //释放资源
        response.close();
        httpClient.close();

    }
```

### POST 请求

```java
	@Test
    public void testPost() throws Exception{
        //1. 创建HttpClient客户端对象
        CloseableHttpClient httpClient = HttpClients.createDefault();
        //2. 创建Http请求对象（指定请求路径和请求方式）
        HttpPost httpPost = new HttpPost("http://localhost:8080/admin/employee/login");

        //3. 指定请求体中的数据
        //使用JSONObject来构建请求体中的内容
        //（注意：这里使用的JSONObject 是 com.alibaba.fastjson.JSONObject）
        //构建得到的结果是{"username":"admin","password":"123456"}
        JSONObject jsonObject = new JSONObject();
        jsonObject.put("username","admin");
        jsonObject.put("password","123456");
        
StringEntity entity = new StringEntity(jsonObject.toString(), ContentType.APPLICATION_JSON);
        //设置请求体的编码方式
        entity.setContentEncoding("utf-8");
        httpPost.setEntity(entity);

        //4. 通过execute方法来发起请求
        CloseableHttpResponse response = httpClient.execute(httpPost);

        //获取到本次请求响应的状态码
        int statusCode = response.getStatusLine().getStatusCode();
        //获取到本次响应体响应回来的数据并通过EntityUtils来解析
        HttpEntity responseEntity = response.getEntity();
        String body = EntityUtils.toString(responseEntity);

        log.info("本次响应体响应回来的数据：{}",body);
        log.info("本次请求响应回来的状态码：{}",statusCode);

        //释放资源
        response.close();
        httpClient.close();

    }
```

补充依赖（FastJSON）

```xml
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>fastjson</artifactId>
    <version>1.2.76</version>
</dependency>
```



## 面试精简背诵版

HttpClient 是 Apache 的 HTTP 客户端工具，用于 Java 后端发起 HTTP 调用。

步骤：①创建 HttpClient 客户端；②创建 HttpGet/HttpPost 请求对象（这一步就是指定请求是 GET 还是 POST，填写请求地址）；③调用 execute 发送请求；最后解析响应、关闭资源。

> 补充区分：
>
> HttpGet、HttpPost 都继承 HttpRequest，不同的类就对应不同的 HTTP 请求方法。