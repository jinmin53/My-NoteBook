![](G:\JavaWeb\asset\JUnit在单元测试中的优点.png)

![](G:\JavaWeb\asset\JUnit的使用案例.png)

# 同学们，今天我们来讲开发中必用的单元测试框架：JUnit

在写后端代码时，我们写完一个方法、一个业务逻辑，总不能每次都启动整个项目去测试吧？又慢又麻烦。

这时候就需要一个专门用来**快速、单独测试代码片段**的工具 ——**JUnit**，它是 Java 生态里最标准、最常用的**单元测试框架**，而且和 Maven 天生就是一对好搭档。

------

## 一、先搞懂：JUnit 是干嘛的？

- **单元测试**：只测试项目里**某一个方法、某一个小功能**，不牵扯整个项目启动、数据库连接池、前端页面等。
- **JUnit**：就是帮我们写、运行单元测试的标准框架，能自动执行测试、判断结果对不对。

以前我们测试：

写`main`方法 → 调用业务代码 → 看输出 → 用完删掉。

现在用 JUnit：

直接写测试方法 → 一键运行 → 自动告诉你**成功还是失败**，测试代码可以一直保留，方便以后改完代码再测一遍。

------

## 二、Maven 中引入 JUnit（现在主流用 JUnit 5）

JUnit 本身也是一个 jar 包，所以我们直接在`pom.xml`里配依赖就行。

企业里现在统一用 **JUnit 5 (Jupiter)**，这是最新稳定版。

```xml
<dependencies>
    <!-- JUnit 5 核心依赖 -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <!-- 测试 API 接口包 -->
        <artifactId>junit-jupiter-api</artifactId>
        <version>5.9.2</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-engine</artifactId>
        <version>5.9.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

注意这里的：

- `<scope>test</scope>`：表示这个包**只在测试阶段使用**，正式打包不会打进项目里。

- ### 1. `junit-jupiter-api` （测试 API 接口包）

  ```xml
  <artifactId>junit-jupiter-api</artifactId>
  ```

  **作用：给【程序员写代码】用的**

  - 提供我们写测试时**必须用到的所有注解、API**
  - 比如：`@Test` 测试注解、`@BeforeEach` 前置注解、断言方法 `assertEquals` 等
  - 它只是**定义规范**，**没有任何运行能力**

  ### 2. `junit-jupiter-engine` （测试引擎包）

  ```xml
  <artifactId>junit-jupiter-engine</artifactId>
  ```

  **作用：给【工具运行代码】用的**

  - 是 JUnit 5 的**核心运行引擎**
  - 负责：在 IDEA / Maven 中**找到测试方法 → 执行测试 → 生成测试结果**
  - 没有它，你的测试代码**根本跑不起来**，只会报错！

------

## 三、JUnit 5 最常用的核心注解（必须背会）

我们写测试类，全靠注解来标记，下面这些是开发天天用的：

![](G:\JavaWeb\asset\JUnit常见注解.png)

下面是`@DisplayName`和`@ParameterizedTest`以及`@ValueSource`代码演示：

`通过参数化测试的方法是可以在单元测试方法中声明形参的。`

![](G:\JavaWeb\asset\DisplayName注解和参数化测试代码示例.png)



## 四、最重要的功能：断言 Assertions

在 JUnit 单元测试中，为什么要使用断言？

- 单元测试方法运行不报错，不代表业务方法没问题。
- 通过断言可以检测方法运行结果是否和预期一致，从而判断业务方法的正确性
- `Assertions.assertXxxx(...)`  `Assertions`是Junit中的一个工具类。

测试不能只 “跑一遍”，必须**自动判断结果对不对**，这就叫**断言**。

常用断言方法（`org.junit.jupiter.api.Assertions`）：

![](G:\JavaWeb\asset\断言.png)

只要断言不通过，JUnit 就直接标红，告诉你哪里错了。上述图中的最后一个方法`Assertions.assertThrows()方法，第一个参数是我们期望抛出的异常，第二个参数是要去传递Executable接口的实现类对象，然后在传递匿名内部类重写方法中调用会抛出异常的程序。`

------

## 五、一个完整的小例子

### 1）先写一个业务类（要被测试的类）

```java
public class Calc {
    // 加法方法
    public int add(int a, int b) {
        return a + b;
    }
}
```

### 2）在 Maven 标准测试目录下写测试类

Maven 规定测试代码必须放在：

```java
src/test/java/你的包名/XXXTest.java
```

测试类：

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

@DisplayName("计算器测试类")
public class CalcTest {

    @Test
    @DisplayName("测试加法 1+1")
    public void testAdd() {
        Calc calc = new Calc();
        int result = calc.add(1, 1);

        // 断言：预期是2，实际是result
        assertEquals(2, result);
    }
}
```

