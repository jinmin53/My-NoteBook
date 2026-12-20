# Java API 大数类：BigInteger 类 讲解

同学们好！

我们之前学了基本数据类型 `int`、`long` 做整数运算，但大家有没有想过：**如果数字大到超过 long 的最大值，该怎么计算？**

`long` 类型最多只能存 **922 亿亿**（9223372036854775807），一旦超过这个范围，基本数据类型就会直接**数据溢出**，计算结果错误！

为了解决这个问题，Java 专门提供了 **`BigInteger` 类**—— 专门用来处理**任意大小的整数**，理论上可以存无限大的整数，再也不用担心溢出！

------

## 一、BigInteger 核心特点（必记）

1. **包路径**：`java.math.BigInteger` → **必须手动导包**；
2. **核心作用**：表示**任意大小的整数**，解决基本数据类型（int/long）溢出问题；
3. **不可变性**：和 String 一样，**不可变类**，运算后会返回**新的 BigInteger 对象**，原对象不变；
4. **运算规则**：**不能使用 `+ - \* /` 运算符**，必须调用专用方法；
5. **继承关系**：继承自 `Number` 类，可转换为基本数值类型。

一句话总结：

**BigInteger = 无限大小的整数容器 + 安全的大数运算工具**

------

## 二、为什么要用 BigInteger？（溢出问题演示）

先看基本类型的痛点：

```java
// long 最大值
long max = Long.MAX_VALUE;
System.out.println("long最大值：" + max);
// 超出范围，数据溢出，结果错误
System.out.println("溢出后：" + (max + 1)); 
```

运行结果是负数，完全错误！

用 `BigInteger` 就能完美解决这个问题。

------

## 三、创建 BigInteger 对象（3 种常用方式）

BigInteger 没有常量池，不能直接赋值，必须通过**构造方法 / 静态方法**创建：

|         方式         |                   用法                   |              说明              |
| :------------------: | :--------------------------------------: | :----------------------------: |
| 字符串构造（最常用） | `new BigInteger("12345678901234567890")` | 支持无限大数字，**优先用这个** |
|       静态方法       |        `BigInteger.valueOf(100)`         | 适合小数字（long 范围内）转换  |
|       内置常量       |      `BigInteger.ZERO / ONE / TEN`       |    直接用 0、1、10 三个常量    |

### 代码示例

```java
import java.math.BigInteger;

public class BigIntegerDemo {
    public static void main(String[] args) {
        // 1. 字符串构造（超大数）
        BigInteger num1 = new BigInteger("123456789012345678901234567890");
        
        // 2. 静态方法（普通数字）
        BigInteger num2 = BigInteger.valueOf(1000);
        
        // 3. 内置常量
        BigInteger zero = BigInteger.ZERO;
        BigInteger one = BigInteger.ONE;
    }
}
```



### 补充：2 个特殊场景构造方法（仅作了解，开发中用的少）

#### 1. 随机大整数构造

- 构造方法：`public BigInteger(int num, Random rnd)`

- 官方说明：**获取随机大整数，范围：[0 ~ 2 的 num 次方 - 1]**

- 参数说明：

  - `num`：指定二进制位数，生成的数最大为 `2^num - 1`（比如 num=5，就代表二进制位数为5最大能表示的值就是`2^5-1=31`）
  - `rnd`：随机数生成器对象（需导入`java.util.Random`）

  

- 适用场景：加密、密钥生成、随机数测试等需要安全随机数的场景

- 代码示例：

  ```java
  import java.math.BigInteger;
  import java.util.Random;
  
  public class BigIntegerRandomDemo {
      public static void main(String[] args) {
          // 生成5位二进制的随机数，范围[0, 31]
          Random random = new Random();
          BigInteger randomNum = new BigInteger(5, random);
          System.out.println("5位二进制随机大整数：" + randomNum);
      }
  }
  ```

  

- 关键注意事项：

  - 生成的数是**非负**的，不会出现负数
  - 若用于加密等安全场景，建议使用`java.security.SecureRandom`替代`Random`，安全性更高
  - num 不能为负数，否则抛`IllegalArgumentException`

  

#### 2. 指定进制的大整数构造

- 构造方法：`public BigInteger(String val, int radix)`

- 官方说明：**获取指定进制的大整数**

- 参数说明：

  - `val`：对应进制的数字字符串（如二进制`"101"`、十六进制`"FF"`）

  - `radix`：进制数

    

- 适用场景：进制转换、处理不同进制的大数（如二进制、十六进制的加密数据）

- 代码示例：

  ```java
  // 1. 二进制"101"转十进制：5
  BigInteger binNum = new BigInteger("101", 2);
  System.out.println("二进制101转十进制：" + binNum); // 输出5
  
  // 2. 十六进制"FF"转十进制：255
  BigInteger hexNum = new BigInteger("FF", 16);
  System.out.println("十六进制FF转十进制：" + hexNum); // 输出255
  
  // 3. 支持负号：二进制"-101"转十进制-5
  BigInteger negativeBin = new BigInteger("-101", 2);
  System.out.println("二进制-101转十进制：" + negativeBin); // 输出-5
  ```

  

