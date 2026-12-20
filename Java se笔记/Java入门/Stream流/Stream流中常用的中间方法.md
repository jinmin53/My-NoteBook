![](G:\Java se笔记\assets\Stream流常用的中间方法.png)

# Stream 流 常用中间方法 **超详细精讲**

全程**不用方法引用**，只用基础 Lambda，每个方法我都按：**作用 → 语法 → 参数讲解 → 完整代码 → 细节 + 易错点** 逐字讲透。

先统一记住**中间方法共性**：

1. 调用后**返回新的 Stream 流**，可以链式调用
2. 属于**延迟执行**：不写终结方法（`forEach`），中间代码根本不运行
3. **不会修改原来的集合 / 数组**，只在流里处理数据
4. 一个流只能用一次，用完作废

------

## 一、filter () 过滤方法

### 1. 核心作用

按照**自定义条件**筛选元素：

满足条件保留，不满足条件直接丢弃。

### 2. 方法语法

```
流.filter( (元素) -> 布尔条件 )
```

### 3. 参数解释

括号里是 `Predicate` 函数式接口：

- 接收流中**每一个元素**

- 写法必须返回 

  ```
  true / false
  ```

  - `true` → 保留这个元素
  - `false` → 删掉这个元素

  

### 4. 完整代码示例

```java
import java.util.List;

public class StreamTest {
    public static void main(String[] args) {
        List<Integer> list = List.of(10, 20, 15, 25, 30);

        // 需求：只保留大于18的数字
        list.stream()
            .filter( num -> num > 18 )
            .forEach( num -> System.out.println(num) );
    }
}
```

输出：`20 25 30`

### 5. 细节 & 易错点

1. 条件不要写反，想保留谁就给谁写 `true` 条件
2. 只过滤，**不改原集合**，原 list 数据完全不变
3. 不能在 filter 里做打印、赋值等业务逻辑，只做**条件判断**

------

## 二、map () 映射 / 转换方法

### 1. 核心作用

把流中**每一个元素**，从**一种类型转换成另一种类型**。

比如：字符串转整数、对象只提取姓名、数字做运算。

### 2. 方法语法

```
流.map( (原元素) -> 返回转换后的数据 )
```

### 3. 参数解释

括号里是 `Function` 函数式接口：

- 传入：原来的元素
- 返回：转换后的新数据 / 新类型

### 4. 完整代码示例

示例 1：字符串转整数

```java
// 需求：只获取里面的年龄并进行打印
// String -> int
ArrayList<String> list = new ArrayList<>();
Collections.addAll(list, "张无忌-15", "周芷若-14", "赵敏-13", "张强-20", "张三丰-100");

list.stream().map(new Function<String, Integer>() {
    //函数式接口Function中有两个泛型
    // 第一个类型：流中原本的数据类型
    // 第二个类型：要转成之后的类型

    @Override
    // apply的形参s：依次表示流里面的每一个数据
    // 返回值：表示转换之后的数据
    public Integer apply(String s) {
        //按-来进行切割
        String[] arr = s.split("-");
        String ageStr = arr[1];
        int age = Integer.parseInt(ageStr);
        return age;
    }
// 当map方法执行完毕之后，流上的数据就变成了整数
// 所以在下面forEach当中，s依次表示流里面的每一个数据，这个数据现在就是整数了
}).forEach(s -> System.out.println(s));
```

输出：`150 250 350`

示例 2：自定义对象提取属性

```java
class Student {
    String name;
    int age;
    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

// 测试
List<Student> stuList = List.of(
    new Student("张三", 18),
    new Student("李四", 20)
);

// 只把学生名字提取出来
stuList.stream()
       .map( stu -> stu.name )
       .forEach( name -> System.out.println(name) );
```

输出：`张三 李四`

### 5. 细节 & 易错点

1. map 是**类型 / 数据转换**，不是过滤
2. 转换后生成**全新流**，和原来元素互不影响
3. 可以做运算：`map(num -> num * 2)` 也可以

------

## 三、distinct () 去重方法

### 1. 核心作用

去掉流中**重复元素**，只保留唯一的。

### 2. 方法语法

```
流.distinct()
```

**无参数**，直接调用就行。

### 3. 底层原理

底层依靠：

`hashCode()` + `equals()` 两个方法判断是否重复。

