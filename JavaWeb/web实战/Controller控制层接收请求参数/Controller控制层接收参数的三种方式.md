![](G:\JavaWeb\asset\Controller控制层接收参数的第一种方式.png)



![Controller控制层接收参数的第一种方式](G:\JavaWeb\asset\Controller控制层接收参数的第二种方式.png)

将`required`设置为`false`的代码书写格式如下：

```java
@DeleteMapping("/depts")
  public Result deleteDept(@RequestParam(value = "id",required = false) Integer id) { //根据id删除某个部门的信息
        deptService.deleteDept(id);
        return Result.success();
    }
```

`@RequestParam还可以为形参设置默认值`

![](G:\JavaWeb\asset\@RequestParam为形参设置默认值.jpg)



![Controller控制层接收参数的第一种方式](G:\JavaWeb\asset\Controller控制层接收参数的第三种方式.png)

![](G:\JavaWeb\asset\Controller控制层接收参数的三种方式的小结.png)