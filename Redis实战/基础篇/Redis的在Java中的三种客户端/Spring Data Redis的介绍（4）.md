![](G:\Redis实战\assets\spring data redis的介绍.png)

同学们，我们来系统讲解 **Spring Data Redis**，它是 Spring Boot 项目中操作 Redis 的工业标准方案，也是我们后续实战开发的核心工具。

### 定位与设计思想

Spring Data 是 Spring 官方推出的**统一数据访问层抽象框架**，它的目标是为各类数据库、存储中间件提供一致的编程模型，减少数据访问层的重复代码。而 Spring Data Redis 就是 Spring Data 体系中专门针对 Redis 的集成模块。

它的核心设计思想是**「上层统一 API，底层适配多客户端」**：

- 业务代码只需要调用 Spring 提供的统一接口，不需要关心底层到底是 Jedis 还是 Lettuce
- 切换底层 Redis 客户端，只需要修改依赖和配置，业务代码一行都不用改
- 自动完成连接获取、归还、异常转换、事务管理等通用逻辑，开发者只需要关注业务本身

> 简单理解：它不是新的 Redis 客户端，而是一个**封装层 / 抽象层**，帮我们屏蔽底层客户端的差异，简化 Redis 的开发。