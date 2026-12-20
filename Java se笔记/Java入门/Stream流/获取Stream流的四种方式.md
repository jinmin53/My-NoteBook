![](G:\Java se笔记\assets\初识Stream流.png)

# 一、先搞懂：Stream 流是什么？

Stream 流是 Java 8 新增的**数据处理工具**，核心思想是「流水线加工」，和第一张图里的比喻完全一致：

1. **把数据放到流水线上**：先获取一条 Stream 流，把集合 / 数组里的数据装上去
2. **中间加工**：做过滤、排序、映射等操作（中间操作）
3. **收尾操作**：做遍历、收集、统计等操作（终结操作）

它的核心优势：

- 代码简洁，不用写循环就能处理集合
- 支持链式调用，一行代码完成复杂处理
- 延迟执行：只有调用终结操作时，中间操作才会真正执行

------

# 二、第一步：获取 Stream 流的 4 种方式

这是使用 Stream 流的前提，也是你现在重点学的内容，我会逐个讲透：

------

## 方式 1：单列集合获取流（List/Set）

### 核心方法

`Collection`接口的默认方法：`default Stream<E> stream()`

- 所有单列集合（`ArrayList`/`HashSet`等）都直接继承了这个方法，调用即可获取流。

### 代码示例拆解

```java
// 1. 创建单列集合
ArrayList<String> list = new ArrayList<>();
Collections.addAll(list, "a", "b", "c", "d", "e");

// 2. 获取Stream流（流水线）
Stream<String> stream1 = list.stream();

// 3. 终结操作：遍历流里的所有数据
stream1.forEach(new Consumer<String>() {
    @Override
    public void accept(String s) {
        // s就是流里的每一个数据
        System.out.println(s);
    }
});
```

- 这里的`forEach()`是终结操作，会把流里的数据逐个拿出来，交给`Consumer`处理。

- 因为`Consumer`是函数式接口，你的代码可以简化成 `Lambda`：

  ```java
  list.stream().forEach(s -> System.out.println(s));
  ```

### 特点

- 最简单直接，单列集合直接调用`stream()`即可
- 流里的元素顺序和集合的迭代顺序一致

------

## 方式 2：双列集合获取流（Map）

### 核心特点

`Map`不是`Collection`的子类，**没有直接的`stream()`方法**，这就是你表里说的 “无法直接使用 stream 流”。

但我们可以通过两个方法，把 Map 转成单列集合，再获取流：

1. `map.keySet()`：获取所有键的`Set`集合，再调用`stream()`
2. `map.entrySet()`：获取所有键值对的`Set`集合，再调用`stream()`

### 代码示例拆解

```java
// 1. 创建双列集合
HashMap<String, Integer> hm = new HashMap<>();
hm.put("aaa", 111);
hm.put("bbb", 222);

// 方式A：通过keySet获取键的流
hm.keySet().stream().forEach(s -> System.out.println(s)); // 输出键：aaa、bbb

// 方式B：通过entrySet获取键值对的流
hm.entrySet().stream().forEach(s -> System.out.println(s)); // 输出键值对：aaa=111、bbb=222
```

### 特点

- 必须先把 Map 转成`Set`，再获取流
- 推荐用`entrySet()`方式，一次就能拿到键和值

------

## 方式 3：数组获取流

### 核心方法

`Arrays`工具类的静态方法：`public static <T> Stream<T> stream(T[] array)`

- 专门用来把数组转成 Stream 流，支持所有类型的数组（基本类型 / 引用类型）。

### 代码示例拆解

```java
// 1. 创建数组
int[] arr1 = {1,2,3,4,5};
String[] arr2 = {"a", "b", "c"};

// 2. 获取Stream流并遍历
Arrays.stream(arr1).forEach(s -> System.out.println(s)); // 输出1-5
Arrays.stream(arr2).forEach(s -> System.out.println(s)); // 输出a、b、c
```

### 易错点：和`Stream.of()`的区别

