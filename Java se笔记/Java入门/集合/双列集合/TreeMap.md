![](G:\Java se笔记\assets\TreeMap.png)

# TreeMap 精讲（结合你这张图，和 TreeSet 对比着讲）

我们用和之前讲`HashMap`、`TreeSet`一致的方式，把`TreeMap`的核心特点、排序规则、代码用法讲透👇

------

## 一、先和你学过的知识关联：TreeMap 和 TreeSet 的关系

你之前学的`TreeSet`，**底层就是一个`TreeMap`**：

- `TreeSet`存的元素，就是`TreeMap`的**键（Key）**
- `TreeSet`的值，是一个固定的`Object`常量，你看不到也用不上。

所以，`TreeMap`的底层结构、排序规则，和`TreeSet`是完全一样的，你之前学的`TreeSet`逻辑，直接套用到`TreeMap`上就能理解。

------

## 二、TreeMap 核心特点（对应你图里的所有要点）

1. 底层结构：红黑树（自平衡二叉查找树）

   这是它能排序的根本原因，查询 / 插入的时间复杂度是`O(logn)`，比`HashMap`的`O(1)`慢，但自带排序功能。

   

2. 键决定一切特性

   - 键**不重复**：重复键会被覆盖
   - 键**无索引**：不能用索引取元素
   - 键**可排序**：这是它和`HashMap`、`LinkedHashMap`最核心的区别

   

3. 排序规则：只对键排序，和值无关

   默认按键的自然顺序升序排列，也可以自定义排序规则。

   

4. 特殊限制：键不能为`null`

   因为排序时需要比较键的大小，`null`无法参与比较，会抛出空指针异常；值可以为`null`，无限制。

------

## 三、基础使用：默认自然排序

`TreeMap`默认会按照键的**自然顺序**排序，要求键必须实现`Comparable`接口（JDK 自带的`Integer`、`String`等都已经实现了这个接口）。

### 代码示例（用 Integer、String 做键）

```java
import java.util.TreeMap;

public class TreeMapDemo {
    public static void main(String[] args) {
        // 1. Integer 键：默认按数字从小到大排序
        TreeMap<Integer, String> map1 = new TreeMap<>();
        map1.put(3, "C");
        map1.put(1, "A");
        map1.put(2, "B");
        System.out.println(map1); // 输出：{1=A, 2=B, 3=C}（自动升序）

        // 2. String 键：默认按字典序排序
        TreeMap<String, Integer> map2 = new TreeMap<>();
        map2.put("zhangsan", 18);
        map2.put("lisi", 20);
        map2.put("wangwu", 22);
        System.out.println(map2); // 输出：{lisi=20, wangwu=22, zhangsan=18}（按拼音字典序）
    }
}
```

------

## 四、两种自定义排序方式（对应你图里的两种方法）

如果键是自定义对象，或者你不想用默认的自然排序，就需要自己指定排序规则。有两种方式：实现`Comparable`接口，或是在创建集合时传递`Comparator`比较器对象。优先级：`Comparator` > `Comparable`。



### 方式 1：让键类实现 `Comparable` 接口（内部比较器）

适合你可以修改键类代码的场景，让自定义类自己具备比较能力。

#### 步骤

1. 自定义键类，实现`Comparable`接口，泛型指定为自身类型
2. 重写`compareTo`方法，定义排序规则
3. 把这个自定义类作为`TreeMap`的键

#### 代码示例（自定义 Student 类，按年龄升序）

