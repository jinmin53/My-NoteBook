![](G:\JavaWeb\asset\Vue工程的创建.png)

## 1. 先解释你截图里的命令

```
npm create vue@3.3.4
```

这里的 `@3.3.4` 就是**指定脚手架工具 create-vue 的版本号**。 npm 看到这个，会临时下载 `create-vue@3.3.4` 这个版本的工具，用它来帮你创建项目。

## 2. 版本对应关系

**create-vue 脚手架的版本号，和它生成的 Vue 项目里 Vue 框架的版本号是对应的。**

也就是说：

- 你想创建 **Vue 3.3.4** 版本的项目 → 用 `npm create vue@3.3.4`
- 你想创建 **最新版 Vue** 的项目 → 用 `npm create vue@latest`
- 你想创建 **Vue 3.4.x** 的项目 → 用 `npm create vue@3.4`

> 本质上就是：**不同版本的 create-vue 工具，内置了对应版本的项目模板**，你选哪个版本的脚手架，它就给你生成对应版本的 Vue 项目骨架。
>
> 补充：如果在使用脚手架创建Vue项目时不指定版本号，默认是使用最新的版本。且npm 自带全局缓存，同一个版本的 `create-vue` 只下载一次，第二次直接用缓存，不会重复下载；换版本号才会重新拉取，和 Maven 本地仓库一个道理。

![](G:\JavaWeb\asset\Vue项目-安装依赖.png)

------



![](G:\JavaWeb\asset\Vue项目结构.png)

# Vue 项目结构详解

## 一、根目录文件 / 文件夹

### 1. node_modules（第三方依赖）

所有 `npm install` 下载的第三方包都堆在这里面，相当于 **Java 里的本地 Maven 仓库**。

> 这个文件夹通常几百 MB，**不用提交到 Git**，每个人拿到项目自己 `npm install` 就行。

### 2. src（源代码，你最常待的地方）

所有你写的业务代码都放这里，相当于 **Java 里的 `src/main/java`**。 下面单独展开讲。

### 3. public（公共静态资源）

放不需要编译处理的静态文件，比如网站图标 `favicon.ico`、不常改动的 HTML 模板。 里面的文件会**原封不动**打包到最终产物里。

### 4. package.json（项目配置，相当于 pom.xml）

记录项目名、版本、用了哪些依赖、版本号、启动 / 打包命令。 别人拿到项目，先看这个文件，跑 `npm install` 就能把所有依赖装齐。

### 5. package-lock.json（依赖锁定文件）

记录每次安装时**精确版本号**，保证团队每个人装的依赖版本完全一致，防止 "我电脑上能跑你电脑上跑不了"。

> 类比 Maven：pom.xml 是你声明要什么，lock 文件是实际锁定的精确版本。

### 6. vite.config.js（项目配置文件）

Vite 构建工具的配置入口，用来改端口号、配置代理、打包优化等。 比如改端口号就是在这里改：

```js
server: {
  port: 8080  // 默认5173，改成8080
}
```

### 7. index.html（页面模板）

项目的 HTML 入口，整个应用最终就挂在这一个 HTML 页面里。

> 单页应用（SPA）：不管你点哪个菜单，其实都是在这一个 HTML 页面里切换组件，不会真的跳转新页面。

### 8. 其他

- `.gitignore`：Git 忽略配置，告诉 Git 哪些文件不用提交（比如 node_modules）
- `README.md`：项目说明文档
- `.vscode`：编辑器配置

------

## 二、src 目录（重点）

### 1. main.js（入口文件）

整个项目的 JS 入口，相当于 **Java 的 main 方法**。 它做了三件事：

1. 引入 Vue
2. 创建 Vue 应用实例
3. 把 App.vue 根组件挂载到 index.html 的指定位置上

```js
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')  // 把App.vue挂到index.html里id="app"的div上
```

### 2. App.vue（根组件）

整个应用的最顶层组件，所有页面、所有组件都最终嵌套在它里面。 相当于 **HTML 里的 `<body>` 标签**，是所有内容的容器。

### 3. components（通用组件目录）

存放**可以复用的公共组件**，比如：

- 头部导航栏组件
- 底部版权组件
- 弹窗组件
- 表格组件

> 注意：这里放的是**通用组件**，不是页面。页面一般放在 views/pages 目录里（截图里没展开，实际项目会有）。

### 4. assets（静态资源目录）

存放项目里用到的**图片、字体、CSS 样式**等，和 public 的区别：

- assets 里的资源会被 Vite 编译处理（比如图片压缩、CSS 打包）
- public 里的资源原封不动搬过去