![](G:\JavaWeb\asset\Restful开发风格.png)

# 课堂讲解文稿：RESTful（REST 风格）接口开发

同学们，我们今天学习**RESTful 开发风格**，它是目前前后端分离项目里，企业统一使用的接口设计规范。

先记住一句话：**REST 不是框架，不是技术，是一套接口设计的架构规范。**

REST 全称：`REpresentational State Transfer`，表述性状态转移。

## 一、先对比：传统 URL 写法 VS REST 风格 URL（对照第一张 PPT 表格）

### 传统开发接口（旧写法）

|        URL 地址         | 请求方式 |   功能   |
| :---------------------: | :------: | :------: |
|  `/user/getById?id=1`   |   GET    | 查询用户 |
|    `/user/saveUser`     |   POST   | 新增用户 |
|   `/user/updateUser`    |   POST   | 修改用户 |
| `/user/deleteUser?id=1` |   GET    | 删除用户 |

传统写法存在很大问题：

1. **URL 路径里面包含动词**：`getById`、`saveUser`、`deleteUser`，把 “操作行为” 写在了地址里；
2. **请求方式语义混乱**：新增、修改都用 POST；查询、删除都用 GET，无法依靠请求方式区分操作；
3. 接口杂乱、没有统一标准，也就是 PPT 标注的：**不规范、难维护**。

## 二、RESTful 的两大核心设计思想（重点，对应思考题第 1 题）

1. **URL 只用来定位【资源】，URL 中只写名词，不能出现动词！**

   资源：我们操作的数据，例如用户、商品、订单。

   ✅正确：`/users`、`/users/1`

   ❌错误：`/getUser`、`/deleteUser`

   

2. **依靠 HTTP 请求方式（HTTP 动词）描述要执行什么操作**

   地址只代表 “操作谁”，请求方式代表 “干什么”。

   

## 三、REST 规定 4 种基础请求方式（对应思考题第 2 题）

- **GET**：查询资源
- **POST**：新增资源
- **PUT**：修改资源
- **DELETE**：删除资源

我们再看表格里标准 REST 示例：

|          REST 风格 URL          | 请求方式 |       含义       |
| :-----------------------------: | :------: | :--------------: |
| `http://localhost:8080/users/1` |   GET    | 查询 id=1 的用户 |
| `http://localhost:8080/users/1` |  DELETE  | 删除 id=1 的用户 |
|  `http://localhost:8080/users`  |   POST   |     新增用户     |
|  `http://localhost:8080/users`  |   PUT    |     修改用户     |

🔥大家发现关键点了吗？

**完全相同的 URL 地址，请求方式不一样，代表的业务操作完全不同！**

补充小常识（行业习惯）：

资源名词一般使用**复数**：`users`、`goods`、`orders`

- `/users`：代表全部用户集合
- `/users/1`：代表集合中编号为 1 的单个用户

## 四、通俗总结区别

传统接口：**URL 写死做什么操作**

REST 接口：**URL 找资源，请求方式决定做什么操作**



![](G:\JavaWeb\asset\Restful开发风格小结.png)