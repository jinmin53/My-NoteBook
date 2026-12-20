# Java API 核心类：Object 类讲解

同学们好！今天我们来学习 Java 中**所有类的老祖宗**——`java.lang.Object` 类。这是 Java API 里最基础、最重要的类，没有之一，大家必须牢牢掌握！

------

## 一、先搞懂：Object 类的地位

### 1. 核心定义

`Object` 是 **Java 中所有类的直接 / 间接父类**（根类），位于 `java.lang` 包下（这个包默认自动导入，不用我们手动写 `import`）。

### 2. 关键特性

- 如果你写一个类**没有显式写 `extends` 继承其他类**，那么它**默认直接继承 Object**；
- 哪怕你的类继承了别的类（比如 `extends Student`），最终追溯上去，父类的父类…… 最终还是会继承 Object；
- 也就是说：**Java 中每一个对象，都拥有 Object 类的所有方法**。

举个最简单的例子：

```java
// 我们自定义的类，默认等价于 public class Person extends Object
public class Person {
    private String name;
    private int age;
}
```

这个 `Person` 对象，天生就自带 Object 的所有方法！



------

## 二、Object 类的核心方法（重点！）

Object 类里的方法很多，我们只讲**开发中最常用、面试必考**的 4 个方法，其他方法简单了解即可。

### 方法 1：`public String toString()`

#### 作用返回**对象的字符串表示形式**，方便我们打印、查看对象信息。

#### 默认实现（不重写的后果）

Object 自带的 `toString()` 源码逻辑：

```java
return getClass().getName() + "@" + Integer.toHexString(hashCode());
```

翻译：返回 **全类名 @对象哈希码的十六进制值**，这个结果**对我们没用**，我们希望看到的是对象内部的属性值！

#### 实战演示

```java
public class Test {
    public static void main(String[] args) {
        Person p = new Person("张三", 18);
        // 直接打印对象，默认调用toString()
        System.out.println(p); 
        // 输出结果：Person@15db9742（看不懂，没用！）
    }
}
```

#### 正确用法：重写 toString ()

我们需要**自定义对象的字符串格式**，让打印结果能看到属性值：

```java
public class Person {
    private String name;
    private int age;

    // 构造方法、get/set 省略

    // 重写toString()
    @Override
    public String toString() {
        return "Person{name='" + name + "', age=" + age + "}";
    }
}
```

再次打印：`Person{name='张三', age=18}` ✅ 清晰明了！

> ✨ 小技巧：IDEA 可以快捷键 `Alt + Insert` 一键生成 toString ()，不用手写！

------

### 方法 2：`public boolean equals(Object obj)`

#### 作用**比较两个对象是否相等**（这是面试 / 开发高频考点！）

#### 1. 默认实现

Object 的 `equals()` 底层就是 `==`：

```java
public boolean equals(Object obj) {
    return (this == obj);
}
```

- 对于**引用类型**：`==` 比较的是**对象的内存地址**；
- 结论：默认的 `equals()` 和 `==` 效果完全一样！

#### 2. 核心区别：== vs equals

|  比较符号  |    基本数据类型    |           引用数据类型           |
| :--------: | :----------------: | :------------------------------: |
|    `==`    |     比较**值**     |         比较**内存地址**         |
| `equals()` | 无（只能比较对象） | 默认比较地址，**重写后比较内容** |

#### 3. 正确用法：重写 equals ()

我们要比较**对象的属性值**，而不是地址，所以必须重写：

```java
@Override
public boolean equals(Object o) {
    // 1. 地址相同，直接返回true
    if (this == o) return true;
    // 2. 参数为null 或 类型不同，返回false
    if (o == null || getClass() != o.getClass()) return false;
    // 3. 强制类型转换
    Person person = (Person) o;
    // 4. 比较所有属性值
    return age == person.age && Objects.equals(name, person.name);
}
```

测试：

```java
Person p1 = new Person("张三", 18);
Person p2 = new Person("张三", 18);
System.out.println(p1 == p2);       // false（地址不同）
System.out.println(p1.equals(p2));  // true（属性相同，重写后生效）
```

> 📌 补充1：`java.util.Objects` 是工具类，`Objects.equals()` 可以避免空指针异常，推荐使用！
>
> 📌 补充2：在`java`中有些类是已经重写了`equals`方法，如`String`，那么那些没有重写的类在调用`equals`方法时默认就是调用`Object`中的。以及要注意`equals`方法的调用者，例如现在有两个学生对象分别是`s1`和`s2`，当执行`s1.equals(s2)`时，使用的就是`s1`这个学生对象中的`equals`方法。

------

### 方法 3：`public int hashCode()`

#### 作用返回对象的**哈希码值**（一个整数，简单理解为对象的标识号）。

#### 黄金规则（面试必考）

**重写 equals () 必须同时重写 hashCode ()！**

- 规则 1：如果两个对象调用 `equals()` 返回 `true`，它们的 `hashCode()` 必须**相等**；
- 规则 2：如果两个对象 `hashCode()` 相等，`equals()` 不一定为 `true`（哈希冲突）。

#### 一键生成

IDEA 同样可以 `Alt + Insert` 自动生成 `hashCode()`，和 `equals()` 配套生成：

```java
@Override
public int hashCode() {
    return Objects.hash(name, age);
}
```