- 关键注意事项：

  - 进制范围必须在 2~36 之间，超出范围抛`NumberFormatException`
  
  - 字符串必须符合对应进制的规则（如二进制只能有 0/1，十六进制只能有 0-9、a-f/A-F）

  - 支持开头负号`-`，表示对应进制的负数

  - `BigInteger valueOf（long val）`静态方法获取`BigInteger`的对象，内部有优化注意点：虽然和`BigInteger（String val）`一样都是传递数字，但`valueOf`表示的范围较小，只能在long的取值范围之内，超出范围就会报错。而所谓的优化其实是对常用的数字 `-16 ~ 16` 先提前创建了`BigInteger`对象，在多次获取的时候就不用在创建新的对象，直接复用就行（有点串池的味道了）
  
    
  
  - 注：`BigInteger`之间只要进行计算就一定会产生一个新的`BigInteger`对象。如果`BigInteger`表示的数字没有超过`long`范围建议用静态方法获取。
  
    
  
  ------
  
  ## 四、核心运算方法（重点！不能用运算符）
  
  因为 BigInteger 是对象，**不支持 `+ - \* / %`**，必须调用以下方法：
  
  |                           方法                           |                     作用                      |
  | :------------------------------------------------------: | :-------------------------------------------: |
  |                  `add(BigInteger val)`                   |                     加法                      |
  |                `subtract(BigInteger val)`                |                     减法                      |
  |                `multiply(BigInteger val)`                |                     乘法                      |
  |                 `divide(BigInteger val)`                 |          除法（整数除法，截断小数）           |
  |               `remainder(BigInteger val)`                |                     取余                      |
  |                   `pow(int exponent)`                    |            幂运算（num 的 n 次方）            |
  |                         `abs()`                          |                    绝对值                     |
  |                        `negate()`                        |            取反（正变负，负变正）             |
  | `public BigInteger[] divideAndRemainder(BigInteger val)` | 返回一个长度为2的数组，0索引为商，1索引为余数 |
  
  ### ⚠️ 关键提醒
  
  BigInteger 是**不可变类**，运算后**必须用新变量接收结果**，原对象不会改变！
  
  ### 运算代码演示
  
  ```java
  BigInteger a = new BigInteger("100");
  BigInteger b = new BigInteger("20");
  
  // 加法
  BigInteger sum = a.add(b); // 120
  // 减法
  BigInteger sub = a.subtract(b); // 80
  // 乘法
  BigInteger mul = a.multiply(b); // 2000
  // 除法
  BigInteger div = a.divide(b); // 5
  // 取余
  BigInteger rem = a.remainder(b); // 0
  
  System.out.println(sum); // 120
  ```
  
  ------
  
  ## 五、大小比较方法
  
  比较两个 BigInteger 的大小，用 `compareTo()` 方法：
  
  - ```java
    a.compareTo(b)
    ```
  
     返回值：
  
    - **-1**：a < b
    - **0**：a == b
    - **1**：a > b
  
    
  
  额外方法：
  
  - `equals()`：比较两个大数的值是否相等
  - `max()` / `min()`：返回较大 / 较小的数
  
  ### 示例
  
  ```java
  BigInteger x = new BigInteger("50");
  BigInteger y = new BigInteger("100");
  
  System.out.println(x.compareTo(y)); // -1
  System.out.println(x.equals(y));    // false
  System.out.println(x.max(y));       // 100
  ```
  
  ------
  
  ## 六、类型转换（转回基本数据类型）
  
  BigInteger 可以转回 int、long、String 等类型：
  
  ```java
  BigInteger num = BigInteger.valueOf(123);
  
  // 转字符串
  String str = num.toString();
  // 转long
  long l = num.longValue();
  // 转int
  int i = num.intValue();
  ```
  
  ⚠️ 注意：如果大数超出 long/int 范围，转换会**溢出报错**！
  
  ------
  
  ## 七、完整综合演示代码
  
  整合所有知识点，直接复制运行：
  
  ```java
  import java.math.BigInteger;
  
  public class BigIntegerTest {
      public static void main(String[] args) {
          // 1. 创建超大整数
          BigInteger bigNum1 = new BigInteger("999999999999999999999999999999");
          BigInteger bigNum2 = new BigInteger("100000000000000000000000000000");
  
          // 2. 大数运算
          BigInteger sum = bigNum1.add(bigNum2);
          BigInteger mul = bigNum1.multiply(bigNum2);
  
          System.out.println("和：" + sum);
          System.out.println("积：" + mul);
  
          // 3. 比较大小
          System.out.println("比较结果：" + bigNum1.compareTo(bigNum2)); // 1
  
          // 4. 内置常量
          System.out.println("常量1：" + BigInteger.ONE);
      }
  }
  ```
  
  ------
  
  ## 八、关键注意事项（面试 / 开发必坑）
  
  1. **必须导包**：`java.math.BigInteger` 不导包直接报错；
  
  2. **不可变对象**：运算后一定要接收返回值，否则结果丢失；
  
  3. **禁止运算符**：永远不要用 `+ - * /`，只能用方法；
  
  4. **除法风险**：除数不能为 0，否则抛算术异常；
  
  5. **创建优先用字符串**：超大数必须用字符串构造，避免溢出。
  
     