**`Stream.of()`传基本类型数组会出问题**：

```java
int[] arr1 = {1,2,3,4,5};
// 错误：会把整个int[]数组当成一个元素，流里只有1个元素（数组对象）
Stream.of(arr1).forEach(s -> System.out.println(s)); // 输出：[I@41629346（数组地址）

// 正确：用Arrays.stream()，会把数组里的每个元素当成流里的元素
Arrays.stream(arr1).forEach(s -> System.out.println(s)); // 输出1-5
```

- 原因：`Stream.of()`的参数是泛型`T... values`，只能接收引用类型 ， `T...` 等价于 `T[]`；泛型 T 只允许绑定【引用类型】，不能绑定基本类型 `int/long/double`。
- 假如数组内元素类型是 `int`（基本类型，**泛型禁止使用基本类型**，`T=int` 直接不合法）这条路走不通，编译器启动备选方案：把**整个 `int[]` 对象**看作一个独立元素，令 `T = int[]`。
- 而`Integer[]`是引用类型数组，会被拆成多个元素。编译器尝试推导泛型 `<T>`：数组内元素类型是 `Integer`（引用类型，符合泛型要求）于是判定：`T = Integer`。
- 所以**数组获取流，优先用`Arrays.stream()`**，它能正确处理基本类型数组。

------

## 方式 4：零散数据获取流

### 核心方法

`Stream`接口的静态方法：`public static<T> Stream<T> of(T... values)`

- 可变参数，支持传入多个零散数据，或者引用类型的数组。

### 代码示例拆解

```java
// 1. 直接传入多个零散数据
Stream.of(1,2,3,4,5).forEach(s -> System.out.println(s)); // 输出1-5
Stream.of("a","b","c").forEach(s -> System.out.println(s)); // 输出a、b、c
```

### 特点

- 适合处理少量、零散的数据，不用先放到集合 / 数组里
- 可以传引用类型数组，但**不能传基本类型数组**（会被当成一个元素，和上面的易错点一致）

------

# 三、Stream 流的核心注意事项（必记）

1. 一次性使用：一个 Stream 流只能用一次，执行完终结操作（如`forEach`）后，流就会被关闭，不能再调用任何方法，否则会抛`IllegalStateException`。

   ```java
   Stream<String> stream = list.stream();
   stream.forEach(s -> System.out.println(s)); // 第一次使用，正常
   stream.forEach(s -> System.out.println(s)); // 第二次使用，抛异常
   ```

   

2. **中间操作不执行**：只有调用终结操作时，中间操作才会真正执行，这叫 “延迟执行”。

3. **不影响原数据**：Stream 流的所有操作都不会修改原集合 / 数组的数据，只会在流里加工副本。



# 手把手代码举例：为什么流只能用一次、关闭后不能再用

我给你写**错误代码 + 运行报错 + 通俗解释 + 正确写法**，看完你瞬间就懂了。

------

## 一、先看【错误代码】（同一个流用两次）

```java
import java.util.List;
import java.util.stream.Stream;

public class StreamTest {
    public static void main(String[] args) {
        // 1. 创建集合
        List<Integer> list = List.of(1,2,3,4,5);

        // 2. 获取一条Stream流，保存到变量中
        Stream<Integer> stream = list.stream();

        // 第一次使用这条流：过滤 + 遍历，注意这里使用了终结方法
        stream.filter(num -> num > 2)
              .forEach(num -> System.out.println(num));


        // 第二次再用 同一个stream 对象：再操作一次
        stream.limit(2)
              .forEach(num -> System.out.println(num));
    }
}
```

------

## 二、运行直接报异常

```java
IllegalStateException: 
stream has already been operated upon or closed
```

翻译：**流已经被操作过了或者已经关闭，不能再使用**

------

## 三、通俗解释（大白话）

1. Stream 流是**一次性流水线**，不是可以重复用的管道。

