![](G:\JavaWeb\asset\Maven聚合.png)

# Maven 聚合

## 1. 聚合是什么

聚合就是把多个 Maven 子模块，组织成一个整体。**在聚合父工程执行一次构建命令，就可以批量构建全部子模块**。

## 2. 聚合工程

充当聚合的父工程，一般是一个空工程，**只有 pom.xml 文件，没有 Java 业务代码**。

### 作用

不使用聚合：你需要进入每一个子模块文件夹，逐个执行编译、打包命令，操作繁琐。

使用聚合：直接在聚合父工程执行`mvn clean install`，Maven 自动处理全部子模块。

## 3. 代码实现：`<modules>`标签

写在聚合父工程的 pom.xml 中，用来声明包含哪些子模块。

> 路径写法要看文件夹结构：
>
> ![](G:\JavaWeb\asset\不同层级结构relativePath标签的书写不同.png)

1. 如果**子模块与父工程文件夹平级**

```xml
<modules>
    <module>../tlias-pojo</module>
    <module>../tlias-utils</module>
    <module>../tlias-web-management</module>
</modules>
```

`../`代表向上退一层目录去找子模块文件夹。

1. **子模块嵌套放在父工程文件夹内部**

```xml
<modules>
    <module>tlias-pojo</module>
    <module>tlias-utils</module>
    <module>tlias-web-management</module>
</modules>
```

## 4. 重要注意点

> `<module>`标签书写的先后顺序，**不代表真实构建顺序**。
>
> Maven 会自动分析模块之间的依赖关系，自动决定构建顺序。

举例：`tlias‑web‑management`依赖`utils`，`utils`依赖`pojo`。

不管 modules 标签内顺序怎么写，构建顺序永远是：`tlias‑pojo` → `tlias‑utils` → `tlias‑web‑management`。

## 5. 聚合 和 继承 的区别（面试高频）

很多人混淆，两者功能完全独立，可以单独使用，也可以同时使用。

- **继承（`<parent>`）**：写在**子工程 pom**。子模块声明自己的父工程，用来继承配置、做版本锁定，解决依赖版本统一。
- **聚合（`<modules>`）**：写在**父工程 pom**。父工程声明自己包含哪些子模块，用来批量编译打包构建项目。

在 tlias 项目中`tlias‑parent`同时承担两个角色：

1. 作为父工程，给子模块做继承，统一锁定依赖版本；
2. 作为聚合工程，通过 modules 管理所有子模块，实现一键构建。

> 拓展：可以只聚合不继承；也可以只继承不聚合。二者没有强制绑定。