##     本节课总结

1. **BigInteger 是 java.math 包下的大数类**，解决 int/long 溢出问题；
2. **核心特性**：不可变、任意大小、无溢出；
3. **运算规则**：用 `add/subtract/multiply/divide` 替代运算符；
4. **创建方式**：优先用 `new BigInteger("字符串")`；
5. **比较方式**：`compareTo()` 返回 -1/0/1。



------

## `（BigInteger在底层是怎么存储这么大的数字的？）`

![](G:\Java se笔记\assets\BigInteger的底层原理.jpg)

# BigInteger 底层存储原理详解（结合图示）

同学们好！这张图非常直观地展示了 `BigInteger` 存储超大数的核心逻辑，我们一步步拆解，彻底搞懂它的底层实现。

------

## 一、先明确核心结论

`BigInteger` 底层**绝对不是用字符串存储**，而是用两个核心字段实现：

```java
// OpenJDK 源码中 BigInteger 的核心存储字段
public class BigInteger extends Number implements Comparable<BigInteger> {
    // 1. 符号位：1=正数，-1=负数，0=数值为0（优先级最高，mag为0也以signum为准）
    final int signum;
    // 2. 绝对值存储数组：mag = magnitude（模）的缩写，存储数字的绝对值
    final int[] mag;
    // ... 其他方法
}
```

一句话总结：

**用 `signum` 单独存符号，用 `int[] mag` 分段存储数字的绝对值，理论上只要堆内存足够，就能存储任意大的整数。**

------

## 二、结合图示，拆解存储全流程

我们对着图里的例子，一步步还原存储过程：

### 步骤 1：输入超大十进制数

图中最上方的数：`27670116110564327424`

这个数已经远远超过 `long` 的最大值（`9223372036854775807`），基本类型无法存储，需要 `BigInteger` 处理。



### 步骤 2：十进制转完整二进制串

`BigInteger` 首先把十进制大数，转换成**完整的二进制表示**（图中中间的长串）：

```
1 10000000000000000000000000000000 00000000000000000000000000000000
```

- 总长度：`1 + 32 + 32 = 65` 位二进制
- 此时还只是二进制串，没有分段，对应数字的绝对值。



### 步骤 3：按 32 位为单位，分段存储（核心！）

Java 中 `int` 是**固定 32 位（4 字节）\**的基本类型，`BigInteger` 会把二进制串\**从高位到低位，每 32 位切分为一个分段**，每个分段对应 `mag` 数组的一个元素：

| 分段位置（数组索引） |           二进制分段内容           |        对应 int 值（有符号）         |
| :------------------: | :--------------------------------: | :----------------------------------: |
|  mag [0]（最高位）   | `1`（不足 32 位，高位补 0 后存储） |                 `1`                  |
|  mag [1]（中间位）   | `10000000000000000000000000000000` | `-2147483648`（`Integer.MIN_VALUE`） |
|  mag [2]（最低位）   | `00000000000000000000000000000000` |                 `0`                  |

> 关键解释：为什么 `10000000000000000000000000000000` 会变成 `-2147483648`？
>
> Java 中的 `int` 是**有符号整数**，最高位是符号位：
>
> - 二进制 `10000000000000000000000000000000` 的最高位为 1，代表负数
> - 按补码规则转换为十进制，就是 `int` 的最小值：`-2^31 = -2147483648`
> - 本质是把**无符号 32 位二进制**，用**有符号 int**来存储，不影响数值本身，只是存储形式。



### 步骤 4：符号位赋值，完成最终存储

- 原数是正数，所以 `signum = 1`
- 最终存储结构：`signum=1`，`mag=[1, -2147483648, 0]`（对应图最下方的存储方式）



### 不可变性规则

`signum` 和 `mag` 都是 `final` 修饰的，因此 `BigInteger` 是**不可变类**：

- 所有运算（加、减、乘、除）都会返回**新的 BigInteger 对象**
- 原对象的 `mag` 和 `signum` 永远不会被修改，和 `String` 完全一致

![](G:\Java se笔记\assets\BigInteger的存储上限.jpg)

补充：`mag`是`int`类型的数组，因此数组的最大长度是`Integer.MAX_VALUE（2147483647）`大概是21亿多。那么数组中的每一位能表示的数字范围是`-2147483648 ~ 2147483647`，换算一下大概是能表示42亿多的数字，也就是说`mag`数组最多能表示42亿多的21亿次方，理论上该数组是没有上限的。