```java
// 1. 自定义键类，实现Comparable接口
class Student implements Comparable<Student> {
    private String name;
    private int age;

    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // 重写compareTo方法，定义排序规则
    @Override
    public int compareTo(Student o) {
        // 规则：按年龄升序，年龄相同则按名字字典序排序
        // 核心规则：返回负数 → 认为当前对象更小，排在前面
        // 返回0 → 认为两个对象相等，会被当成同一个键，覆盖旧值
        // 返回正数 → 认为当前对象更大，排在后面
        int ageCompare = this.age - o.age;
        //如果年龄一样那就按照名字在字典中的顺序进行排序
        //这里的compareTo方法是String中已经定义好的，返回值是int类型的，详细去看TreeSet篇章
        return ageCompare != 0 ? ageCompare : this.name.compareTo(o.name);
    }

    @Override
    public String toString() {
        return "Student{name='" + name + "', age=" + age + "}";
    }
}

// 2. 使用自定义类作为TreeMap的键
public class TreeMapComparableDemo {
    public static void main(String[] args) {
        TreeMap<Student, Integer> map = new TreeMap<>();
        map.put(new Student("张三", 20), 1);
        map.put(new Student("李四", 18), 2);
        map.put(new Student("王五", 22), 3);

        // 遍历：按年龄升序排列
        map.forEach((k, v) -> System.out.println(k + " → " + v));
    }
}
```



### 方式 2：创建 TreeMap 时传入`Comparator`比较器（外部比较器）

适合你**无法修改键类代码**（比如 JDK 自带类、第三方类），或者临时需要不同排序规则的场景，优先级比`Comparable`高。

#### 步骤

1. 不修改键类代码
2. 创建`TreeMap`时，传入一个`Comparator`比较器对象
3. 在比较器中定义排序规则

#### 代码示例（用匿名内部类 / Lambda 实现）

```java
import java.util.Comparator;
import java.util.TreeMap;

public class TreeMapComparatorDemo {
    public static void main(String[] args) {
        // 示例1：对Integer键，按降序排序（默认是升序，这里自定义降序）
        TreeMap<Integer, String> map1 = new TreeMap<>(new Comparator<Integer>() {
            @Override
            public int compare(Integer o1, Integer o2) {
                return o2 - o1; // 降序规则
            }
        });
        // Lambda简化写法：
        // TreeMap<Integer, String> map1 = new TreeMap<>((o1, o2) -> o2 - o1);

        map1.put(3, "C");
        map1.put(1, "A");
        map1.put(2, "B");
        System.out.println(map1); // 输出：{3=C, 2=B, 1=A}（降序）

        // 示例2：对自定义Student类，按名字长度排序（不修改Student类，直接用Comparator）
        TreeMap<Student, Integer> map2 = new TreeMap<>((s1, s2) -> s1.getName().length() - s2.getName().length());
        map2.put(new Student("张三", 20), 1);
        map2.put(new Student("李小明", 18), 2);
        System.out.println(map2); // 按名字长度升序排列
    }
}
```

------

## 五、两种排序方式的区别 & 选择建议

|          方式           |             特点              |                 适用场景                 |
| :---------------------: | :---------------------------: | :--------------------------------------: |
| `Comparable` 内部比较器 |   写在键类里，固定排序规则    |     键类可以修改，且排序规则固定不变     |
| `Comparator` 外部比较器 | 写在 TreeMap 创建时，灵活可变 | 键类无法修改，或需要临时切换不同排序规则 |

⚠️ 关键注意：如果两种方式都写了，**`Comparator`的优先级更高**，会覆盖`Comparable`的规则。

------



## 六、适用场景 & 和其他 Map 的对比

|   Map 实现类    |     底层结构      |     顺序特点      |                   适用场景                    |
| :-------------: | :---------------: | :---------------: | :-------------------------------------------: |
|    `HashMap`    |      哈希表       |       无序        |          绝大多数场景，追求效率优先           |
| `LinkedHashMap` | 哈希表 + 双向链表 | 按插入 / 访问顺序 |            需要保留元素顺序的场景             |
|    `TreeMap`    |      红黑树       |     按键排序      | 需要对键进行排序的场景（如按 id、按分数排序） |

------

## 易错点提醒

1. **键必须可比较**：如果键没有实现`Comparable`，又没有传入`Comparator`，直接`put`会抛出`ClassCastException`。
2. **排序只看键，不看值**：不管值是什么，只按键的规则排序。
3. **键不能为`null`**：`null`无法参与比较，会抛出`NullPointerException`。