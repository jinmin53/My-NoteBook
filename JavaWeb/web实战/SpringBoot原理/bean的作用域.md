![](G:\JavaWeb\asset\bean作用域（1）.png)

![bean作用域（1）](G:\JavaWeb\asset\bean作用域（2）.png)

# Bean 作用域：singleton 与 prototype

`@Scope`注解用来定义 Bean 的作用域，控制 Spring 容器创建 Bean 实例的规则。Spring 一共提供 5 种作用域，**`singleton`、`prototype`是通用作用域；request、session、application 仅 Web 环境生效**。

## 1. singleton 单例（默认）

```java
@Scope("singleton") // 可以省略，不写@Scope默认就是singleton
@RestController
public class DeptController {}
```

- **规则**：整个 Spring 容器，同一个 bean 名称**只会创建 1 个对象实例，全局所有地方共用这一个对象**。

- **实例创建时机**：项目启动，Spring 容器初始化时就创建对象；加上`@Lazy`注解，会延迟到**第一次使用该 Bean 时才创建**。

- 无状态 Bean（推荐）

  PPT 中`DeptController`就是典型无状态 Bean：类中没有成员变量用来存储业务数据，只有`@Autowired`

  注入的依赖。

  没有用来保存业务数据的成员变量，多线程并发访问，不会修改对象的成员状态，线程安全。

> Controller、Service、Mapper 开发中全部默认使用 singleton。优势：节约内存，提升性能。

⚠️风险：**如果 singleton Bean 中定义成员变量存储业务数据，就变成有状态 Bean，多线程并发修改成员变量，会发生数据错乱，线程不安全**。

## 2. prototype 多例

```java
@Scope("prototype")
@Component
public class DataProcessor {
    //成员变量，用来暂存业务数据
    private List<EmpModel> dataList = new ArrayList<>();
    private Integer errCount = 0;
}
```

- **规则**：**每次从容器获取 / 注入这个 Bean，都会创建全新的对象实例**。

- 使用场景：有状态 Bean。

  PPT 例子`DataProcessor`，成员变量`dataList`、`errCount`用来保存业务处理过程的数据。如果用 `singleton`，所有请求共用同一个 List 和计数，请求之间数据互相污染。设置`prototype`，每次拿到新对象，每个请求拥有自己独立的成员变量，互不干扰。

> 重要细节：Spring 容器只负责创建 prototype 对象，**不会管理它的销毁生命周期**，对象销毁交给 JVM 垃圾回收。singleton 在容器关闭时会执行销毁回调。

### 有状态 Bean vs 无状态 Bean

1. **无状态 Bean**：不存在存储业务数据的成员变量。可以安全使用 singleton。
2. **有状态 Bean**：成员变量用来保存业务数据。不能用 singleton，需要配置 prototype。



![bean的管理小结](G:\JavaWeb\asset\bean的管理小结.png)