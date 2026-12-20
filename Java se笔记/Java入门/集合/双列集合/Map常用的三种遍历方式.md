# Map 集合的三种遍历方式精讲（老师课堂版）

同学们，Map 是双列集合，**没有索引**，所以不能用普通的`for(int i=0;...)`循环遍历，只能通过下面三种方式来获取键和值。我们逐个讲透原理、步骤、代码和适用场景👇

------

## 一、方式 1：键找值遍历（`keySet()` 方式）

### 1. 核心原理

把 Map 中 **所有的键（Key）** 取出来，存到一个`Set`集合里（叫键集），然后遍历这个`Set`集合，拿到每个键，再通过`get(key)`方法，从 Map 中获取对应的值。

### 2. 操作步骤（固定三步）

1. **获取键集**：调用`map.keySet()`，得到所有键组成的`Set<K>`集合。
2. **遍历键集**：用增强 for 循环 / 迭代器遍历这个`Set`，拿到每一个`key`。
3. **根据键取值**：调用`map.get(key)`，获取`key`对应的`value`。

### 3. 完整代码示例

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Set;

public class MapTraverse {
    public static void main(String[] args) {
        // 1. 创建Map并添加数据
        Map<String, Integer> map = new HashMap<>();
        map.put("张三", 18);
        map.put("李四", 20);
        map.put("王五", 22);

        // 方式1：键找值遍历
        // 步骤1：获取所有键的Set集合
        Set<String> keySet = map.keySet();
        // 步骤2：遍历键集，拿到每个key
        for (String key : keySet) {
            // 步骤3：根据key获取value
            Integer value = map.get(key);
            System.out.println("键：" + key + "，值：" + value);
        }
    }
}
```

### 4. 易错点 & 优缺点

✅ **优点**：

- 逻辑简单直观，和我们 “键找值” 的使用习惯一致，新手容易理解。

  

  ❌ 缺点：

- 效率略低：每次都要通过`get(key)`再查一次 Map，相当于两次哈希查找。

- 不适合只需要操作值的场景，必须先拿键再取值。

  

  ⚠️ 易错提醒：

- 遍历过程中**不能直接调用`map.put()`/`map.remove()`修改集合**，否则会抛出`ConcurrentModificationException`并发修改异常。

------

## 二、方式 2：键值对遍历（`entrySet()` 方式）

### 1. 核心原理

把 Map 中**每一对键值对（Key-Value）**，封装成一个`Map.Entry<K,V>`对象（叫 “键值对对象”），所有`Entry`对象组成一个`Set`集合（叫 “键值对集”），遍历这个`Set`集合，拿到每个`Entry`对象，再通过`getKey()`和`getValue()`直接获取键和值。

### 2. 操作步骤（固定三步）

1. **获取键值对集**：调用`map.entrySet()`，得到所有`Entry`对象组成的`Set<Map.Entry<K,V>>`集合。
2. **遍历键值对集**：用增强 for 循环 / 迭代器遍历这个`Set`，拿到每一个`entry`对象。
3. **直接获取键和值**：调用`entry.getKey()`获取键，`entry.getValue()`获取值。

### 3. 完整代码示例

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Set;

public class MapTraverse {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put("张三", 18);
        map.put("李四", 20);
        map.put("王五", 22);

        // 方式2：键值对遍历（entrySet）
        // 步骤1：获取所有键值对的Set集合
        Set<Map.Entry<String, Integer>> entrySet = map.entrySet();
        // 步骤2：遍历键值对集，拿到每个entry对象
        for (Map.Entry<String, Integer> entry : entrySet) {
            // 步骤3：直接获取键和值
            String key = entry.getKey();
            Integer value = entry.getValue();
            System.out.println("键：" + key + "，值：" + value);
        }
    }
}
```

### 4. 关键细节 & 优缺点

- `Map.Entry`是`Map`的内部接口，专门用来封装键值对，你可以把它理解成一个 “键值对的打包盒子”，一次就拿到了键和值，不用再查 Map。

  

  ✅ 优点：

- 效率最高：直接拿到键值对，不需要再调用`get(key)`，只需要一次遍历。

- 适合大数据量遍历，性能比`keySet()`方式更好。

  

  ❌ 缺点：

- 语法稍微复杂一点，需要理解`Map.Entry`的概念，新手一开始容易写错泛型。

------

## 三、方式 3：Lambda 表达式遍历（`forEach()` 方式）

### 1. 核心原理

Java 8 之后，`Map`接口新增了`forEach()`方法，支持用 Lambda 表达式简化遍历，底层会自动帮我们遍历每一对键值对，直接把`key`和`value`传给 Lambda 表达式的参数，我们只需要写处理逻辑即可。

### 2. 操作步骤（一步到位）

直接调用`map.forEach((k, v) -> { 这里写对k和v的处理逻辑 });`，`k`就是键，`v`就是值。

### 3. 完整代码示例

```java
import java.util.HashMap;
import java.util.Map;

public class MapTraverse {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put("张三", 18);
        map.put("李四", 20);
        map.put("王五", 22);

        // 方式3：Lambda表达式遍历（forEach）
        map.forEach((String key, Integer value) -> {
            System.out.println("键：" + key + "，值：" + value);
        });

        // 如果逻辑只有一行，还可以简化成：
        map.forEach((k, v) -> System.out.println("键：" + k + "，值：" + v));
    }
}
```

### 4. 关键细节 & 优缺点

✅ **优点**：

- 代码最简洁，一行就能搞定遍历，非常适合简单的打印、统计等操作。

- 支持函数式编程，代码更优雅。

  

  ❌ 缺点：

- 仅支持 Java 8 及以上版本，老版本无法使用。

- 遍历过程中**不能使用`break`/`continue`控制循环**，也不能直接修改 Map（增删元素会抛出异常），只能通过`return`跳出当前一次循环。

- 不适合复杂的遍历逻辑（比如需要中途终止循环、根据条件删除元素等）。

------

## 四、三种遍历方式对比 & 使用建议

|      遍历方式       |         核心原理          | 效率 |               适用场景               |
| :-----------------: | :-----------------------: | :--: | :----------------------------------: |
|  `keySet()` 键找值  |     遍历键集，再查值      | 中等 |   新手入门、只需要根据键操作的场景   |
| `entrySet()` 键值对 |    直接遍历键值对对象     | 最高 |  大数据量遍历、同时操作键和值的场景  |
|  `forEach` Lambda   | 底层封装遍历，Lambda 处理 | 中等 | Java 8+ 简单遍历、代码简洁优先的场景 |

------

### 必背结论

- 开发中**最推荐`entrySet()`方式**，效率最高，适合绝大多数场景。
- 简单打印 / 统计可以用 Lambda 方式，代码最简洁。
- `keySet()`方式适合刚入门理解 Map 结构，实际开发中用得少。

# 注意点（一句话背会）

1. **三种遍历方式都不能修改键（Key）**
2. **只有 entrySet () 可以直接、安全、官方推荐地修改值（Value）**
3. keySet () / Lambda 只能**间接通过`put`改值**，不是真正的直接修改
4. 三种方式**直接增删键值对都会报错**，只有 entrySet () 的迭代器可以安全删除

