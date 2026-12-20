![](G:\JavaWeb\asset\切入点表达式-execution.png)

注：**包名.类名** 这个部分强烈不建议省略。且**返回值部分如果是自定义的实体类，要写上该实体类的全类名才能被切入点表达式正确识别。**

**方法的形参要使用全类名来表示**

例如：

`@Around("execution(public void com.itheima.service.impl.DeptServiceImpl.delete(java.lang.Integer))")`

## 两个核心通配符

### 1. `*` 星号：匹配**单个独立任意单元**

可以用来通配返回值、包片段、类名、方法名片段、**一个参数**。

- `update*`：匹配以 update 开头的所有方法，`update()`、`updateById()`
- `(*)`：匹配**恰好有 1 个参数**的方法，且该参数的类型**是任意的**

示例：

```java
execution(* com.*.service.*.update*(*))
```

拆解：

- `*`：任意返回值
- `com.*.service`：com 下**一级**子包中的 service 包
- `*.`：包下任意类
- `update*`：以 update 开头的方法
- `(*)`：方法只能有 1 个参数

### 2. `..` 两点：匹配**多个连续任意单元（只能写在两个位置）**

1. 写在包位置：匹配任意层级子包`com.itheima..`→ `com.itheima` 以及它所有子包，无限层级

2. 写在参数位置`(..)`：匹配**任意数量、任意类型参数**（0 个、1 个、多个参数都可以）

示例：

```java
execution(* com.itheima..DeptService.*(..))
```



### `3.`

![](G:\JavaWeb\asset\切入点表达式的书写建议.png)

**什么叫描述切入点方法尽量基于接口描述的方式？**

答：好比如现在在`com.itheima.service`这个包路径下还有一层包叫`impl`，专门存放`service`包下所有接口的实现类，此时表达式我写成`execution(* com.itheima.service.*.*(..))`,会匹配 service 包下接口定义的方法；实现类重写接口方法会拦截；实现类独有的方法拦截不到。

