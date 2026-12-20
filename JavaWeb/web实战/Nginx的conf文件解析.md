![](G:\JavaWeb\asset\Nginx的conf配置文件.png)

## 一、先看懂整条请求流转（核心例子）

前端浏览器访问地址：`http://localhost:90/api/depts`

完整流程：

1. 请求先到达 **Nginx（90 端口）**
2. 路径匹配上 `location ^~ /api/`，进入这块逻辑
3. `rewrite`把 URL 路径重写，删掉 `/api/`，原路径：`/api/depts` → 重写后：`/depts`
4. `proxy_pass` 将新路径转发给后端 Java 服务（8080 端口 `Tomcat/SpringBoot`）
5. 后端最终收到请求：`http://localhost:8080/depts`

> 💡一句话概括这块代码功能：
>
> **凡是以 `/api/` 开头的请求，让 Nginx 去掉 URL 里的`/api/`，再转发给 8080 后端项目。**

------

## 二、逐行指令通俗讲解

### 1. `listen 90;`

Nginx 程序监听 **90 端口**。

浏览器访问 `localhost:90` 才能连接到这个 Nginx 服务。

### 2. `location ^~ /api/ { }`

`location` = 请求路径匹配规则。

`^~ /api/`：匹配**所有以 `/api/` 开头**的请求路径。

✅匹配：`/api/depts`、`/api/user`、`/api/file/upload`

❌不匹配：`/index.html`、`/depts`

> 补充纠正PPT小错误：
>
> PPT写 “精确匹配” 是不对的。
>
> `=` 才是精确匹配；`^~` 属于**前缀匹配**，代表只要前缀是`/api/`就命中。

### 3. `rewrite ^/api/(.*)$ /$1 break;`【最难理解的一行】

作用：**重写 URL 路径，剔除`/api/`前缀**

正则拆解：

- `^/api/`：路径以 `/api/` 开头
- `(.*)`：小括号代表捕获分组，抓取`/api/`**后面所有内容**
- `$1`：代表上面括号捕获到的内容
- `break`：路径改写完成，不再执行其他匹配规则
- **本条正则末尾是`.*`，不加`$`功能不变；写上`$`属于标准化规范，明确表示匹配完整路径。**

示例演示：

|   原始请求路径   |  捕获内容   |  重写后路径  |
| :--------------: | :---------: | :----------: |
|   `/api/depts`   |   `depts`   |   `/depts`   |
| `/api/user/list` | `user/list` | `/user/list` |

### 4. `proxy_pass http://localhost:8080;`

**反向代理转发**。

把重写完成后的新请求，转发给运行在本机 8080 端口的后端 SpringBoot 项目。

------



## 三、重点思考：为什么要这么折腾？（前后端联调场景）

### 项目现状

1. **前端页面（html/js）**：交给 Nginx 部署，访问地址 `localhost:90`
2. **后端 Java 接口**：地址 `localhost:8080/depts`，接口**没有`/api`前缀**

### 前端开发习惯

前端所有接口统一添加 `/api` 前缀发起请求：

```js
axios.get("/api/depts")
```

如果没有 Nginx 处理：

浏览器请求 `localhost:90/api/depts`，Nginx 会以为要去找一个静态文件，直接 404！

### Nginx 充当 “中间人” 解决矛盾

前端代码统一写`/api/xxx`，不用改代码；

Nginx 自动删掉`/api/`，再转发给后端接口。

> 优势：前端不用区分开发环境、生产环境，接口统一带上`api`前缀。



## 四、反例：如果删掉 rewrite 会发生什么？

```nginx
location ^~ /api/ {
    # rewrite删掉！
    proxy_pass http://localhost:8080;
}
```

访问 `localhost:90/api/depts`

转发地址变为：`http://localhost:8080/api/depts`

后端接口只有 `/depts`，没有 `/api/depts`，直接 **404**。

👉 这就是必须写 rewrite 删除`/api/`的根本原因。



## 五、再来一组测试巩固

请求地址：`http://localhost:90/api/user/get/1`

1. 匹配 `/api/` 规则
2. rewrite 处理：`/api/user/get/1` → `/user/get/1`
3. 转发：`http://localhost:8080/user/get/1`