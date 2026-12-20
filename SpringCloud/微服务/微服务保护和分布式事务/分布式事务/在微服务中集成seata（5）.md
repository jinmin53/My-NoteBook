![](G:\SpringCloud\assets\微服务集成seata步骤一.png)

补充：不要将`Seata`依赖直接写在公共的`common`模块下，正确的方式是写在那些需要进行事务管理的微服务项目下（不是所有的微服务都要进行事务管理的）。

![](G:\SpringCloud\assets\微服务集成seata步骤二.png)

补充：对于编写Seata的配置项，我们可以采取共享配置的方式抽取到Nacos中进行管理。

## application.yml 配置详解

配置整体分为三大块：注册中心配置、事务分组配置、事务分组与 TC 集群映射，和右侧的层级结构一一对应。

### 1. 注册中心配置 `seata.registry`

```yaml
seata:
  registry: # 注册中心的配置，微服务根据这些信息去注册中心获取TC服务地址
    type: nacos # 注册中心类型 nacos
    nacos:
      server-addr: 192.168.19.129:8848
      namespace: ""
      group: DEFAULT_GROUP
      application: seata-server # seata服务名称
      username: nacos
      password: nacos
```

**核心作用**：告诉微服务「去哪个注册中心、找哪个名字的 Seata Server」。

| 配置项                      | 说明                                                         | 对应右侧层级   |
| --------------------------- | ------------------------------------------------------------ | -------------- |
| `type: nacos`               | 注册中心类型为 Nacos，必须和 Seata 服务端的注册中心类型一致  | -              |
| `server-addr`               | Nacos 注册中心的访问地址                                     | 最顶层入口     |
| `namespace`                 | Nacos 命名空间，用于环境隔离，必须和 Seata Server 注册时一致 | `namespace` 层 |
| `group`                     | Nacos 分组，必须和 Seata Server 注册Nacos时一致              | `group` 层     |
| `application: seata-server` | 要查找的 Seata Server 服务名，必须和 Seata 服务端配置的服务名完全一致 | `service` 层   |
| `username`/`password`       | Nacos 的登录账号                                             | -              |

### 2. 事务分组 `seata.tx-service-group`

```yaml
  tx-service-group: hmall # 事务组名称
```

**核心作用**：给当前微服务定义所属的**事务分组**。 事务分组是 Seata 的逻辑隔离单位：同一个业务域的所有微服务（比如订单、购物车、库存都属于商城业务），配置同一个事务分组名，它们的全局事务会被归为一组，由对应 TC 集群统一协调。 图中 `hmall` 就是整个商城业务的事务分组标识。

### 3. 事务分组与 TC 集群映射 `seata.service.vgroup-mapping`

```yaml
  service:
    vgroup-mapping: # 事务组与tc集群的映射关系
      hmall: "default"
```

**核心作用**：建立「事务分组」和「TC 集群」的绑定关系，告诉微服务：我这个事务组，要连接哪个 TC 集群。

- 键 `hmall`：就是上面定义的事务分组名。
- 值 `"default"`：对应的 TC 集群名称，对应右侧层级图最底层的 `cluster` 层。
- 规则：一个事务分组只能映射一个 TC 集群；一个 TC 集群可以承载多个事务分组。

------

## 三、整体工作流程

1. 微服务启动，读取注册中心配置，连接 Nacos。
2. 根据 `application: seata-server` 从 Nacos 中找到 Seata Server 的服务实例列表。
3. 根据 `vgroup-mapping` 的映射，找到 `hmall` 事务组对应的 `default` TC 集群，建立通信连接。
4. 业务执行时，TM 向 TC 申请全局事务，RM 向 TC 注册分支事务，由 TC 统一协调所有分支的提交或回滚。