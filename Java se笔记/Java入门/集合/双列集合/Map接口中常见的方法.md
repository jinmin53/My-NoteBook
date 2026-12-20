# Map 接口常见 API 精讲（老师课堂版・逐个拆解）

同学们，这些是 `Map` 接口的**通用核心方法**，所有双列集合（`HashMap`/`LinkedHashMap`/`TreeMap`等）都继承并使用这些方法，功能完全一致，只是底层实现不同。我们逐个讲透：

------



|      方法       |     核心功能     |               关键细节                |
| :-------------: | :--------------: | :-----------------------------------: |
|      `put`      |  增 / 改键值对   |         键重复覆盖，返回旧值          |
|    `remove`     |     按键删除     | 返回被删除键对应的值，无键则返回 null |
|     `clear`     |     清空集合     |          一键清空，无返回值           |
|  `containsKey`  |  判断键是否存在  |           效率极高，推荐用            |
| `containsValue` |  判断值是否存在  |            效率低，谨慎用             |
|    `isEmpty`    | 判断集合是否为空 |           等价于`size()==0`           |
|     `size`      |  获取键值对总数  |           键重复不增加计数            |

## 一、`V put(K key, V value)`：添加 / 修改键值对

### 核心作用

向 Map 中添加一对键值对，或者修改已存在键对应的旧值。

### 返回值细节（必记！）

- 当**键不存在**时：添加新键值对，方法返回值返回 `null`，因为没有旧值被覆盖
- 当**键已存在**时：用新值覆盖旧值，返回**被覆盖的旧值**

### 代码示例

```java
Map<String, Integer> map = new HashMap<>();

// 1. 键不存在：添加新数据，返回null
Integer old1 = map.put("张三", 18);
System.out.println(old1); // null

// 2. 键已存在：覆盖旧值，返回旧值
Integer old2 = map.put("张三", 20);
System.out.println(old2); // 18（被覆盖的旧值）
```

### 易错点提醒

- 键是**唯一的**，重复键只会保留最后一次写入的值，旧值会被直接覆盖，不会报错。
- 不要误以为返回值是新值，它永远是**被操作的旧值**。

------

## 二、`V remove(Object key)`：根据键删除键值对

### 核心作用

根据指定的键，删除对应的整组键值对。

### 返回值细节

- 键存在：删除成功，返回**被删除的值**
- 键不存在：不执行操作，返回 `null`

### 代码示例

```java
map.put("张三", 18);
map.put("李四", 20);

// 1. 键存在：删除成功，返回被删除的值
Integer val1 = map.remove("张三");
System.out.println(val1); // 18

// 2. 键不存在：返回null，不报错
Integer val2 = map.remove("王五");
System.out.println(val2); // null
```

### 易错点提醒

- 只能**通过键删除**，不能直接通过值删除。如果想根据值删除，需要先遍历找到对应的键，再执行删除。
- 删除不存在的键不会抛出异常，只会返回 `null`。

------

## 三、`void clear()`：清空所有键值对

### 核心作用

一键清空 Map 中的所有数据，集合长度直接变为 0。

### 代码示例

```java
map.put("张三", 18);
map.put("李四", 20);
System.out.println(map.size()); // 2

map.clear();
System.out.println(map.size()); // 0
```

### 易错点提醒

- 此方法没有返回值，调用后集合数据会被直接清空，无法撤销，使用前请确认是否需要保留数据。

------

## 四、`boolean containsKey(Object key)`：判断是否包含指定键

### 核心作用

检查 Map 中是否存在指定的键。

### 返回值

- 键存在：返回 `true`
- 键不存在：返回 `false`

### 代码示例

```java
map.put("张三", 18);
System.out.println(map.containsKey("张三")); // true
System.out.println(map.containsKey("王五")); // false
```

### 易错点提醒

- 这是 Map 中**效率极高**的方法（底层哈希查找，时间复杂度 O (1)），可以放心频繁调用。
- 不要和`containsValue`搞混，它只判断键，不判断值。

------

## 五、`boolean containsValue(Object value)`：判断是否包含指定值

### 核心作用

检查 Map 中是否存在任意一个键，对应了指定的值。

### 返回值

- 存在任意一个键对应该值：返回 `true`
- 没有任何键对应该值：返回 `false`

### 代码示例

```java
map.put("张三", 18);
map.put("李四", 18); // 两个键对应同一个值
System.out.println(map.containsValue(18)); // true
System.out.println(map.containsValue(25)); // false
```

### 易错点提醒

- 这个方法**效率较低**（需要遍历所有值，时间复杂度 O (n)），大集合中不建议频繁使用。
- 值是可以重复的，只要有一个键匹配，就会返回`true`。

------

## 六、`boolean isEmpty()`：判断集合是否为空

### 核心作用

判断 Map 中是否没有任何键值对（即长度为 0）。

### 返回值

- 集合为空（size=0）：返回 `true`
- 集合有数据：返回 `false`

### 代码示例

```java
Map<String, Integer> emptyMap = new HashMap<>();
System.out.println(emptyMap.isEmpty()); // true

map.put("张三", 18);
System.out.println(map.isEmpty()); // false
```

### 补充说明

- 功能和 `size() == 0` 完全等价，但代码可读性更强，推荐使用。

------

## 七、`int size()`：获取键值对的个数

### 核心作用

返回 Map 中**键值对的总数**（也就是键的数量，因为键唯一，一一对应）。

### 代码示例

```java
map.put("张三", 18);
map.put("李四", 20);
map.put("王五", 22);
System.out.println(map.size()); // 3
```

### 易错点提醒

- 键重复的情况下，`put`操作不会增加 size，比如：

  ```java
  map.put("张三", 18);
  map.put("张三", 20); // 覆盖旧值，size不会变化
  System.out.println(map.size()); // 1
  ```

- 它返回的是键值对的总数，不是值的数量，也不是键的数量（三者是一致的）。

