# Java API 高精度小数类：BigDecimal 类 讲解

同学们好！

我们刚学完处理**超大整数**的 `BigInteger`，今天来学习它的 “孪生兄弟”——**`BigDecimal`**。

在开发中，`float` 和 `double` 会出现**精度丢失**问题，尤其在**金融、电商、计费**场景绝对不能用，这时候就必须靠 `BigDecimal` 来实现**任意精度的小数运算**。

------

## 一、为什么必须用 BigDecimal？（浮点型致命缺陷）

先看一个经典问题：`0.1 + 0.2` 等于多少？

```java
System.out.println(0.1 + 0.2); 
// 输出：0.30000000000000004，不是0.3！
```

原因：

`float`/`double` 是**二进制浮点型**，无法精确表示 `0.1` 这类十进制小数，只能无限逼近，导致计算误差。

**金融、支付、税务场景，误差 = 资金损失，所以必须用 BigDecimal。**

------

## 二、BigDecimal 核心特点（必记）

1. **包路径**：`java.math.BigDecimal` → **必须手动导包**；
2. **核心作用**：处理**任意精度的小数**，完全避免浮点精度丢失；
3. **不可变性**：和 `BigInteger`、`String` 一样，**不可变类**，运算返回新对象；
4. **底层结构**：基于 `BigInteger` 实现，额外维护**小数点位置（标度 scale）表示小数点后的位数**；
5. **使用场景**：金融计算、金额结算、税率计算、高精度科学运算。

一句话总结：

**BigDecimal = 高精度小数专用类，彻底解决浮点精度丢失，金融开发必用。**

------

## 三、创建 BigDecimal 对象（构造方法，重点避坑！）

### 1. 最安全、最推荐：字符串构造

```java
BigDecimal bd1 = new BigDecimal("0.1");
BigDecimal bd2 = new BigDecimal("0.2");
```

✅ 优点：**100% 精确**，无精度丢失。

### 2. 静态方法 valueOf（推荐）

```java
BigDecimal bd3 = BigDecimal.valueOf(0.1);
BigDecimal bd4 = BigDecimal.valueOf(100L);

//源代码：
public static BigDecimal valueOf(double val) {
        // Reminder: a zero double returns '0.0', so we cannot fastpath
        // to use the constant ZERO.  This might be important enough to
        // justify a factory approach, a cache, or a few private
        // constants, later.
    	//底层会先把小数通过toString方法转为字符串，再交给BigDecimal
        return new BigDecimal(Double.toString(val));
    }
```

底层会先转字符串，**精度安全**。底层有优化：如果我们传递的是`0 ~ 10`之间的整数，包含`0`和`10`，那么底层会返回已经创建好的对象，不会重新`new`。

### 3. 整数 /long 构造

```java
BigDecimal bd5 = new BigDecimal(100);
```

### 4. 基于 BigInteger 构造

```java
BigInteger bi = new BigInteger("123456789");
BigDecimal bd6 = new BigDecimal(bi);
// 带标度：表示保留小数点后两位
BigDecimal bd7 = new BigDecimal(bi, 2); // 1234567.89
```

### ❌ 绝对禁止：double 构造（大坑）

```java
// 错误！这种方式可以创建但不推荐，因为double本身不精确，构造出的BigDecimal也有误差
BigDecimal error = new BigDecimal(0.1);
```

**千万不要用 double 直接构造！**

------

## 四、核心运算方法（不能用 `+-*/`）

和 BigInteger 一样，必须调用方法，**除法必须指定舍入模式**，否则除不尽直接抛异常！

|                方法                |       作用       |
| :--------------------------------: | :--------------: |
|         `add(BigDecimal)`          |       加法       |
|       `subtract(BigDecimal)`       |       减法       |
|       `multiply(BigDecimal)`       |       乘法       |
|   `divide(除数, 标度, 舍入模式)`   |   除法（必写）   |
| `setScale(int newScale, 舍入模式)` | 设置保留小数位数 |

### 代码示例（精确计算 0.1+0.2）

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class BigDecimalDemo {
    public static void main(String[] args) {
        BigDecimal a = new BigDecimal("0.1");
        BigDecimal b = new BigDecimal("0.2");

        // 加法
        BigDecimal sum = a.add(b); // 0.3
        System.out.println(sum); // 正确输出 0.3

        // 除法：10 / 3，保留2位，四舍五入
        BigDecimal c = new BigDecimal("10");
        BigDecimal d = new BigDecimal("3");
        BigDecimal res = c.divide(d, 2, RoundingMode.HALF_UP);
        System.out.println(res); // 3.33
    }
}
```

------

## 五、常用舍入模式（重点）

开发最常用：`RoundingMode.HALF_UP`（四舍五入）

- `HALF_UP`：四舍五入（≥0.5 进 1）
- `UP`：向上取整
- `DOWN`：向下取整
- `FLOOR`：向负无穷取整
- `CEILING`：向正无穷取整
- `HALF_DOWN`：五舍六入

注：这一步看不懂请一定要去`API`帮助文档查看`RoundingMode`。

------

## 六、大小比较（超级大坑）

### 1. 正确方式：`compareTo()`

```java
BigDecimal x = new BigDecimal("0.1");
BigDecimal y = new BigDecimal("0.10");

System.out.println(x.compareTo(y)); // 0 → 相等
```

- 返回 `-1`：小于
- 返回 `0`：相等
- 返回 `1`：大于

### 2. 错误方式：`equals()`

```java
System.out.println(x.equals(y)); // false
```

原因：`equals()` 会同时比较**数值 + 标度（小数位数）**，`0.1` 和 `0.10` 标度不同，所以返回 false。

**金额比较永远用 compareTo！**

------

# BigDecimal 底层存储讲解

同学们，今天我们专门讲 **BigDecimal 的底层存储方式**，而且重点要记住一句话：

**BigDecimal 和 BigInteger 在底层的存储方式，差别非常大！**

我们就拿你老师举的这个代码当例子：

```java
BigDecimal bd = new BigDecimal("0.226");
```

## 第一步：BigDecimal 底层到底存的是什么？

老师明确告诉大家：

BigDecimal 底层**不是直接存数字 0.226**，也不是存二进制，而是用一个 **byte 类型的字节数组** 来存储。

这个数组里存的，是字符串里**每一个字符对应的 ASCII 码值**。

## 第二步：把字符串 "0.226" 拆成单个字符

我们先把 `"0.226"` 一个一个拆开：

```java
'0'` 、 `'.'` 、 `'2'` 、 `'2'` 、 `'6'
```

一共 **5 个字符**。

## 第三步：对照 ASCII 码表，把字符转成数字

每个字符在 ASCII 表里都有一个固定的数字编号，我们直接转：

- 字符 `'0'` → ASCII 码：**48**
- 字符 `'.'` → ASCII 码：**46**
- 字符 `'2'` → ASCII 码：**50**
- 字符 `'2'` → ASCII 码：**50**
- 字符 `'6'` → ASCII 码：**54**

## 第四步：放进 byte 字节数组，这就是底层存储

把上面这 5 个数字，放进一个 `byte[]` 数组里，就是 BigDecimal 底层真正存的内容：

```java
// 这就是 new BigDecimal("0.226") 的底层存储
byte[] asciiArray = {48, 46, 50, 50, 54};
```

简单记：

**字符 → 转 ASCII 数字 → 塞进 byte 数组 → 这就是 BigDecimal 底层存储**