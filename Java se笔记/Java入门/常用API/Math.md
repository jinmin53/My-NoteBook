# Java API 核心类：Math 类 讲解

同学们好！今天我们来学习 Java 中**处理数学运算最常用的工具类 ——Math 类**。在开发中，我们经常需要做计算：求绝对值、四舍五入、生成随机数、算圆周率、开平方…… 这些功能不用我们自己写算法，Java 已经把它们封装在了 `java.lang.Math` 类里，直接调用就能用，非常方便！

------

## 一、Math 类核心特点（必记）

1. **包路径**：`java.lang.Math`，**不需要手动导包**（java.lang 包下的类都是默认加载的）；
2. **工具类特性**：`Math` 是 `final` 类，**不能被继承**，也**不能创建对象**（构造方法被私有化了）；
3. **调用方式**：所有常量和方法都是 **静态（static）** 的，直接用 `Math.常量名` / `Math.方法名()` 调用即可。

------

## 二、第一部分：Math 类的常用常量

Math 类提前定义了数学中最常用的两个常量，直接调用不用自己手写数值：

|   常量    |           含义            |     近似值      |
| :-------: | :-----------------------: | :-------------: |
| `Math.PI` | 圆周率 π（圆周长 / 直径） | 3.1415926535... |
| `Math.E`  |     自然对数的底数 e      |   2.71828...    |

### 代码示例

```java
public class MathConstantDemo {
    public static void main(String[] args) {
        // 打印圆周率
        System.out.println("圆周率 π：" + Math.PI);
        // 打印自然常数e
        System.out.println("自然常数 e：" + Math.E);
    }
}
```

------

## 三、第二部分：高频常用方法（重点！）

我把 Math 类的方法分成了**6 大类**，都是开发中必用的，我们逐个讲解 + 演示：

### 1. 绝对值方法：`Math.abs()`

作用：返回一个数的**绝对值**（正数），支持 int/long/float/double 四种参数。

```java
// 整数绝对值
System.out.println(Math.abs(-10));    // 输出：10
// 小数绝对值
System.out.println(Math.abs(-3.14));  // 输出：3.14
```

### 2. 三大取整方法（面试 / 开发高频，易混淆！）

针对小数的取整，Math 提供了 3 个完全不同的方法，一定要区分开：

|           方法           |        含义        |            规则             | 返回值类型 |
| :----------------------: | :----------------: | :-------------------------: | :--------: |
| `Math.ceil(double num)`  | 向上取整（天花板） |     向**大**的方向取整      |   double   |
| `Math.floor(double num)` |  向下取整（地板）  |     向**小**的方向取整      |   double   |
|    `Math.round(num)`     |      四舍五入      | 小数点后≥0.5 进 1，否则舍去 |  int/long  |

#### 代码演示

```java
double num1 = 2.3;
double num2 = 2.7;
double num3 = -2.3;
double num4 = -2.7;

// 向上取整
System.out.println(Math.ceil(num1));  // 3.0
System.out.println(Math.ceil(num4));  // -2.0（-2比-2.7大）

// 向下取整
System.out.println(Math.floor(num2)); // 2.0
System.out.println(Math.floor(num3)); // -3.0（-3比-2.3小）

// 四舍五入
System.out.println(Math.round(2.5));  // 3（int）
System.out.println(Math.round(-2.5)); // -2（特殊点：负数四舍五入规则）
```

### 3. 最大值 / 最小值：`Math.max()` / `Math.min()`

作用：返回两个数中的**最大值**或**最小值**，支持所有数值类型。

```java
System.out.println(Math.max(5, 9));    // 9
System.out.println(Math.min(3.2, 1.5));// 1.5
```

### 4. 随机数：`Math.random()`

作用：返回一个 **[0.0 , 1.0)** 区间的 double 随机数（包含 0.0，不包含 1.0）。

#### 进阶：生成指定范围的随机整数（必考用法）

公式：`(int)(Math.random() * (最大值 - 最小值 + 1)) + 最小值`

示例：生成 1~10 之间的随机整数

```java
// 1~10的随机整数
int randomNum = (int)(Math.random() * 10) + 1;
System.out.println("随机数：" + randomNum);
```

### 5. 幂运算 & 平方根

- `Math.pow(a, b)`：求 `a` 的 `b` 次方（幂运算）
- `Math.sqrt(num)`：求一个非负数的**算术平方根**

```java
// 2的3次方：8.0
System.out.println(Math.pow(2, 3));
// 4的平方根：2.0
System.out.println(Math.sqrt(16));
```

### 6. 三角函数（了解）

`Math.sin()`、`Math.cos()`、`Math.tan()`：正弦、余弦、正切

⚠️ 注意：参数是**弧度**，不是角度！角度转弧度用 `Math.toRadians(角度)`

```java
// 30度角的正弦值 → 0.5
System.out.println(Math.sin(Math.toRadians(30)));
```



## 四、重要注意事项

1. **不能 new Math ()**：Math 类的构造方法是私有的，创建对象会报错；
2. **全是静态调用**：必须用 `Math.xxx`，不能用对象调用；
3. **三角函数用弧度**：角度一定要转弧度，否则结果错误；
4. **round 特殊点**：负数四舍五入（如 `-2.5` 结果是 `-2`）。