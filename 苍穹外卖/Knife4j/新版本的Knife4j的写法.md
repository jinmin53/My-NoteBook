## 1. 新版本：knife4j-openapi2-spring-boot-starter

1. starter 内置自动装配，**内部自动帮我们创建 Docket 对象**，不用手写
2. 把文档标题、描述、联系人、版本、扫描包、分组全部放到 yml 配置文件
3. starter 自带静态资源映射，不用自己配置
4. 两步即可启用：
   - ① Maven 引入 knife4j-openapi2-spring-boot-starter 依赖
   - ② application.yml 编写 knife4j 配置

## 2. 依赖代码

```xml
<!--swagger knife4j-->
<dependency>
    <groupId>com.github.xiaoymin</groupId>
    <artifactId>knife4j-openapi2-spring-boot-starter</artifactId>
    <version>4.1.0</version>
</dependency>
```

## 3. YAML 配置

```yml
knife4j:
  enable: true
  openapi:
    title: 用户管理接口文档
    description: "用户管理接口文档"
    email: zhanghuyi@itcast.cn
    concat: 虎哥
    url: https://www.itcast.cn
    version: v1.0.0
  group:
    default:
      group-name: default
      api-rule: package
      api-rule-resources:
        - com.itheima.mp.controller
```

字段对应：

- title、description、email、concat、version → 旧代码`ApiInfo`
- api-rule-resources → 指定扫描 controller 包，等价`basePackage`
- group 分组配置 → 对应多个 Docket 实现接口分组

## 4. 访问地址

```
http://localhost:项目端口/doc.html
```

## 5. 补充要点

1. 底层仍然是 SpringFox Swagger2，Docket 对象**存在，只是由框架自动生成**
2. 局限：简单场景 yml 足够；复杂动态场景（动态分组、根据环境切换），仍然需要手写 Docket
3. 版本兼容：该 starter 是 OpenAPI2，**不支持 SpringBoot3**；SpringBoot3 要用 OpenAPI3 + SpringDoc + knife4j-openapi3

## 6. 一句话总结

原生 Swagger2 没有自动配置，必须手写 Docket；Knife4j starter 利用 SpringBoot 自动装配，内部生成 Docket，配置迁移到 yml，简化开发。