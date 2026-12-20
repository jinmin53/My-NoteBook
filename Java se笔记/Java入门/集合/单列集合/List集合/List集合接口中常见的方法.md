![](G:\Java se笔记\assets\List集合接口中的常见方法.png)



# 课堂讲解：`List` 集合的 4 个特有方法

同学们，我们之前学了 `Collection` 的通用方法，今天专门讲 **`List` 接口的 4 个特有方法**。

`List` 因为**有索引、有序**，所以额外提供了一批「按索引操作元素」的方法，这些是 `Set` 集合没有的！

------

## 前置说明

`List` 接口的所有实现类（`ArrayList`、`LinkedList`、`Vector`）都继承了这些方法，我们用最常用的 `ArrayList` 演示，所有代码直接复制就能运行。

------

# 逐个精讲：4 个索引操作方法

------

## 1. `void add(int index, E element)`

### 核心作用

在集合的**指定索引位置插入元素**，原位置及后面的元素会自动向后移动一位。

### 语法格式

```java
// index：插入位置的索引
// element：要插入的元素
void add(int index, E element);
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.List;

public class ListDemo {
    public static void main(String[] args) {
        // 创建List集合
        List<String> list = new ArrayList<>();
        list.add("张三"); // 索引0
        list.add("王五"); // 索引1
        System.out.println("插入前：" + list);

        // 在索引1的位置插入"李四"
        list.add(1, "李四");
        System.out.println("插入后：" + list);
    }
}
```

### 运行结果

```
插入前：[张三, 王五]
插入后：[张三, 李四, 王五]
```

### 易错细节（必背）

1. 索引范围：`index`必须在 `0 ≤ index ≤ list.size()` 之间

   - 比如集合长度为 2（索引 0、1），插入位置可以是 0、1、2（插入到 2 就是末尾）
   - 超出范围会抛出 `IndexOutOfBoundsException`（索引越界异常）

   

2. **插入后元素会后移**：插入位置后面的所有元素索引 + 1，不会覆盖原元素

------

## 2. `E remove(int index)`

### 核心作用

删除**指定索引位置**的元素，返回被删除的元素。

### 语法格式

```java
// index：要删除元素的索引
// 返回值：被删除的元素
E remove(int index);
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.List;

public class ListDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("张三");
        list.add("李四");
        list.add("王五");
        System.out.println("删除前：" + list);

        // 删除索引1的元素（李四）
        String removedElement = list.remove(1);
        System.out.println("被删除的元素：" + removedElement);
        System.out.println("删除后：" + list);
    }
}
```

### 运行结果

```
删除前：[张三, 李四, 王五]
被删除的元素：李四
删除后：[张三, 王五]
```

### 易错细节（必考坑点）

1. 和 `remove(Object o)` 的重载冲突`List`有两个 `remove`重载方法：

   - `remove(int index)`：按索引删除

   - `remove(Object o)`：按元素删除

     当 `List`存储 `Integer`类型时，调用 `list.remove(10)`会优先调用 `remove(int index)`，把10

      当成索引，导致索引越界！

     ✅ 正确写法：`list.remove(Integer.valueOf(10))`，手动装箱，强制按元素删除。

   

2. **删除后元素会前移**：被删除位置后面的元素索引 - 1

3. **索引越界**：`index` 必须在 `0 ≤ index < list.size()` 之间

------

## 3. `E set(int index, E element)`

### 核心作用

修改**指定索引位置**的元素（替换），返回被修改的旧元素。

### 语法格式

```java
// index：要修改元素的索引
// element：新的元素值
// 返回值：被替换的旧元素
E set(int index, E element);
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.List;

public class ListDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("张三");
        list.add("李四");
        list.add("王五");
        System.out.println("修改前：" + list);

        // 修改索引1的元素，把"李四"改成"赵六"
        String oldElement = list.set(1, "赵六");
        System.out.println("被替换的旧元素：" + oldElement);
        System.out.println("修改后：" + list);
    }
}
```

### 运行结果

```
修改前：[张三, 李四, 王五]
被替换的旧元素：李四
修改后：[张三, 赵六, 王五]
```

### 易错细节

1. **修改≠插入**：`set()` 是替换原位置的元素，不会改变集合长度；而 `add(index, element)` 是插入，会增加集合长度。
2. **索引越界**：`index` 必须在 `0 ≤ index < list.size()` 之间，不能用 `set()` 给空集合添加元素。

------

## 4. `E get(int index)`

### 核心作用

获取**指定索引位置**的元素，返回该位置的元素值。

### 语法格式

```java
// index：要获取元素的索引
// 返回值：对应索引的元素
E get(int index);
```

### 代码示例

```java
import java.util.ArrayList;
import java.util.List;

public class ListDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("张三");
        list.add("李四");
        list.add("王五");

        // 获取索引0和2的元素
        String first = list.get(0);
        String last = list.get(2);
        System.out.println("索引0的元素：" + first);
        System.out.println("索引2的元素：" + last);

        // 用普通for循环遍历List（Set集合做不到！）
        System.out.println("普通for循环遍历：");
        for (int i = 0; i < list.size(); i++) {
            System.out.println("索引" + i + "：" + list.get(i));
        }
    }
}
```

### 运行结果

```
索引0的元素：张三
索引2的元素：王五
普通for循环遍历：
索引0：张三
索引1：李四
索引2：王五
```

### 易错细节

1. **索引越界**：`index` 必须在 `0 ≤ index < list.size()` 之间
2. **List 特有的遍历方式**：只有 `List` 有 `get()` 方法，所以只有 `List` 能用普通 `for` 循环遍历，`Set` 集合必须用迭代器 / 增强 for。