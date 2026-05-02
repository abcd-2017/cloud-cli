# CLAUDE.md - cloud-cli

## 核心约束

1. **必须使用中文回答** —— 所有与用户的交流、代码注释、commit 信息均使用中文。
2. **JDK 11 兼容** —— 所有代码必须兼容 Java 11，不得使用 Java 12+ 特性（如 switch 表达式、文本块、record 等）。
3. **遵循现有模块结构** —— 新增通用能力放入 `cloud-cli-common` 下的对应子模块，新增业务服务在根目录新建独立模块。
4. **统一依赖管理** —— 所有依赖版本在根 `pom.xml` 的 `<dependencyManagement>` 中声明，子模块不得自行指定版本号。
5. **禁止引入新的 JSON 库** —— JSON 序列化统一使用 Fastjson2，已有 Gson 用于遗留场景，不得引入 Jackson 等第三方 JSON 库。

## 项目概述

cloud-cli 是一个 Spring Cloud 微服务脚手架项目，提供开箱即用的微服务基础能力。通过引入 starter 依赖或注解即可按需启用功能模块。

- **GroupId**: `com.cli`
- **版本**: `1.0`
- **Spring Boot**: 2.6.3
- **Spring Cloud**: 2021.0.1
- **Spring Cloud Alibaba**: 2021.0.1.0

## 构建命令

```bash
# 编译安装（跳过测试）
mvn clean install -DskipTests

# 编译并运行测试
mvn clean install

# 仅编译
mvn clean compile

# 启动 Gateway
mvn -pl cloud-gateway spring-boot:run
```

## 模块结构

```
cloud-cli
├── cloud-cli-common                    —— 公共工具库（父 POM）
│   ├── cloud-common-core               —— 核心包：统一返回体 Result、全局异常处理、跨域过滤器、常量
│   ├── cloud-common-modules            —— 微服务基础设施：Nacos 注册/配置、Sentinel、OpenFeign
│   ├── cloud-common-knife4j            —— API 文档：Knife4j/Swagger，通过 @EnableKnife4jApi 启用
│   ├── cloud-common-mybatis            —— 数据库操作：MyBatis-Plus + 代码生成器
│   ├── cloud-common-redis              —— 缓存：RedisTemplate (Fastjson2 序列化) + Redisson 分布式锁
│   └── cloud-common-logs               —— 日志收集：Logstash → Elasticsearch
├── cloud-gateway                       —— API 网关（路由转发 + Swagger 文档聚合）
└── pom.xml                             —— 根 POM，统一版本和依赖管理
```

## 包命名规范

- 核心模块：`com.core.*`
- 网关模块：`com.gateway.*`
- Knife4j 模块：`com.knife4j.*`
- 微服务组件模块：`com.modules.*`
- MyBatis 模块：`com.mybatis.*`
- Redis 模块：`com.redis.*`

## 技术栈与约束

| 类别 | 技术选型 | 约束 |
|------|---------|------|
| JSON | Fastjson2 | 首选，禁止引入其他 JSON 库 |
| ORM | MyBatis-Plus 3.5.2 | 使用代码生成器前确认表结构已定型 |
| API 文档 | Knife4j 3.0.3 | 通过 `@EnableKnife4jApi` 注解启用 |
| 缓存 | Redis + Redisson 3.17.7 | Redisson 用于分布式锁场景 |
| 工具包 | Hutool 5.8.9 | 通用工具方法优先使用 Hutool |
| 简化代码 | Lombok 1.18.24 | 所有实体类使用 @Data，日志使用 @Slf4j |
| 日志 | Logstash + Logback 7.2 | 日志收集到 Elasticsearch |

## 代码规范

- 使用 Lombok 简化代码（`@Data`、`@Slf4j`、`@Builder` 等），减少手写 getter/setter
- 统一返回体使用 `Result<T>`，成功调用 `Result.ok(data)`，失败调用 `Result.fail(msg)`
- 参数校验使用 `@Valid` 注解，异常由 `GlobalExceptionHandler` 统一拦截
- 数据库实体类自动填充字段使用 `gmt_create` / `gmt_modified`
- 逻辑删除字段使用 `deleted`
- 配置文件优先使用 `bootstrap.yml`（项目已引入 `spring-cloud-starter-bootstrap`）

## 新增业务模块步骤

1. 在根目录创建 Maven 模块目录
2. 在根 `pom.xml` 的 `<modules>` 中注册
3. 模块 `pom.xml` 以 `cloud-cli` 为 parent
4. 按需引入 `cloud-cli-common` 下的子模块依赖
5. 配置 `application.yml` / `bootstrap.yml`

## Git 工作流（本地不动，推远程分支发 PR）

**核心原则：本地始终保持在 `master` 分支，绝不执行 `git checkout -b`。**
通过 `git push origin HEAD:refs/heads/<branch>` 将提交推到远程新分支来发 PR。

### 提交流程

1. 在 `master` 上 `git add` + `git commit`
2. 推送到远程新分支：`git push origin HEAD:refs/heads/<type>/<desc>`
3. `git reset HEAD~1` —— 撤销本地 commit，改动保留在工作区
4. 创建 PR：`gh pr create --head <branch> --base master --title "..." --body "..."`

### 分支命名

- 新功能：`feature/<描述>`
- Bug 修复：`fix/<描述>`
- 文档：`docs/<描述>`
- 示例：`feature/swagger-global-auth`、`fix/npe-in-handler`

### PR 合并后

```bash
git push origin --delete <branch>   # 删除远程分支
```