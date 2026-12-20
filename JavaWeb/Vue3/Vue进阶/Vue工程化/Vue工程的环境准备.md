![Vue工程的环境准备](G:\JavaWeb\asset\Vue工程的环境准备.png)

![node.js的安装](G:\JavaWeb\asset\node.js的安装.png)

![](G:\JavaWeb\asset\npm指令的含义.png)



1、下载完`node.js`之后需要以**管理员身份**验证 `node -v` 和 `npm -v`两个指令来查询`node.js`的版本号

2、 **配置npm的全局安装路径：**`npm config set prefix "D:\develop\NodeJS（node.js的安装路径）"`

3（可选）、**切换为淘宝镜像，加速下载：**`npm config set registry https://registry.npmmirror.com`

# npm 详解

## 1. 是什么

**npm = Node Package Manager（Node 包管理器）**，是 Node.js 自带的官方包管理工具。 它的作用：**从远程仓库下载、安装、管理前端项目依赖的第三方代码库**。

> 你是 Java 后端的话，一句话就能理解：**npm 对前端，就相当于 Maven 对 Java 后端**。 Maven 中央仓库 = npm 远程仓库；pom.xml = package.json；mvn install = npm install。

------

## 2. npm install 干了啥

截图里的流程图就是这个意思：

```
你的电脑（本地项目）  ——npm install xxxx——>  远程仓库（存了海量前端包的服务器）
```

执行 `npm install axios` 时，npm 做了三件事：

1. 去远程仓库（[npmjs.com](https://npmjs.com)）找到 axios 这个包
2. 把它下载到你项目的 `node_modules` 文件夹里
3. 在 `package.json` 里记录一下 "这个项目用了 axios"，方便别人拿到项目后一键安装

------

## 3. 常见 npm 指令

表格

| 指令                                   | 作用                                     | 类比 Maven             |
| -------------------------------------- | ---------------------------------------- | ---------------------- |
| `npm init -y`                          | 初始化项目，生成 `package.json` 配置文件 | 新建 Maven 项目        |
| `npm install 包名`（简写`npm i 包名`） | 安装指定的第三方包                       | pom.xml 里加依赖       |
| `npm install`（不加包名）              | 按 package.json 把项目所有依赖装一遍     | mvn dependency:resolve |
| `npm uninstall 包名`                   | 卸载某个包                               | 删 pom.xml 里的依赖    |
| `npm run dev`                          | 启动开发服务器（跑前端项目）             | 启动 SpringBoot 主类   |
| `npm run build`                        | 打包项目，生成上线用的静态文件           | mvn package 打 jar 包  |

------

## 4. 两个核心文件（面试常问）

### package.json

相当于 **pom.xml**，记录项目的基本信息、用了哪些依赖、版本号。 别人拿到你的项目，先看这个文件，跑 `npm install` 就能把所有依赖装齐，不用自己一个个下。

### node_modules

相当于 **本地 Maven 仓库**，所有下载下来的第三方包都堆在这里面。 这个文件夹通常几百 MB，**不用提交到 Git**，大家拿到项目自己 install 就行。

------

## 5. 一句话总结

npm 就是 Node.js 自带的前端包管理工具，`npm install xxx` 就是从远程仓库下载第三方代码包到本地项目，和 Maven 从中央仓库拉依赖到本地仓库是一个道理。