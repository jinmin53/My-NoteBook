![Java中包的作用](G:\Java se笔记\assets\Java中包的作用.png)

### 1. 包的作用

- 避免类名冲突（不同包可存在同名类）；
- 按功能 / 模块结构化管理代码，提升可维护性；
- 结合访问修饰符（默认 /protected）控制类的访问权限；
- 支持代码模块化复用。

### 2. 包名书写规则

- 反向域名前缀（如`com.baidu`），保证全球唯一性；
- 功能语义化（如`util`、`service`），见名知意；
- 全小写、点分隔层级、避免 Java 关键字（如`class`）。

### 3. 全类名

包名 + 类名，是类的唯一全局标识，例：`java.util.Date`（`java.util`为包名，`Date`为类名）。

### 4. 导包场景

- 无需导包：同包类；`java.lang`包下类（如`String`、`System`）；
- 需要导包：非`java.lang`且非同包的类；同时使用不同包的同名类（需用全类名，如`java.util.Date`和`com.baidu.util.Date`）。