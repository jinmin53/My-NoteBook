```yml
server:
  port: 7099

spring:
  application:
    name: seata-server

logging:
  config: classpath:logback-spring.xml
  file:
    path: ${user.home}/logs/seata
  # extend:
  #   logstash-appender:
  #     destination: 127.0.0.1:4560
  #   kafka-appender:
  #     bootstrap-servers: 127.0.0.1:9092
  #     topic: logback_to_logstash

console:
  user:
    username: admin
    password: admin

seata:
  config:
    # support: nacos, consul, apollo, zk, etcd3
    type: file
    # nacos:
    #   server-addr: nacos:8848
    #   group : "DEFAULT_GROUP"
    #   namespace: ""
    #   dataId: "seataServer.properties"
    #   username: "nacos"
    #   password: "nacos"
  registry:
    # support: nacos, eureka, redis, zk, consul, etcd3, sofa
    type: nacos
    nacos:
      application: seata-server
      server-addr: nacos:8848
      group : "DEFAULT_GROUP"
      namespace: ""
      username: "nacos"
      password: "nacos"
#  server:
#    service-port: 8091 #If not configured, the default is '${server.port} + 1000'
  security:
    secretKey: SeataSecretKey0c382ef121d778043159209298fd40bf3850a017
    tokenValidityInMilliseconds: 1800000
    ignore:
      urls: /,/**/*.css,/**/*.js,/**/*.html,/**/*.map,/**/*.svg,/**/*.png,/**/*.ico,/console-fe/public/**,/api/v1/auth/login
  server:
    # service-port: 8091 #If not configured, the default is '${server.port} + 1000'
    max-commit-retry-timeout: -1
    max-rollback-retry-timeout: -1
    rollback-retry-timeout-unlock-enable: false
    enable-check-auth: true
    enable-parallel-request-handle: true
    retry-dead-threshold: 130000
    xaer-nota-retry-timeout: 60000
    enableParallelRequestHandle: true
    recovery:
      committing-retry-period: 1000
      async-committing-retry-period: 1000
      rollbacking-retry-period: 1000
      timeout-retry-period: 1000
    undo:
      log-save-days: 7
      log-delete-period: 86400000
    session:
      branch-async-queue-size: 5000 #branch async remove queue size
      enable-branch-async-remove: false #enable to asynchronous remove branchSession
  store:
    # support: file 、 db 、 redis
    mode: db
    session:
      mode: db
    lock:
      mode: db
    db:
      datasource: druid
      db-type: mysql
      driver-class-name: com.mysql.cj.jdbc.Driver
      url: jdbc:mysql://mysql:3306/seata?rewriteBatchedStatements=true&serverTimezone=UTC
      user: root
      password: 123
      min-conn: 10
      max-conn: 100
      global-table: global_table
      branch-table: branch_table
      lock-table: lock_table
      distributed-lock-table: distributed_lock
      query-limit: 1000
      max-wait: 5000
    # redis:
    #   mode: single
    #   database: 0
    #   min-conn: 10
    #   max-conn: 100
    #   password:
    #   max-total: 100
    #   query-limit: 1000
    #   single:
    #     host: 192.168.150.101
    #     port: 6379
  metrics:
    enabled: false
    registry-type: compact
    exporter-list: prometheus
    exporter-prometheus-port: 9898
  transport:
    rpc-tc-request-timeout: 15000
    enable-tc-server-batch-send-response: false
    shutdown:
      wait: 3
    thread-factory:
      boss-thread-prefix: NettyBoss
      worker-thread-prefix: NettyServerNIOWorker
      boss-thread-size: 1

```



# 解读：

这是 **Seata Server（TC 事务协调者）** 的核心配置文件 `application.yml`，我们按模块逐段拆解，结合你当前 Docker 自定义网络的场景重点说明关键配置。

------

## 一、基础服务配置

```yml
server:
  port: 7099
spring:
  application:
    name: seata-server
```

- server.port: 7099：Seata Server 的 HTTP 端口，用于访问控制台、OpenAPI 调用。默认官方端口为 7091，这里自定义为 7099。
- 对应 RPC 通信端口（TM/RM 和 TC 交互的端口）默认规则为 `HTTP端口 + 1000`，也就是 8099，也可以通过 `seata.server.service-port` 手动指定。
- `spring.application.name`：应用名称，注册到注册中心时的服务标识。

------

## 二、日志配置

```yml
logging:
  config: classpath:logback-spring.xml
  file:
    path: ${user.home}/logs/seata
```

- 指定日志框架配置文件为 `logback-spring.xml`。
- 日志文件输出路径为用户目录下的 `logs/seata`。
- 注释掉的 `logstash-appender`、`kafka-appender` 是可选的日志上报扩展，可将日志输出到 Logstash、Kafka 做集中分析，默认关闭。

------

## 三、控制台登录配置

```yml
console:
  user:
    username: admin
    password: admin
```

Seata 控制台的登录账号密码，默认都是 `admin`，访问 `http://IP:7099` 时使用。

------

## 四、配置中心配置（seata.config）

```yml
seata:
  config:
    type: file
    # nacos:
    #   server-addr: nacos:8848
    #   group : "DEFAULT_GROUP"
    #   namespace: ""
    #   dataId: "seataServer.properties"
    #   username: "nacos"
    #   password: "nacos"
```

