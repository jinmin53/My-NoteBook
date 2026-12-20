![Swagger常见注解](G:\苍穹外卖\assets\Swagger常见注解.png)

# Knife4j (Swagger) 四个注解代码示例

> 这 4 个注解作用：给接口文档添加中文说明，让`doc.html`页面可读性更好。
>
> 包路径：`io.swagger.annotations`

## 1. @Api 作用在 Controller 类上

用来描述整个控制器模块。

```java
import io.swagger.annotations.Api;
import io.swagger.annotations.ApiOperation;

@Api(tags = "员工管理模块") // 描述当前这个Controller是干什么的
@RestController
@RequestMapping("/admin/employee")
public class EmployeeController {
    // ...接口方法
}
```

## 2. @ApiOperation 作用在 Controller 接口方法上

写在每个接口方法上，描述这个接口的功能用途。

```java
@Api(tags = "员工管理模块")
@RestController
@RequestMapping("/admin/employee")
public class EmployeeController {

    @ApiOperation(value = "员工登录接口") //描述该接口作用
    @PostMapping("/login")
    public Result login(@RequestBody EmployeeLoginDTO dto){
        return Result.success();
    }

    @ApiOperation(value = "新增员工接口")
    @PostMapping
    public Result add(@RequestBody EmployeeDTO dto){
        return Result.success();
    }
}
```

## 3. @ApiModel 作用在 DTO/VO/Entity 实体类上

描述整个数据模型（请求体、返回体对象）。

## 4. @ApiModelProperty 作用在类的属性字段上

描述每一个字段的含义，可以指定`required = true`标记为必填。

```java
import io.swagger.annotations.ApiModel;
import io.swagger.annotations.ApiModelProperty;

@ApiModel(description = "员工登录提交的数据模型") //描述这个DTO类
public class EmployeeLoginDTO {

    @ApiModelProperty(value = "员工用户名", required = true) //描述字段，true代表必填
    private String username;

    @ApiModelProperty(value = "员工登录密码", required = true)
    private String password;
}
```

### 效果说明

不加注解：接口文档只会显示变量名`username`、方法名`login`，全是英文标识符，阅读困难。

加上注解：打开`doc.html`页面，会展示中文说明：

- 模块名称：员工管理模块
- 接口说明：员工登录接口
- 请求对象说明：员工登录提交的数据模型
- 字段：员工用户名（必填）