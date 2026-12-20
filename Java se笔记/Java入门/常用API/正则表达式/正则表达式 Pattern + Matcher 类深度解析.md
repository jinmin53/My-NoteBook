# Java 正则表达式 课堂精讲

## 各位同学，大家好！

今天我们要攻克 Java 正则表达式**最核心、面试必考**的内容：**`Matcher.find()` 底层原理** 和 **正则分组**。这是正则的灵魂知识点，听懂这节课，你们就能彻底明白：正则到底是怎么找到目标字符串的？分组又是怎么精准提取数据的？

我会从**基础代码→底层原理→分组进阶→源码解析**，一步一步带大家吃透，全程跟着我的思路走！

------

## 一、课前铺垫：先看懂基础代码（无分组）

我们先写一段最简单的正则代码：**匹配字符串中所有 4 个连续的数字**。

大家先看代码，知道我们要实现什么效果：

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class RegDemo {
    public static void main(String[] args) {
        // 待匹配的文本
        String content = "1998年 1999年 3443 9889";
        // 正则规则：匹配4个连续数字
        String regex = "\\d\\d\\d\\d";
        
        // 1. 编译正则（工厂方法，创建规则对象）
        Pattern pattern = Pattern.compile(regex);
        // 2. 创建匹配器（绑定规则和文本）
        Matcher matcher = pattern.matcher(content);
        
        // 3. 循环查找所有匹配结果
        while (matcher.find()) {
            System.out.println("找到：" + matcher.group(0));
        }
    }
}
```

### 运行结果

```java
找到：1998
找到：1999
找到：3443
找到：9889
```

### 老师提问

大家现在能看懂代码，但我问两个问题：

1. `find()` 是**怎么定位**到这 4 个数字的？
2. 为什么它不会重复匹配，能依次找到所有结果？
3. `group(0)` 为什么能直接拿到匹配的字符串？

这就是我们今天要讲的**底层原理**！

------

## 二、核心知识 1：`find()` 方法底层原理（无分组）

在讲原理前，我必须告诉大家：

**`Matcher` 匹配器内部，有两个隐藏的核心属性，支撑了整个匹配逻辑**，这是考试、面试必背的！

### 🔴 Matcher 两个核心属性

1. `int[] groups`

   ：索引数组

   - 作用：**存储匹配到的子串的起止索引**
   - 规则：**成对存储** → `groups[2n]` = 起始索引，`groups[2n+1]` = 结束索引 + 1。`group(0)`中的`0`会作为参数传递到`n`中。
   - 初始值：全是 `-1`，代表未匹配

   

2. `int oldLast`

   ：匹配指针

   - 作用：记录**上一次匹配的结束位置**，下一次从这里开始匹配
   - 初始值：`0`（从字符串开头匹配）

   

------

### 🟢 `find()` 只做 3 件事（老师总结的核心步骤）

`find()` 方法的底层逻辑，**永远只有 3 个核心任务**，背下来就懂了：

#### 任务 1：定位符合规则的子串

- 第一次调用：从 `oldLast=0`（字符串开头）开始扫描；
- 后续调用：从**上一次匹配结束的位置**开始扫描；
- 扫描规则：逐个字符匹配正则，找到第一个符合规则的子串；
- 找不到：返回 `false`，循环结束。

#### 任务 2：把索引存入 `groups` 数组

无分组时，只需要记录**第 0 组**（整个匹配的子串）：

- 子串起始索引 → `groups[0]`
- 子串结束索引 + 1 → `groups[1]`

👉 举例：匹配 `1998`

- 起始索引：0 → `groups[0] = 0`
- 结束索引：3 → 结束索引 + 1=4 → `groups[1] = 4`

#### 任务 3：更新 `oldLast`，为下一次匹配做准备

- 把 `oldLast` 更新为 `groups[1]` 的值（也就是本次匹配的结束位置）；
- 作用：**避免重复匹配**，下一次从新位置开始扫描。

------

### 完整执行过程（以 `1998` 为例）

1. 初始化：`oldLast=0`，`groups = [-1, -1]`
2. 第一次 `find()`：从 0 开始扫描，找到`1998`
3. 赋值：`groups[0]=0`，`groups[1]=4`
4. 更新：`oldLast=4`
5. 返回 `true`，执行 `group(0)`

## 三、核心知识 2：正则「分组」概念（老师重点补充）

### 1. 什么是分组？

**正则中，用圆括号 `()` 表示分组**！

作用：把一个大的匹配结果，拆分成多个小部分，**精准提取子数据**。

### 2. 分组编号规则（必考）

- `group(0)`：**永远存在**，代表**整个匹配的完整子串**（默认组，不需要写括号）
- `group(1)`：第 1 个 `()` 匹配的内容
- `group(2)`：第 2 个 `()` 匹配的内容
- 以此类推，**按左括号 `(` 出现的顺序编号**

### 举例

正则：`(\\d\\d)(\\d\\d)` （匹配 4 个数字，由两个括号构成了两个分组，加上默认存在的第0组，拢共有三组）

- `group(0)` → 完整 4 位数字：`1998`
- `group(1)` → 前两位：`19`
- `group(2)` → 后两位：`98`

------

## 四、核心知识 3：带分组的 `find()` 底层原理

带分组的 `find()`，**逻辑和无分组完全一样**，只多了一步：**把所有分组的索引都存入 `groups` 数组**！

### `groups` 数组存储规则（分组版）

| 分组编号 | 起始索引存在 | 结束索引 + 1 存在 |
| :------: | :----------: | :---------------: |
|    0     |  groups[0]   |     groups[1]     |
|    1     |  groups[2]   |     groups[3]     |
|    2     |  groups[4]   |     groups[5]     |

👉 匹配 `1998` 时的赋值：

- groups [0] = 0，groups [1] = 4 （第 0 组）
- groups [2] = 0，groups [3] = 2 （第 1 组）
- groups [4] = 2，groups [5] = 4 （第 2 组）

### 三个任务不变

1. 定位子串（同时匹配所有分组）
2. 存入**所有分组**的索引到 groups 数组
3. 更新 oldLast

------

## 五、源码解析：`group()` 方法到底怎么工作的

这是老师给大家的源码，我逐行讲，保证大家听懂：

```java
public String group(int group) {
    // 1. 校验：有没有匹配成功？
    if (first < 0)
        throw new IllegalStateException("No match found");
    // 2. 校验：分组编号是否合法？
    if (group < 0 || group > groupCount())
        throw new IndexOutOfBoundsException();
    // 3. 校验：这个分组有没有匹配到内容？
    if ((groups[group*2] == -1) || (groups[group*2+1] == -1))
        return null;
    // 4. 截取字符串并返回
    return getSubSequence(groups[group * 2], groups[group * 2 + 1]).toString();
}
```

### 逐行讲解

1. **第一行判断**：没调用`find()`就用`group()`，直接报错！
2. **第二行判断**：分组不能是负数，不能超过最大分组数！
3. **第三行判断**：分组没匹配到，返回`null`！
4. **核心行**：根据分组编号，从`groups`数组拿起止索引，**截取字符串**！

👉 调用 `group(1)`：

`group=1` → 取 `groups[2]` 和 `groups[3]` → 截取子串返回！

------

## 六、带分组的完整代码（实战演示）

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class RegGroupDemo {
    public static void main(String[] args) {
        String content = "1998年 1999年 3443 9889";
        // 带两个分组的正则
        String regex = "(\\d\\d)(\\d\\d)";
        
        Pattern pattern = Pattern.compile(regex);
        Matcher matcher = pattern.matcher(content);
        
        while (matcher.find()) {
            System.out.println("完整结果(0组)：" + matcher.group(0));
            System.out.println("第1组：" + matcher.group(1));
            System.out.println("第2组：" + matcher.group(2));
            System.out.println("----------------");
        }
    }
}
```

### 运行结果

```java
完整结果(0组)：1998
第1组：19
第2组：98
----------------
完整结果(0组)：1999
第1组：19
第2组：99
----------------
```

------

## 七、课堂总结（必背重点）

同学们，今天的内容，我总结 3 句核心话，记住就满分：

1. **`find()` 做 3 件事**：定位子串 → 存索引到 groups → 更新 oldLast；
2. **`groups` 数组成对存**：起始索引、结束索引 + 1；
3. **分组靠括号**：`group(0)` 是完整结果，`group(1)(2)...` 是自定义分组。

# 深度解析源码：彻底搞懂 `group()` 方法的 4 行核心逻辑

（结合源码、正反案例、底层原理，保证零基础也能听懂）

------

## 先回顾 `group()` 完整源码，对应每一行逻辑

```java
public String group(int group) {
    // 1. 第一行判断
    if (first < 0)
        throw new IllegalStateException("No match found");
    // 2. 第二行判断
    if (group < 0 || group > groupCount())
        throw new IndexOutOfBoundsException("No group " + group);
    // 3. 第三行判断
    if ((groups[group*2] == -1) || (groups[group*2+1] == -1))
        return null;
    // 4. 核心行
    return getSubSequence(groups[group * 2], groups[group * 2 + 1]).toString();
}
```

------

## 逐句精讲：每一句的作用、原理、案例

### 1. 第一行判断：没调用 `find()` 就用 `group()`，直接报错！

#### 源码对应

```java
if (first < 0)
    throw new IllegalStateException("No match found");
```

#### 原理讲解

- 先搞懂 `first`是什么：`first`是 `Matcher`类的核心属性，代表本次匹配到的子串的起始索引。

  - 只有当你调用 `find()` / `matches()` / `lookingAt()` 这些匹配方法，并且**匹配成功**时，`first` 才会被赋值为 `≥0` 的合法索引；
  - 如果**没调用匹配方法**，或者**匹配失败（没找到符合规则的子串）**，`first` 的值永远是 `-1`。

  

- 为什么要加这个判断？

  举个反例：如果直接写下面的代码（不调用 `find()`就用 `group()`）：

  ```java
  Matcher matcher = pattern.matcher(content);
  System.out.println(matcher.group(0)); // 还没匹配！
  ```

  如果没有这个判断，程序会直接去空的 `groups`数组拿索引，要么数组越界崩溃，要么拿到完全错误的结果。

- 作用：**强制校验「必须先成功匹配，才能获取结果」**，从根源上杜绝非法调用，给用户明确的错误提示。

------

### 2. 第二行判断：分组不能是负数，不能超过最大分组数！

#### 源码对应

```java
if (group < 0 || group > groupCount())
    throw new IndexOutOfBoundsException("No group " + group);
```

#### 原理讲解

- 先搞懂两个关键概念：

  1. `group`：你调用 `group()` 时传入的**分组编号**（比如 `group(0)`、`group(1)`）；
  2. `groupCount()`：`Matcher` 的方法，返回**正则中自定义分组的数量（也就是 `()` 的个数）**，**注意：`groupCount()` 永远不算 `group(0)`（默认完整组）**。

  

- 举个例子：

  - 无分组正则 `\\d\\d\\d\\d`：`groupCount() = 0` → 只能传 `group(0)`，传 `group(1)` 直接报错；
  - 带 2 个分组的正则 `(\\d\\d)(\\d\\d)`：`groupCount() = 2` → 可以传 `0`、`1`、`2`，传 `3`、`-1` 直接报错。

  

- 为什么要加这个判断？

  

  反例：如果传 `group(-1)`或者 `group(100)`，程序去 `groups`数组拿索引时，会直接触发数组越界异常，程序崩溃。

- 作用：**提前校验分组编号的合法性**，避免数组越界，给用户友好的错误提示（直接说「没有这个分组」，而不是冷冰冰的系统异常）。

------

### 3. 第三行判断：分组没匹配到，返回 `null`！

#### 源码对应

```java
if ((groups[group*2] == -1) || (groups[group*2+1] == -1))
    return null;
```

#### 原理讲解

- 先回顾 `groups` 数组的规则：`groups` 数组初始值全为 `-1`，**只有匹配成功的分组，才会被写入非 `-1` 的起止索引**。
- 什么情况会触发这个判断？（分组存在，但没匹配到内容）



### 4. 核心行：根据分组编号，从 `groups` 数组拿起止索引，截取字符串！

#### 源码对应

```java
return getSubSequence(groups[group * 2], groups[group * 2 + 1]).toString();
```

#### 原理讲解

- 这是 `group()` 方法**唯一真正干活的代码**，前面 3 行都是「安全校验」，这一行才是核心逻辑！

- 先回顾 `groups`数组的存储规则（之前讲过的核心）：

  > 第 `k` 组（`k` 从 0 开始计数）：
  >
  > - `groups[2*k]` = 该分组的**起始索引**
  > - `groups[2*k+1]` = 该分组的**结束索引 + 1**

- `getSubSequence(start, end)` 本质就是调用原字符串的 `content.substring(start, end)`，遵循 Java 字符串的**左闭右开**规则（包含 `start` 索引的字符，不包含 `end` 索引的字符）。

- 举个完整例子（匹配 `1998`，正则 `(\\d\\d)(\\d\\d)）`：

  `groups`数组为 `[0, 4, 0, 2, 2, 4]`

  - `group(0)`（完整子串）：`k=0` → `groups[0]=0`，`groups[1]=4` → `substring(0,4)` → 结果 `1998`
  - `group(1)`（第一个分组）：`k=1` → `groups[2]=0`，`groups[3]=2` → `substring(0,2)` → 结果 `19`
  - `group(2)`（第二个分组）：`k=2` → `groups[4]=2`，`groups[5]=4` → `substring(2,4)` → 结果 `98`

  

- 为什么要这么设计？

  `find()`已经在匹配时，把所有分组的起止索引都提前存到了 `groups`数组里，`group()`只需要「按编号取索引、直接截取」，不用再重新匹配一遍，效率极高！

- 补充：为什么存「结束索引 + 1」？

  因为 Java 的 `substring`是左闭右开，比如 `1998`的结束索引是 `3，+1`变成 `4`后，`substring(0,4)`正好截取 0、1、2、3 这 4 个索引对应的字符，不用额外计算，直接使用，最方便。

