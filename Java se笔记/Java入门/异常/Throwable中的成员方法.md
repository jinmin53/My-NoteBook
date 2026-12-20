![](G:\Java se笔记\assets\Throwable接口中的成员方法.png)

# Throwable 三个常用成员方法精讲

这三个方法都是 `Throwable` 类的核心方法，所有异常对象（包括 `Exception` 和 `Error`）都可以直接调用，它们的作用都是获取 / 打印异常信息，**区别在于信息的详细程度和用途**。

我们用最经典的「除数为 0」异常，来演示每个方法的效果：

```java
public class ExceptionMethodsDemo {
    public static void main(String[] args) {
        try {
            // 制造算术异常：除数为0
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            // 分别调用三个方法
            System.out.println("=== 调用 getMessage() ===");
            System.out.println(e.getMessage());

            System.out.println("\n=== 调用 toString() ===");
            System.out.println(e.toString());

            System.out.println("\n=== 调用 printStackTrace() ===");
            e.printStackTrace();
        }
    }
}
```

------

## 一、`public String getMessage()`

### 1. 方法说明

返回异常的**详细消息字符串**，也就是异常的核心错误描述，是最简短的信息。

### 2. 示例输出

```java
=== 调用 getMessage() ===
/ by zero
```

### 3. 特点与用途

- 只返回**错误的核心描述**，没有异常类名，也没有栈追踪
- 适合给用户展示错误信息（比如前端提示、用户日志），不会暴露技术细节
- 不同异常的消息内容由 JDK 定义，比如空指针异常返回`null`相关的描述，数组越界返回下标错误的描述

------

## 二、`public String toString()`

### 1. 方法说明

返回异常的**简短描述字符串**，包含「异常类名 + 消息」两部分，比`getMessage()`多了异常的类型信息。

### 2. 示例输出

```java
=== 调用 toString() ===
java.lang.ArithmeticException: / by zero
```

### 3. 特点与用途

- 格式固定：`异常类名: 消息字符串`
- 比`getMessage()`多了异常类型，适合日志中简要记录错误，方便判断是什么类型的异常
- 本质是重写了`Object`类的`toString()`方法，所以异常对象直接打印时，默认调用的就是这个方法

------

## 三、`public void printStackTrace()`

### 1. 方法说明

**直接在控制台打印异常的完整栈追踪信息**，包含：异常类名、消息、以及异常发生时的调用栈（从错误行到 main 方法的所有调用路径）。

### 2. 示例输出

```java
=== 调用 printStackTrace() ===
java.lang.ArithmeticException: / by zero
    at ExceptionMethodsDemo.main(ExceptionMethodsDemo.java:7)
```

### 3. 特点与用途

- 最详细的异常信息，包含**错误发生的位置**（类名、方法名、行号），开发调试时必用
- 输出格式：先打印`异常类名: 消息`，再打印栈追踪（`at 类名.方法名(文件名:行号)`）
- 是`void`方法，没有返回值，直接输出到控制台（标准错误流）
- **生产环境不建议直接使用**：会输出大量信息，影响性能，且可能泄露代码路径等敏感信息，建议用日志框架（如 log4j、slf4j）记录

------

## 三个方法对比总结

|       方法名        |  返回值  |     信息详细程度     |        核心用途        |
| :-----------------: | :------: | :------------------: | :--------------------: |
|   `getMessage()`    | `String` | 仅错误消息（最简短） |   用户提示、简单日志   |
|    `toString()`     | `String` | 异常类名 + 错误消息  |      简要日志记录      |
| `printStackTrace()` |  `void`  | 完整栈追踪（最详细） | 开发调试，定位错误位置 |

------

## 补充说明

- 这三个方法的调用顺序不影响结果，都是基于当前异常对象的信息输出
- 自定义异常时，可以通过构造方法传入消息字符串，`getMessage()`就会返回你自定义的消息
- 生产环境中，通常会用日志框架的`error(e)`方法来记录异常，而不是直接调用`printStackTrace()`