![](G:\MySQL笔记\assets\XML映射配置.jpg)

![](G:\MySQL笔记\assets\XML映射文件的注意事项.jpg)

下面是**MyBatis 官方标准的 XML 映射文件模板**

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="org.mybatis.example.BlogMapper">
  //SQL语句书写处
</mapper>
```

### 核心结构（3 部分）

1. 开头声明：

   `<?xml ...?>`\+ `<!DOCTYPE ...>`是 XML 文件的格式声明和 MyBatis 语法校验规则，必须写，保证文件合法。

   

2. 根标签`<mapper namespace="...">`核心绑定配置：

   `namespace`必须写 Mapper 接口的全限定类名（包名 + 接口名），把 XML 和对应的接口绑定。

   

3. SQL 标签（如`<select>`）

   - `id`：必须和 Mapper 接口的方法名完全一致；
   - `resultType`：对应方法的返回类型（如果返回值是一个对象，则需要写出该对象的全类名）；
   - 中间写具体 SQL 语句，支持所有 MyBatis 特性（动态 SQL、多表联查等）。
   - **一份`xml`文件中可以书写多条`SQL`语句。**

   

   