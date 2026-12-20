![](G:\Java se笔记\assets\Collections常用的API.png)

## 先明确：`Collections` 是什么？

`Collections` 是 `java.util` 包下的**集合工具类**，和 `Collection` 接口不是一回事：

- `Collection` 是所有单列集合（`List`/`Set`）的**根接口**，定义了集合的通用方法；
- `Collections` 是专门用来**操作集合的工具类**，提供了一系列静态方法，直接通过 `Collections.方法名()` 调用，用来简化集合的排序、查找、打乱、拷贝等高频操作。

------

# 方法 1：`addAll` 批量添加元素

### 方法签名

```java
public static <T> boolean addAll(Collection<T> c, T... elements)
```

### 核心作用

批量向集合添加多个元素，比循环调用 `add()` 更高效、更简洁。

### 底层逻辑

循环调用集合的 `add()` 方法，把所有可变参数里的元素依次添加到目标集合。返回值规则：

- 如果集合被修改（添加了至少一个元素），返回 `true`；
- 如果所有元素都已经在集合中（比如 Set 集合添加重复元素），返回 `false`。

### 使用场景

初始化集合时一次性添加多个元素，或者批量补充元素。

### ⚠️ 易错点

1. 目标集合 `c` 必须是**可变集合**（比如 `ArrayList`、`HashSet`），如果是不可变集合（比如 `Collections.unmodifiableList`），调用会抛出 `UnsupportedOperationException`。
2. 可变参数 `elements` 可以传多个元素，也可以传一个同类型的数组。
3. 目标集合 `c` 不能为 `null`，否则抛出 `NullPointerException`。

### 代码示例

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class CollectionsDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        // 1. 批量添加多个元素
        boolean result = Collections.addAll(list, "张三", "李四", "王五", "赵六");
        System.out.println(result); // true（集合被修改）
        System.out.println(list);   // [张三, 李四, 王五, 赵六]

        // 2. 批量添加数组元素
        String[] names = {"钱七", "孙八"};
        Collections.addAll(list, names);
        System.out.println(list);   // [张三, 李四, 王五, 赵六, 钱七, 孙八]
    }
}
```

------

# 方法 2：`shuffle` 打乱 List 顺序

### 方法签名

```java
public static void shuffle(List<?> list)
```

### 核心作用

打乱 `List` 集合的元素顺序，实现随机排序，**只能用于 `List` 集合**（`Set`/`Map` 没有顺序，无法打乱）。

### 底层逻辑

使用 **Fisher-Yates 洗牌算法**，线性时间复杂度 `O(n)`，通过随机交换元素位置实现打乱，每次运行的结果都是随机的（除非指定随机种子）。

### 使用场景

抽奖、洗牌、随机抽取数据、打乱测试数据等场景。

### ⚠️ 易错点

1. 只能用于 `List` 集合，`Set`/`Map` 不能用，会直接报错。
2. 集合不能为 `null`，也不能是不可变集合，否则抛出异常。
3. 打乱会直接修改原集合的顺序，不会返回新集合。

### 代码示例

```java
List<Integer> nums = new ArrayList<>();
Collections.addAll(nums, 1,2,3,4,5);
System.out.println("打乱前：" + nums); // [1, 2, 3, 4, 5]

// 打乱顺序
Collections.shuffle(nums);
System.out.println("打乱后：" + nums); // 每次运行结果不同，比如 [3, 1, 5, 2, 4]
```

------

# 方法 3：`sort` 排序（两个重载）

两个重载的核心都是对 `List` 集合排序，区别在于排序规则：

## 重载 1：默认自然排序

### 方法签名

```java
public static <T extends Comparable<? super T>> void sort(List<T> list)
```

### 核心作用

按元素的**自然顺序**排序，要求元素实现 `Comparable` 接口（比如 `String`、`Integer` 等 JDK 自带类都已经实现了）。

### 底层逻辑

Java 7 之后，底层使用 **TimSort 算法**（归并排序的优化版，稳定排序，时间复杂度 `O(n logn)`），会直接修改原 List 的顺序。

## 重载 2：自定义规则排序

### 方法签名

```java
public static <T> void sort(List<T> list, Comparator<? super T> c)
```

### 核心作用

按自定义规则排序，通过 `Comparator` 比较器指定排序逻辑，不需要元素实现 `Comparable` 接口，优先级比 `Comparable` 高。

### ⚠️ 易错点

1. 只能用于 `List` 集合，`Set`/`Map` 不能用。
2. 集合不能为 `null`，也不能是不可变集合，否则抛出异常。
3. 默认排序时，元素必须实现 `Comparable` 接口，否则抛出 `ClassCastException`。
4. 排序会直接修改原集合，不是返回新集合。

### 代码示例

```java
// 1. 默认自然排序（Integer）
List<Integer> numList = new ArrayList<>();
Collections.addAll(numList, 5, 3, 1, 4, 2);
Collections.sort(numList);
System.out.println("默认排序：" + numList); // [1, 2, 3, 4, 5]

