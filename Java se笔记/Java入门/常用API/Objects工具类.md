# Java API 工具类：Objects 类 讲解

同学们好！

上节课我们学了 **Object 类**——Java 所有类的**根父类**。但它有一个致命痛点：**如果对象是 null，调用它的方法会直接报空指针异常（NullPointerException）**！

为了解决这个问题，Java 7 专门推出了一个**静态工具类 ——`Objects`**。它和 `Object` 名字几乎一样，功能却是互补的，今天我们就把它讲透，彻底分清这两个类！

------

## 一、Objects 类核心特点（必记）

1. **包路径**：`java.util.Objects` → **必须手动导包**（和 `java.lang.Object` 不同，这是高频易错点）；
2. **类属性**：`final` 修饰的**静态工具类**，不能继承、不能用 `new` 创建对象；
3. **核心使命**：**空指针安全**地操作对象，简化代码，替代 `Object` 类中容易报错的方法；
4. **调用方式**：所有方法都是静态的，直接用 `Objects.方法名()` 调用。

一句话总结：

**Objects = 空安全版的 Object 工具类，专门用来防止空指针异常！**

------

## 二、为什么需要 Objects？（Object 的痛点）

先看一个开发中最常见的坑：

```java
String str = null;
// 报错：NullPointerException！因为 str 是 null，不能调用实例方法
System.out.println(str.equals("Hello"));
```

`Object` 的 `equals()` 是**实例方法**，必须通过对象调用，null 对象无法调用，直接崩溃。

而 `Objects` 的方法是**静态方法**，可以直接传入 null 对象，完美规避空指针！

------

## 三、高频核心方法（开发必用，空安全）

我按**使用频率**排序，这些方法是日常开发必写的：

### 1. 空安全相等判断：`Objects.equals(a, b)`

源代码：

```java
public static boolean equals(Object a, Object b) {
        return (a == b) || (a != null && a.equals(b));
    }
```

⭐ **最常用、最重要的方法！**

- 作用：判断两个对象是否相等，**绝对不会报空指针**；
- 底层逻辑：先判空，再比较内容；
- 规则：
  - 两个都为 null → 返回 `true`；
  - 一个为 null、一个不为 null → 返回 `false`；
  - 都不为 null → 调用对象的 `equals()` 比较内容。

```java
String a = null;
String b = "Java";

// 安全调用，不报错
System.out.println(Objects.equals(a, b));    // false
System.out.println(Objects.equals(null, null)); // true
```

------

### 2. 空值判断：`isNull()` / `nonNull()`

- `Objects.isNull(obj)`：判断对象是否为 null；
- `Objects.nonNull(obj)`：判断对象是否**不为 null**；
- 优势：语义化更强，配合集合流式编程使用更优雅。

```java
String str = null;
System.out.println(Objects.isNull(str));   // true
System.out.println(Objects.nonNull(str));  // false
```



## 四、Object 与 Objects 核心对比（面试必考！）

这是大家最容易混淆的点，一定要记牢：

|   对比项   |         Object          |         Objects         |
| :--------: | :---------------------: | :---------------------: |
|   包路径   | `java.lang`（无需导包） | `java.util`（必须导包） |
|    身份    |   所有类的**根父类**    |     静态**工具类**      |
|  方法类型  |  实例方法（对象调用）   |  静态方法（类名调用）   |
| 空指针风险 |     null 调用会报错     |       完全空安全        |
|  核心用途  |    定义对象通用规范     | 安全操作对象，防空指针  |



## 五、开发规范与注意事项

1. **禁止混淆**：`Object` 是父类，`Objects` 是工具类；
2. **必须导包**：使用 `Objects` 一定要导入 `java.util.Objects`；
3. **优先使用**：对象比较、判空、转字符串，**永远优先用 `Objects`**，杜绝空指针；
4. **核心价值**：空指针安全，让代码更健壮、更优雅。