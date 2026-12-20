![](G:\JavaWeb\asset\Maven的继承.png)

![](G:\JavaWeb\asset\Maven继承关系的实现.png)

# Maven 继承知识点

## 1、Maven 继承概念

Maven 继承描述**两个 Maven 工程之间的关系**，和 Java 类继承思想类似，子工程可以继承父工程 pom.xml 中的配置，最核心是继承依赖配置。

- 作用：**简化依赖配置、统一管理项目依赖版本**
- 实现语法：在子模块 pom 中写`<parent>`标签

### Maven 三种打包方式

1. **jar**：普通业务模块打包；SpringBoot 项目绝大多数打 jar 包，内置 Tomcat，直接`java‑jar`命令运行。
2. **war**：传统 web 项目打包，需要部署到外部独立 Tomcat 服务器运行。
3. **pom**：专门用于父工程 / 聚合工程；**该模块不能写业务 Java 代码，只做依赖版本管理**。父工程必须指定`packaging>pom</packaging>`。

## 2、Maven 继承完整实现步骤

1. 创建父工程（示例`tlias‑parent`），打包方式设置为`pom`；父工程自身还可以继承 SpringBoot 官方父工程`spring‑boot‑starter‑parent`，统一 Spring 相关组件版本。
2. 在每一个子工程的 pom.xml 中，通过`<parent>`标签配置继承，指定父工程的`groupId`、`artifactId`、`version`。
3. 在父工程中配置所有子模块共用的依赖，子工程会自动继承父工程的依赖。

### 重要细节

1. 子工程配置继承之后，子模块的`groupId`可以省略，会自动继承父工程的 groupId。
2. **版本覆盖规则**：如果父、子工程同时配置同一个依赖，但版本不同，**子工程的版本优先级更高，子覆盖父**。

## 3、`relativePath`标签作用

```xml
<relativePath>../tlias-parent/pom.xml</relativePath>
```

- 作用：**指定父工程 pom.xml 文件的本地相对路径**。
- 开发阶段，父子模块在同一个本地项目文件夹，Maven 优先按照`relativePath`路径，直接去本地磁盘寻找父工程 pom 文件。
- 如果不写`relativePath`，Maven 不会读取本地文件夹，直接去本地 Maven 仓库 / 远程仓库查找父工程。

> 注意：父工程执行`mvn install`安装到本地仓库之后，该标签可以写为`<relativePath/>`空标签。

## 4、Maven 继承规则：支持多重继承，不支持多继承

1. ✅**多重继承（链式继承）允许**

> 链式向上传递：A 继承 B，B 继承 C。一层一层向上传递。
>
> 示例：子模块`tlias‑pojo` 继承 `tlias‑parent`；`tlias‑parent`又继承`spring‑boot‑starter‑parent`。
>
> 一层一层向上继承配置，这就是多重继承，Maven 完全支持。

2. ❌**多继承不允许**

> 多继承：一个子工程**同时直接继承两个不同的父工程**。
>
> Maven 不允许，一个 pom 文件里面只能写一个`<parent>`标签，不能同时指定两个父工程。

> 如果需要复用多套父工程的依赖，不能用继承，解决方案：使用`dependencyManagement`版本管理，或者直接引入依赖。

> 类比 Java：Java 类也是单继承，只能继承一个父类，但可以链式多层继承。Maven pom 继承规则和这个类似。

![](G:\JavaWeb\asset\Maven的继承小结.png)



------

![](G:\JavaWeb\asset\不同层级结构relativePath标签的书写不同.png)

## 结构 1：左边截图，所有模块平级（同级目录）

文件夹结构：

```plaintext
项目总文件夹
├─ tlias‑parent     #父工程
├─ tlias‑pojo       #子工程
├─ tlias‑utils      #子工程
└─ tlias‑web‑management #子工程
```

父工程文件夹 和 各个子工程文件夹，处在同一个层级。

站在子工程（比如`tlias‑pojo`）内部，要先回退上一级`../`，再进入`tlias‑parent`找到 pom.xml。

```xml
<parent>
    <groupId>com.itheima</groupId>
    <artifactId>tlias-parent</artifactId>
    <version>1.0‑SNAPSHOT</version>
    <!-- 平级结构写法 -->
    <relativePath>../tlias-parent/pom.xml</relativePath>
</parent>
```

## 结构 2：右边截图，子模块嵌套在父工程文件夹内部

```plaintext
tlias‑parent    #父工程根文件夹，父pom就在这里
├─ tlias‑pojo       #子工程
├─ tlias‑utils      #子工程
└─ tlias‑web‑management #子工程
```

所有子工程文件夹，全部放在父工程`tlias‑parent`文件夹里面。

站在子工程内部，只需要向上回退一层，就直接找到父工程的 pom.xml。

```xml
<parent>
    <groupId>com.itheima</groupId>
    <artifactId>tlias-parent</artifactId>
    <version>1.0‑SNAPSHOT</version>
    <!-- 子模块嵌套在父工程内部的写法 -->
    <relativePath>../pom.xml</relativePath>
</parent>
```

## 补充知识点

1. `../`代表向上退回一级文件夹。
2. 当父工程执行过`mvn install`，已经安装到本地 Maven 仓库，两种结构都可以写空标签：`<relativePath/>`，此时 Maven 直接从本地仓库读取父 pom，不再查找本地磁盘文件路径。