// 2. 自定义降序排序（Comparator）
Collections.sort(numList, (a, b) -> b - a);
System.out.println("降序排序：" + numList); // [5, 4, 3, 2, 1]

// 3. 自定义对象排序（按学生年龄升序）
class Student {
    String name;
    int age;
    public Student(String name, int age) { this.name = name; this.age = age; }
    @Override public String toString() { return name + "(" + age + ")"; }
}
List<Student> students = new ArrayList<>();
Collections.addAll(students, new Student("张三", 20), new Student("李四", 18), new Student("王五", 22));
// 按年龄升序
Collections.sort(students, (s1, s2) -> s1.age - s2.age);
System.out.println("按年龄排序：" + students); // [李四(18), 张三(20), 王五(22)]
```

------

# 方法 4：`binarySearch` 二分查找

### 方法签名

```java
public static <T> int binarySearch(List<? extends Comparable<? super T>> list, T key)
// 带Comparator的重载
public static <T> int binarySearch(List<T> list, T key, Comparator<? super T> c)
```

### 核心作用

用二分查找法在有序 `List` 中查找指定元素，比线性查找效率高很多（时间复杂度 `O(logn)`）。

### 返回值规则

- 如果找到元素，返回元素在 List 中的索引；
- 如果没找到，返回 `-(插入点) - 1`（插入点是该元素应该插入的位置，保证 List 有序）。

### ⚠️ 易错点（高频考点！）

1. **List 必须是有序的**，而且排序规则必须和查找规则一致！比如用默认的 `binarySearch`，List 必须是升序的，否则结果完全错误；如果是自定义排序的 List，必须使用带 `Comparator` 的重载，传入和排序时**完全相同的比较器**。
2. 只能用于 `List` 集合。
3. 如果 List 中有多个相同的元素，返回的是其中一个的索引，不一定是第一个。
4. 集合不能为 `null`，否则抛出异常。

### 代码示例

```java
List<Integer> list = new ArrayList<>();
Collections.addAll(list, 1, 3, 5, 7, 9);
// 1. 查找存在的元素
int index1 = Collections.binarySearch(list, 5);
System.out.println("5的索引：" + index1); // 2

// 2. 查找不存在的元素
int index2 = Collections.binarySearch(list, 4);
System.out.println("4的返回值：" + index2); // -3（插入点是2，-2-1=-3）

// 3. 自定义排序的List，必须传入相同的Comparator
List<Integer> descList = new ArrayList<>();
Collections.addAll(descList, 9,7,5,3,1);

// 按降序排序，查找时也要传入降序的Comparator
int index3 = Collections.binarySearch(descList, 5, (a,b)->b-a);
System.out.println("降序List中5的索引：" + index3); // 2
```

------

# 方法 5：`copy` 集合拷贝

### 方法签名

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src)
```

### 核心作用

把 `src` 集合的元素拷贝到 `dest` 集合，覆盖 `dest` 中原位置的元素。

### ⚠️ 易错点（新手必踩坑！）

1. `dest` 集合的**大小必须 ≥ src 集合的大小**，否则会直接抛出 `IndexOutOfBoundsException`！哪怕 `dest` 是 `ArrayList` 有自动扩容机制也不行，因为 `copy` 方法不会触发扩容，只会按现有大小拷贝。
2. 拷贝的是**元素的引用**，属于浅拷贝，修改 dest 中的元素会影响 src 中的元素（如果是可变对象的话）。
3. `dest` 和 `src` 可以是不同的 List 实现（比如 src 是 ArrayList，dest 是 LinkedList），只要大小符合要求即可。
4. 两个集合都不能为 `null`，否则抛出异常。

### 代码示例

```java
List<String> src = new ArrayList<>();
Collections.addAll(src, "A", "B", "C");

// 正确用法：dest的大小必须≥src的大小
List<String> dest = new ArrayList<>(src.size());
// 先填充元素，让dest的size和src一样，否则会报错
for (int i = 0; i < src.size(); i++) {
    dest.add(null);
}
Collections.copy(dest, src);
System.out.println("拷贝后的dest：" + dest); // [A, B, C]

// 错误用法：dest为空，直接copy会抛异常
List<String> wrongDest = new ArrayList<>();
// Collections.copy(wrongDest, src); // 运行时抛出IndexOutOfBoundsException
```