- `type: file`：Seata Server **自身的配置采用本地文件模式**，也就是读取当前这个 `application.yml`。
- 注释掉的 `nacos` 是可选方案：把 Seata Server 的配置托管到 Nacos 配置中心统一管理，支持热更新。当前未启用，使用本地文件配置。

------

## 五、注册中心配置（seata.registry）【核心】

```yml
  registry:
    type: nacos
    nacos:
      application: seata-server
      server-addr: nacos:8848
      group : "DEFAULT_GROUP"
      namespace: ""
      username: "nacos"
      password: "nacos"
```

这是你当前环境的核心配置，作用是**把 Seata Server 注册到 Nacos 注册中心**，**让各个微服务的 TM/RM 能从 Nacos 发现 TC 的地址，这样一来就不用每个服务都要手写 TC地址以减少代码重复。**

| 配置项                    | 说明                                                         |
| ------------------------- | ------------------------------------------------------------ |
| `type: nacos`             | 注册中心类型为 Nacos                                         |
| `application`             | 注册到 Nacos 的服务名，微服务里配置 Seata 时要对应这个服务名 |
| `server-addr: nacos:8848` | Nacos 地址，这里写容器名 `nacos`，可以通过容器名直接通信     |
| `group` / `namespace`     | Nacos 的分组和命名空间，使用默认值                           |
| `username` / `password`   | Nacos 的登录账号                                             |

------

## 六、安全配置（seata.security）

```yml
  security:
    secretKey: SeataSecretKey0c382ef121d778043159209298fd40bf3850a017
    tokenValidityInMilliseconds: 1800000
    ignore:
      urls: /,/**/*.css,/**/*.js,/**/*.html,/**/*.map,/**/*.svg,/**/*.png,/**/*.ico,/console-fe/public/**,/api/v1/auth/login
```

- `secretKey`：控制台登录 Token 的加密密钥。
- `tokenValidityInMilliseconds`：登录 Token 有效期，单位毫秒。
- `ignore.urls`：鉴权白名单，静态资源、登录接口等路径跳过鉴权。

------

## 七、服务端事务核心配置（seata.server）

```yml
  server:
    max-commit-retry-timeout: -1
    max-rollback-retry-timeout: -1
    rollback-retry-timeout-unlock-enable: false
    enable-check-auth: true
    enable-parallel-request-handle: true
    retry-dead-threshold: 13000
    xaer-nota-retry-timeout: 6000
    recovery:
      committing-retry-period: 1000
      async-committing-retry-period: 1000
      rollbacking-retry-period: 1000
      timeout-retry-period: 1000
    undo:
      log-save-days: 7
      log-delete-period: 8640000
    session:
      branch-async-queue-size: 5000
      enable-branch-async-remove: false
```

这是 TC 事务协调的核心参数，控制事务提交、回滚、重试、恢复的行为：

1. **重试超时**：`max-commit-retry-timeout`、`max-rollback-retry-timeout` 设为 `-1`，代表提交 / 回滚失败后无限重试，直到成功。
2. **恢复周期**：`recovery` 下的四个 `period` 都是 1000ms，代表每秒扫描一次处于「提交中、回滚中、超时」状态的事务，触发重试。
3. **Undo 日志**：`undo.log-save-days: 7` 代表回滚日志保留 7 天，到期自动清理。
4. **会话管理**：分支事务异步队列大小、是否异步移除分支会话等性能参数。

------

## 八、事务存储配置（seata.store）【核心】

```yml
  store:
    mode: db
    session:
      mode: db
    lock:
      mode: db
    db:
      datasource: druid
      db-type: mysql
      driver-class-name: com.mysql.cj.jdbc.Driver
      url: jdbc:mysql://mysql:3306/seata?rewriteBatchedStatements=true&serverTimezone=UTC
      user: root
      password: 123
      min-conn: 10
      max-conn: 100
      global-table: global_table
      branch-table: branch_table
      lock-table: lock_table
      distributed-lock-table: distributed_lock
      query-limit: 100
      max-wait: 5000
```

这是 Seata 的数据存储配置，决定全局事务、分支事务、锁信息存在哪里。

### 核心说明

- `mode: db`：**存储模式为数据库**，所有事务会话、分布式锁都持久化到 MySQL 中。相比 `file` 本地文件模式，DB 模式支持集群部署、数据持久化，是生产环境标准方案。
- `session.mode: db`、`lock.mode: db`：会话和锁都使用数据库存储。

### 数据库连接配置

| 配置项                                         | 说明                                                         |
| ---------------------------------------------- | ------------------------------------------------------------ |
| `datasource: druid`                            | 使用 Druid 数据库连接池                                      |
| `url: jdbc:mysql://mysql:3306/seata`           | 数据库地址，同样使用容器名 `mysql`，依赖 Docker 自定义网络的域名解析；数据库名为 `seata`，需要提前在 MySQL 中创建并导入 Seata 的建表 SQL |
| `user` / `password`                            | 数据库账号密码                                               |
| `min-conn` / `max-conn`                        | 连接池最小、最大连接数                                       |
| `global-table` / `branch-table` / `lock-table` | 数据库中的表名，分别存储全局事务、分支事务、行锁数据，需要提前创建 |

> 注释掉的 `redis` 是可选的 Redis 存储模式，性能更高但持久化弱于 DB，当前使用 MySQL 方案。