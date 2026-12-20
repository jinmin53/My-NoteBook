![](G:\SpringCloud\assets\MybatisX插件.png)

![](G:\SpringCloud\assets\MybatisX生成代码的选项讲解1.png)

## 一、每个选项的含义

### 1. 顶部路径相关

- **module path**：当前项目的根目录，一般自动识别，不用改。
- **base package**：基础包名，就是所有生成代码的根包，这里是`com.itheima.mp`，不用改。
- **base path**：源码存放路径，这里是`src/main/java`，Java 代码目录，不用改。

### 2. 通用设置

- **encoding**：文件编码，默认 UTF-8 就对了，不用改。

- **superClass**：生成的实体类要继承的父类，一般留空，不需要额外继承通用父类就不用填。

- class name strategy：类名命名规则

  - `camel`：驼峰命名，表名`address`会生成类名`Address`，表名`user_address`会生成`UserAddress`
- `same as tablename`：类名和表名完全一样，不做驼峰转换，一般选默认的 camel 就行。

### 3. 前缀后缀忽略（常用，按需填）

- **ignore table prefix**：忽略表名前缀，比如你的表叫`tb_user`、`tb_address`，填`tb_`，生成的类名就不会带`tb_`前缀，直接是`User`、`Address`。
- **ignore table suffix**：忽略表名后缀，比如表叫`user_info`，填`_info`，生成类名就是`User`。
- **ignore field prefix**：忽略字段名前缀，比如字段叫`t_name`、`t_age`，填`t_`，生成的 Java 属性就叫`name`、`age`，不带`t_`。
- **ignore field suffix**：忽略字段名后缀，和前缀同理。
- **extra class suffix**：额外的类名后缀，比如你想所有实体类都叫`AddressPO`、`UserPO`，这里填`PO`就会自动加上。

### 4. 包结构

- **relative package**：相对包名，这里是`domain.po`，意思是实体类最终放在`com.itheima.mp.domain.po`这个包下面，对应你截图左边已经有的 po 包，不用改。

### 5. 下方表映射

- **tableName**：数据库里的表名，这里是`address`。
- **className**：要生成的 Java 类名，这里自动转成了`Address`，你可以手动改，一般默认就行。



![](G:\SpringCloud\assets\MybatisX生成代码的选项讲解2.png)

## 一、annotation（注解组）

- **None**：不生成任何注解
- **Mybatis-Plus 2**：旧版 MyBatis-Plus 的注解规范，现在没人用
- **Mybatis-Plus 3**：✅必选，你用的是新版 MyBatis-Plus，选这个就会自动加上`@TableName`、`@TableId`这些 MP 注解
- **JPA**：JPA 规范注解，你不用 JPA 持久层就不用选

------

## 二、options（功能选项，逐个讲）

- **Comment**：✅勾上，把数据库表字段的中文注释自动生成到 Java 属性上方，不用自己写注释
- **Model**：✅必勾，不勾就不会生成实体类（PO）
- **toString/hashCode/equals**：✅勾上，自动生成这三个常用方法，不用手写
- **Lombok**：✅勾上，自动加`@Data`注解，比手写 getter/setter 方便 10 倍
- **Serializable**：✅勾上，让实体类实现序列化接口，后续存 Redis、做缓存都不会报错
- **Actual Column**：不勾，保持 Java 属性驼峰命名，不用和数据库列名完全一致
- **Actual Column Annotation**：不勾，不需要额外加列名注解
- **JSR310:Date API**：✅勾上，自动用 Java8 的 LocalDateTime 类型接收时间字段，不用旧的 Date
- **JdbcType**：不勾，不需要额外生成 JdbcType 类型注解

------

## 三、template（代码模板组）

- **custom-model-swagger**：带 Swagger 接口注解的模板，如果你要做接口文档用 Swagger 就选这个
- **default-all**：最通用的默认模板，不需要 Swagger 的话选它就对
- **mybatis-plus2 / mybatis-plus3**：✅推荐选这个，对应旧版 / 新版 MP 的模板，选它才会自动生成**实体类 + Mapper 接口 + Mapper.xml + Service 接口 + ServiceImpl 实现类**全套代码
- **default-empty**：空模板，啥代码都不生成，别选
- **openapi3**：OpenAPI3 规范模板，做开放平台接口才用