------

# 方法 6：`fill` 填充集合

### 方法签名

```java
public static <T> void fill(List<? super T> list, T obj)
```

### 核心作用

用指定元素 `obj` 填充整个 `List` 集合，覆盖所有原有的元素。

### 使用场景

初始化集合、重置集合元素为同一个值（比如把 List 的所有元素重置为 0）。

### ⚠️ 易错点

1. 会覆盖 List 中所有原有的元素，不会改变 List 的大小。
2. 只能用于 `List` 集合，`Set`/`Map` 不能用。
3. 集合不能为 `null`，也不能是不可变集合，否则抛出异常。
4. `obj` 可以为 `null`，只要 List 支持 null 元素（比如 ArrayList 允许 null）。

### 代码示例

```java
List<Integer> list = new ArrayList<>();
Collections.addAll(list, 1,2,3,4,5);
System.out.println("填充前：" + list); // [1,2,3,4,5]

// 用0填充整个List
Collections.fill(list, 0);
System.out.println("填充后：" + list); // [0,0,0,0,0]
```

------

# 方法 7：`max` / `min` 取最大 / 最小值

### 方法签名

```java
public static <T extends Object & Comparable<? super T>> T max(Collection<? extends T> coll)
public static <T extends Object & Comparable<? super T>> T min(Collection<? extends T> coll)
// 带Comparator的重载
public static <T> T max(Collection<? extends T> coll, Comparator<? super T> comp)
```

### 核心作用

根据自然排序（或指定的 Comparator）获取集合中的最大 / 最小值。

### ⚠️ 易错点

1. 集合不能为 `null`，也不能是空集合，否则会抛出 `NoSuchElementException`。
2. 默认的 `max/min` 方法，要求元素实现 `Comparable` 接口；如果是自定义对象，推荐使用带 `Comparator` 的重载。
3. 可以用于任何 `Collection` 接口的实现类，不只是 List，Set 也可以用。

### 代码示例

```java
// 1. 基本类型集合
List<Integer> numList = new ArrayList<>();
Collections.addAll(numList, 3,1,4,1,5,9);
int max = Collections.max(numList);
int min = Collections.min(numList);
System.out.println("最大值：" + max + "，最小值：" + min); // 9，1

// 2. 自定义对象集合，找年龄最大的学生，因此需要定义年龄的排序规则之后才能找最大值
List<Student> students = new ArrayList<>();
Collections.addAll(students, new Student("张三", 20), new Student("李四", 18), new Student("王五", 22));
Student maxAgeStudent = Collections.max(students, (s1, s2) -> s1.age - s2.age);
System.out.println("年龄最大的学生：" + maxAgeStudent); // 王五(22)
```

------

# 方法 8：`swap` 交换元素位置

### 方法签名

```java
public static void swap(List<?> list, int i, int j)
```

### 核心作用

交换 `List` 集合中指定两个索引位置的元素，比自己写 `temp` 交换更简洁高效。

### 底层逻辑

会根据 List 的实现类优化交换逻辑，比如 `ArrayList` 直接交换底层数组的元素，`LinkedList` 会直接交换节点，比自己写的通用交换代码效率更高。

### ⚠️ 易错点

1. 索引 `i` 和 `j` 必须在 `0 ≤ index < list.size()` 范围内，否则抛出 `IndexOutOfBoundsException`。
2. 只能用于 `List` 集合，`Set`/`Map` 不能用。
3. 如果 `i == j`，方法什么都不做，不会报错。

### 代码示例

```java
List<String> list = new ArrayList<>();
Collections.addAll(list, "A", "B", "C", "D");
System.out.println("交换前：" + list); // [A, B, C, D]

// 交换索引0和3的元素
Collections.swap(list, 0, 3);
System.out.println("交换后：" + list); // [D, B, C, A]
```

------

## 补充：Collections 高频实用方法

1. `synchronizedList` / `synchronizedSet` / `synchronizedMap`：把非线程安全的集合包装成线程安全的集合，适合多线程场景。
2. `unmodifiableList` / `unmodifiableSet` / `unmodifiableMap`：创建不可修改的集合，防止集合被意外修改，适合返回给外部调用的只读数据。

------

## 易错点总结（必背）

1. `copy` 方法必须保证 `dest` 的大小 ≥ `src` 的大小，否则报错。
2. `binarySearch` 方法的 List 必须有序，且排序规则和查找规则一致。
3. `sort` 方法只能用于 List，默认排序要求元素实现 `Comparable` 接口。
4. `shuffle` / `fill` / `swap` 都只能用于 List 集合。
5. `max/min` 方法不能用于空集合，否则抛异常。