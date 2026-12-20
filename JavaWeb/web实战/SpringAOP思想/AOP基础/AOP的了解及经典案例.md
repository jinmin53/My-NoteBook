![](G:\JavaWeb\asset\什么是AOP.png)

![](G:\JavaWeb\asset\AOP程序的经典案例.png)

# Spring AOP 讲解

## 1. 什么是 AOP

AOP 全称 **Aspect Oriented Programming，面向切面编程（面向方面编程）**

> AOP 属于**编程思想**，**SpringAOP 是 Spring 框架对这个思想的具体实现**。
>
> 通俗理解：**面向特定方法编程**，在**不修改原有业务代码的前提下**，给一批目标方法新增额外功能。

## 2. 案例（PPT 的耗时统计场景）

需求：统计所有 Service 业务方法的执行耗时。

### 原始编码方式

在每一个业务方法内部，手写计时代码：记录开始时间、执行业务、记录结束时间、打印耗时。

```java
public List<Dept> list(){
    long beginTime = System.currentTimeMillis();
    List<Dept> deptList = deptMapper.list();
    long endTime = System.currentTimeMillis();
    log.info("执行耗时：{} ms", endTime - beginTime);
    return deptList;
}
```

❌存在问题：

1. 大量重复代码，每个方法复制粘贴计时逻辑
2. **侵入业务代码**：计时日志代码和业务逻辑混写在一起
3. 如果要修改计时逻辑，所有业务方法都要改动，维护麻烦

### AOP 实现方式

业务 Service 代码**完全不动，只保留纯粹业务逻辑**。

单独写一个**切面类**，配置**切点**拦截所有 service 层方法，在切面类编写计时逻辑。

当目标 service 方法运行时，会**自动执行**切面里面的增强代码。

```java
@Slf4j
@Aspect
@Component
public class RecordTimeAspect {
    @Around("execution(* com.itheima.service.*.*(..))")
    public Object recordTime(ProceedingJoinPoint pjp) {
        long beginTime = System.currentTimeMillis();
        //执行原始业务方法
        Object result = pjp.proceed();
        long endTime = System.currentTimeMillis();
        log.info("执行耗时:{}ms", endTime-beginTime);
        return result;
    }
}
```