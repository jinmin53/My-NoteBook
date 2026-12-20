![](G:\SpringCloud\assets\Active profiles local.png)

# Active profiles: local 讲解

这个 `local` 就是 **SpringBoot 的环境激活配置（profile）**

## 核心作用

SpringBoot 可以写多套配置文件，区分不同运行环境：

- `application-local.yml`：**本地开发环境**，你在 IDEA 直接启动项目时用这套
- `application-dev.yml`：开发服务器环境
- `application-prod.yml`：生产环境

> 你这里填 `local`，代表：启动 `HMallApplication` 的时候，**自动加载 application.yml + application-local.yml**，使用本地开发的配置。