### 4. 完整代码示例

```java
List<Integer> list = List.of(5, 2, 2, 5, 3, 3, 3);

list.stream()
    .distinct()
    .forEach( num -> System.out.println(num) );
```

输出：`5 2 3`

### 5. 细节 & 易错点

1. **基本类型、String 直接去重**，不用自己写代码
2. **自定义对象去重**：必须手动重写 `hashCode()` 和 `equals()`，否则去重无效
3. 只在流里去重，原集合依然保留重复元素

------

## 四、limit () 截取方法

### 1. 核心作用

截取流中**前 N 个元素**，后面全部舍弃。

### 2. 方法语法

```
流.limit(个数)
```

### 3. 参数解释

传入 `long` 类型数字：要保留前几个。

### 4. 完整代码示例

```java
List<Integer> list = List.of(1, 2, 3, 4, 5, 6);

// 只保留前4个
list.stream()
    .limit(4)
    .forEach( num -> System.out.println(num) );
```

输出：`1 2 3 4`

### 5. 细节 & 易错点

1. 如果元素总数 **小于 传入个数**，就返回全部元素，不会报错
2. 不能传**负数**，直接抛出异常
3. 常和 `skip` 搭配做分页

------

## 五、skip () 跳过方法

### 1. 核心作用

**跳过前 N 个元素**，从第 N+1 个开始保留后面所有。

### 2. 方法语法

```
流.skip(个数)
```

### 3. 完整代码示例

```java
List<Integer> list = List.of(1, 2, 3, 4, 5, 6);

// 跳过前2个，从第3个开始取
list.stream()
    .skip(2)
    .forEach( num -> System.out.println(num) );
```

输出：`3 4 5 6`

### 4. 细节 & 易错点

1. 如果跳过的数量 **大于元素总个数**，返回**空流**，什么都不输出

2. 参数不能传负数

3. 分页公式（仅作了解）：

   `skip((页码-1) * 每页条数).limit(每页条数)`

------

## 六、sorted () 排序方法

### 1. 核心作用

对流中元素进行排序。

### 2. 两种用法

#### 用法 1：无参 → 默认自然升序

```
流.sorted()
```

#### 用法 2：有参 → 自定义排序规则

```
流.sorted( (元素1,元素2) -> 比较逻辑 )
```

### 3. 完整代码示例

示例 1：默认升序

```java
List<Integer> list = List.of(9, 3, 7, 1, 5);

list.stream()
    .sorted()
    .forEach( num -> System.out.println(num) );
```

输出：`1 3 5 7 9`

示例 2：自定义降序

```java
list.stream()
    .sorted( (a,b) -> b - a )
    .forEach( num -> System.out.println(num) );
```

输出：`9 7 5 3 1`

### 4. 细节 & 易错点

1. 自定义类排序，要么实现 `Comparable`，要么在 sorted 里写比较规则
2. 排序只影响流，原集合顺序不变

------

## 七、concat () 合并流（静态方法）

### 1. 核心作用

把**两个 Stream 流合并成一个新流**。

### 2. 方法语法

```java
Stream.concat(流1, 流2)
```

是 **Stream 类的静态方法**，不是流对象调用。

### 3. 完整代码示例

```java
import java.util.stream.Stream;

public class StreamTest {
    public static void main(String[] args) {
        Stream<Integer> s1 = Stream.of(1, 2, 3);
        Stream<Integer> s2 = Stream.of(4, 5, 6);

        // 合并两个流
        Stream.concat(s1, s2)
              .forEach( num -> System.out.println(num) );
    }
}
```

输出：`1 2 3 4 5 6`

### 4. 细节 & 易错点

1. 只能**一次合并两个**，多个需要嵌套合并
2. 两个流**元素类型必须一致**
3. 合并后原来的两个流会被关闭，不能再使用

------

# 综合链式示例（多个中间方法一起用）

```java
List<Integer> list = List.of(2, 8, 2, 5, 9, 5, 3);

list.stream()
    .distinct()       // 去重：2,8,5,9,3
    .filter(n -> n > 3) // 保留大于3：8,5,9
    .sorted()         // 升序：5,8,9
    .skip(1)          // 跳过前1个：8,9
    .forEach(n -> System.out.println(n));
```

输出：`8 9`