直接运行这个`@Test`方法：

- 绿勾：测试通过，代码没问题
- 红叉：测试失败，结果不对或抛异常

------

## 六、JUnit + Maven 生命周期

还记得我们讲的 Maven 生命周期吗？

Maven 里有一个阶段：

```
mvn test
```

执行这条命令时：

1. Maven 自动编译主代码
2. 自动编译测试代码
3. **自动运行所有 JUnit 测试**
4. 任何一个测试失败，构建直接失败，不让你打包

这就是企业里的**质量把关**：测试不过，代码别想上线。

------

## 七、简单总结

1. **JUnit 是 Java 标准单元测试框架**，用来快速测试单个方法；
2. 配合 Maven 使用，依赖加`<scope>test</scope>`；
3. 核心注解：`@Test`、`@BeforeEach`、`@AfterEach`；
4. 核心功能：**断言（assertEquals/assertTrue）**，自动判断结果对错；
5. Maven 命令`mvn test`，可以一次性跑完全部测试，保证代码质量。

以后写 Service 层、工具类，都先用 JUnit 测一遍，这是正规后端开发的基本习惯。

------



### 补充：以前我们在测试代码时通常都是写在`main`方法当中的，但是当开发一个很大规格的项目时，你把所有的测试代码都写在`main`方法时，你会遇到这些麻烦：

### 1. 一个 main 装不下所有测试，越写越乱

- 项目里有几十、上百个方法要测，全都塞 main 里，代码又长又乱；
- 想**只测其中一个方法**，做不到！一运行就是全部跑一遍，极其浪费时间。

### 2. 没有自动断言，全靠人眼盯控制台，极易出错

- main 里只能 `System.out.println` 打印结果，**自己看对不对**；
- 测试多了，看漏一眼、看错一个数字，bug 就悄悄溜过去了；
- 没有统一的成功 / 失败标记，全靠人工判断。

### 3. 无法重复使用、无法分类管理

- 测试代码和业务代码混在一起，想删不敢删，想留又乱；
- 不能分组测试（比如只测 Service 层、只测工具类），管理完全失控。

## 换成 JUnit 测试方法，这些问题全解决

1. **每个方法独立测试，想跑哪个跑哪个**

   一个 `@Test` 对应一个测试功能，IDEA 里点一下就能单独运行，互不干扰。

   

2. **自带断言机制，自动判断对错，不用人眼看**

   `assertEquals(2, result)`，不对直接标红，清晰无误。

   

3. **可以批量运行、分组运行、按包运行**

   一键跑整个项目所有测试，立刻统计：成功多少、失败多少。

   

4. **完美对接 Maven 生命周期**

   执行 `mvn test`，Maven 自动扫描所有 `src/test/java` 下的 `@Test` 方法，

   **只要有一个测试失败，构建直接终止**，从根源防止烂代码上线。

   

5. **拥有完整测试生命周期**

   `@BeforeEach` / `@AfterEach` 统一初始化、销毁资源，代码极简不重复。
   
   

## 一句话核心答案

==`main` 方法只是 Java 程序**唯一的程序入口**，它是给**整个项目运行**用的，不是给**批量、规范、自动化测试**用的。==



