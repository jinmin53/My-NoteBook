![](G:\JavaWeb\asset\切入点表达式-annotation.png)

# @annotation 注解型切入点表达式

`execution()`是通过**包、类、方法签名**匹配方法；

`@annotation()`是**匹配标记了指定自定义注解的方法**。哪个方法贴了这个注解，哪个方法就被 AOP 增强。

## 1. 自定义注解 LogOperation 代码解析

```java
package com.itheima.anno;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

//该注解只能写在方法上
@Target(ElementType.METHOD)
//重点：运行时保留注解，AOP运行时通过反射读取注解，**没有这个配置AOP会失效**
@Retention(RetentionPolicy.RUNTIME)
public @interface LogOperation {
}
```

> ⚠️核心坑：`@Retention(RetentionPolicy.RUNTIME)`必须写。
>
> 如果不写，运行时 SpringAOP 看不到这个注解，切点不会触发。写上则会保留到运行时，使AOP切面能通过反射读取该注解。

## 2. 切面的切点写法

```java
@Around("@annotation(com.itheima.anno.LogOperation)")
public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {
    long start = System.currentTimeMillis();
    Object result = joinPoint.proceed();
    //增强逻辑
    return result;
}
```

表达式含义：**只要目标方法上加了`@LogOperation`注解，就执行这个环绕通知**。

## 3. 业务代码使用

```java
//给方法打上自定义注解，该方法就会被AOP拦截
@LogOperation
@DeleteMapping
public Result delete(Integer id){
    System.out.println("根据ID删除部门数据："+id);
    deptService.delete(id);
    return Result.success();
}

//没有写@LogOperation的方法，不会执行切面逻辑
@GetMapping
public Result list(){
    return Result.success();
}
```