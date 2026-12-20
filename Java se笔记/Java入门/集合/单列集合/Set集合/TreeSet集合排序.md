# TreeSet 集合 完整讲解（独立梳理版）

我们从底层原理、核心特性、排序规则、去重机制到易错点，完整梳理一遍修正后的 TreeSet 知识体系：

------

## 一、TreeSet 基础定位与核心特性

TreeSet 是 `Set` 接口的实现类，和 `HashSet`、`LinkedHashSet` 同属 Set 家族，核心特性有三个：

1. **不重复**：集合中不允许存储重复元素
2. **无索引**：不支持通过下标 / 索引访问元素，只能通过迭代器、增强 for 循环遍历
3. **可排序**：这是它和另外两个 Set 最本质的区别，TreeSet 会自动按照指定规则对元素进行排序，且遍历结果始终保持有序

它的底层依托 `TreeMap` 实现，（和 HashSet 基于 HashMap、LinkedHashSet 基于 LinkedHashMap 是一个道理）核心数据结构是**红黑树**（一种自平衡的二叉查找树），因此增、删、查操作的时间复杂度稳定为 `O(logn)`，性能表现优异。

------

## 二、底层核心：红黑树的作用

红黑树是 TreeSet 实现有序存储和高效操作的关键，核心作用有两点：

1. 天然支持有序存储

   红黑树是二叉查找树的一种，天生满足「左子树所有节点 < 根节点 < 右子树所有节点」的规则。对红黑树进行中序遍历，就能直接得到按顺序排列的元素，这就是 TreeSet 遍历结果有序的根本原因。

   

2. 自平衡避免性能退化

   普通二叉查找树在极端情况下（比如按顺序插入数据）会退化成链表，导致时间复杂度从`O(logn)`降级为`O(n)`。而红黑树通过颜色标记和旋转操作，始终保持树的平衡，永远不会退化成链表，因此性能始终稳定。

------

## 三、两种排序规则（TreeSet 的核心）

**TreeSet 要实现排序，必须知道如何比较两个元素的大小，它提供了两种实现方式，优先级为：比较器排序 > 自然排序**。

### 1. 自然排序（默认排序）

- **实现方式**：要求存入的元素实现 `java.lang.Comparable` 接口，重写 `compareTo(T o)` 方法，定义元素的比较规则。

- 常见包装类的默认规则：

  - 数值类型（`Integer`、`Double` 等）：按数值从小到大升序排列

  - 字符串 / 字符类型：按字符的 ASCII 码值升序排列（字典序），比较规则为：从第一个字符开始逐位比较，ASCII 码小的在前；若前缀相同，短字符串排在前面

    

  例如比较 `abc`、`ab`、`dc`：

  1. 先比`abc`和`ab`：前两位`a`、`b`都一样，`abc`多一位，所以`ab`更小

  2. 再比`abc`和`dc`：第一位`a(97)`< `d(100)`，所以`abc`更小

     最终排序：`ab → abc → dc`

  

- 自定义对象的实现示例：

  ```java
  public class Student implements Comparable<Student> {
      private String name;
      private int age;
  
      // 按年龄升序排序，年龄相同则按姓名字典序排序
      @Override
      public int compareTo(Student o) {
          // this：当前要添加的新元素
          // o：红黑树中已存在的元素
          int ageCompare = this.age - o.age;
          // 年龄相同时，比较姓名
  	   //this.name.compareTo中的compareTo方法是String中已经重写好的，默认是按字符的ASCII码值升序排列，返回值可以是负数、0、正数
          return ageCompare == 0 ? this.name.compareTo(o.name) : ageCompare;
      }
  }
  ```

  

- 返回值含义：

  - 返回负数：当前元素比比较对象小 → 存入红黑树的**左子树**
  - 返回正数：当前元素比比较对象大 → 存入红黑树的**右子树**
  - 返回 0：当前元素与比较对象相等 → 判定为重复元素，不存入集合

  
  
  #### `compareTo` 方法的返回值规则（所有实现类都遵循这个约定）
  
  不管是 `String` 还是 `Integer`，只要实现了 `Comparable` 接口，`compareTo` 方法的返回值含义都是固定的：
  
  |  返回值  |                 含义（`a.compareTo(b)`）                  |
  | :------: | :-------------------------------------------------------: |
  | **负数** |            `a` 比 `b` 小，排序时 `a` 排在前面             |
  |  **0**   | `a` 和 `b` 相等，会被当成同一个键（TreeMap 中会覆盖旧值） |
  | **正数** |            `a` 比 `b` 大，排序时 `a` 排在后面             |
  
  ------
  
  ### 举几个 `String.compareTo` 的例子：
  
  ```java
  "a".compareTo("b");   // 返回负数（因为a的Unicode值 < b）
  "b".compareTo("a");   // 返回正数（因为b的Unicode值 > a）
  "张三".compareTo("李四"); // 按拼音字典序比较，返回正数（"张"的拼音比"李"靠后）
  "test".compareTo("test"); // 返回0，两个字符串完全相等
  ```
  
  
  
  

### 2. 比较器排序（自定义排序）

- **实现方式**：创建 TreeSet 对象时，传入一个实现了 `java.util.Comparator` 接口的比较器对象，重写 `compare(T o1, T o2)` 方法，自定义比较规则。

- **适用场景**：不想修改原类代码、或不想使用元素自带的自然排序时使用

- 示例（按字符串长度排序，长度相同再按字典序）：

  ```java
  TreeSet<String> set = new TreeSet<>(new Comparator<String>() {
      @Override
      public int compare(String o1, String o2) {
          //o1 = 正要往集合里添加的新元素 
  	   //o2 = 红黑树里已经存在的老元素
          // 先按字符串长度升序
          int lengthCompare = o1.length() - o2.length();
          // 长度相同时，按字典序升序
          return lengthCompare == 0 ? o1.compareTo(o2) : lengthCompare;
      }
  });
  ```

  

- **返回值含义**：和 `compareTo` 方法完全一致，负数、正数、0 分别对应左子树、右子树、重复元素

------

## 四、TreeSet 的去重机制（和 HashSet 的关键区别）

TreeSet 的去重逻辑和 `HashSet` 完全不同：

- `HashSet`：依赖 `hashCode()` 定位存储位置，再通过 `equals()` 方法判断是否重复
- `TreeSet`：完全依赖**比较方法的返回值**去重：只要 `compareTo()` 或 `compare()` 方法返回 `0`，TreeSet 就会判定两个元素为重复元素，不会存入集合。

⚠️ 关键注意点：哪怕两个对象的 `equals()` 方法返回 `false`，只要比较方法返回 `0`，TreeSet 依然会认为它们是重复元素，不会存储。

------

## 五、常见易错点

1. 自定义对象不实现比较规则会报错

   如果存入自定义对象，既没有实现 `Comparable`接口，也没有在创建 TreeSet 时传入 `Comparator`比较器，程序会直接抛出 `ClassCastException`，因为 TreeSet 不知道如何比较两个对象的大小。

   

2. 比较器排序会覆盖自然排序如果元素本身实现了 `Comparable`接口，但创建 TreeSet 时又传`Comparator`

    比较器，最终会以 `Comparator`的规则为准，`Comparable`的规则会失效。

    

3. 返回值正负写反会导致排序倒序比如把 `this.age - o.age`写成 `o.age - this.age`，会导致原本的升序变成降序，需要特别注意返回值的方向。

------

## 六、TreeSet 适用场景

- 需要对元素进行自动排序，同时又要保证元素不重复的场景
- 比如按分数排序的学生列表、按时间排序的日志记录、按数值大小去重并排序的数据集合等