2. 只要执行了

   终结方法（`forEach` / `count` / `collect`这些），这条流水线就直接报废、关闭了。

3. 关闭后的流，不能再调用任何中间方法（filter、limit、map…），也不能再遍历。

打个比方：

一次性纸杯，装水喝完就扔了，**不能再拿来装第二次水**。

Stream 流就是这种**一次性**设计。

------

## 四、为什么会关闭？

- 第一次调用 `.forEach()` 是**终结操作**

- 只要终结方法一执行：

  流水线走完、数据处理完 → 流自动关闭

- 关闭后，这个流对象就彻底作废了，不能复用。

------

## 五、正确写法（以后你就这么写）

**不要把流单独拿出来存变量**，直接链式从头写到尾，每次都是**新建一条新流**：

```java
List<Integer> list = List.of(1,2,3,4,5);

// 每次要用，都重新写 list.stream() 就是新流
list.stream()
    .filter(num -> num > 2)
    .forEach(num -> System.out.println(num));

// 重新再获取一条全新的流，完全没问题
list.stream()
    .limit(2)
    .forEach(num -> System.out.println(num));
```

这样完全正常，不会报错。

因为**两次 `list.stream()` 是两条完全不同的流水线**，各用各的，互不干扰。

------

## 六、记住一句口诀

Stream 流是一次性，终结操作一执行，立刻关闭不能复用；要用每次重新开，链式调用最规范。



## ==下面是另外一种情况：==

**只调用中间方法、不调用终结方法**

1. 流 **不会执行任何代码**（惰性延迟执行）
2. 流 **不会关闭**
3. 代码只是**定义了处理规则**，但**一次都没运行**

------

## 一、先看代码例子（最直观）

### 只写中间方法，不写终结方法

```java
import java.util.List;
import java.util.stream.Stream;

public class Test {
    public static void main(String[] args) {
        List<Integer> list = List.of(1,2,3,4,5);

        // 只调用中间方法：filter、map
        // 没有写 forEach、count 任何终结方法
        Stream<Integer> stream = list.stream()
                .filter(num -> num > 2)
                .map(num -> num * 10);

        System.out.println("程序运行结束");
    }
}
```

### 你会发现：

控制台只有`程序运行结束`字样，**没有其它任何元素输出**

✅ 原因：

中间方法只是**把规则记下来**，**根本没执行**，也不会关闭流。

------

## 二、再补一行终结方法，立刻执行 + 立刻关闭

```java
List<Integer> list = List.of(1,2,3,4,5);

Stream<Integer> stream = list.stream()
        .filter(num -> num > 2)
        .map(num -> num * 10);

// 补上终结方法
stream.forEach(num -> System.out.println(num));
```

输出：

```
30
40
50
```

### 此时发生两件事：

1. 所有中间方法**开始真正执行**
2. 执行完 `forEach`，**流立刻关闭**，不能再用

------

## 三、用大白话给你总结原理

### 1. 中间方法（filter、map、limit、skip…）

只是 **画好流水线图纸**

- 只记录：要过滤什么、要转换什么
- **不启动流水线、不处理数据**
- 流 **保持打开状态，不会关闭**

### 2. 终结方法（forEach、count、collect…）

是 **流水线启动开关**

- 一调用：按照之前记录的规则，从头到尾处理数据
- 处理完一瞬间：**流水线直接关闭、报废**，不能再复用

------

## 四、关键知识点（必背）

1. **Stream 是惰性执行**

   中间方法**懒**，你不喊终结方法，它就一直偷懒不干活。

   

2. **只有终结方法执行后，流才会关闭**

   只写中间方法 → 流**不执行、不关闭**

   写上终结方法 → 流**执行、马上关闭**

   

3. 开发中**不会只写中间不写终结**

   因为没任何意义，只是白定义规则，不运行。

   

------

## 五、一句话记住

中间方法只定规则不干活，流不关闭；

终结方法一启动就干活，干完立刻关流不能再用。