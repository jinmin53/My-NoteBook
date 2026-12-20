![IService接口中的方法](G:\SpringCloud\assets\IService接口中的方法.png)

![](G:\SpringCloud\assets\lambdaQuery和lambdaUpdate的用法.png)

![IService实际开发中的继承结构](G:\SpringCloud\assets\IService实际开发中的继承结构.png)

![](G:\SpringCloud\assets\IService接口小结.png)

# MyBatisPlus IService 讲解

##  IService 是什么

MP 在 BaseMapper 之外，额外提供的**Service 层通用接口**。 BaseMapper 只作用于 Mapper 层；IService 把 CRUD、批量操作封装到 Service 层，底层还是调用 BaseMapper。

类关系图（第三张 PPT）

- `IService`：顶层接口，定义大量通用方法
- `UserService`：我们自己写的业务接口，**继承 IService**
- `ServiceImpl`：MP 提供的 IService 默认实现类
- `UserServiceImpl`：我们自己的实现类，**继承 ServiceImpl + 实现 UserService**