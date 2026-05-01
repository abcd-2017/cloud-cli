# cloud-cli

## 项目简介

cloud-cli 是一个 **Spring Cloud 微服务脚手架项目**，旨在为分布式项目提供开箱即用的基础环境。通过引入 starter 依赖或注解，即可将功能模块即拉即用，尽可能减少配置文件的编写工作。

### 技术栈

| 技术 | 版本 | 说明 |
|------|------|------|
| Spring Boot | 2.6.3 | 基础框架 |
| Spring Cloud | 2021.0.1 | 微服务治理 |
| Spring Cloud Alibaba | 2021.0.1.0 | 注册中心/配置中心/流量控制 |
| Spring Cloud Gateway | 2021.0.1 | API 网关 |
| Nacos | - | 服务发现与配置管理 |
| Sentinel | - | 流量防护与熔断降级 |
| OpenFeign | - | 声明式服务调用 |
| MyBatis-Plus | 3.5.2 | ORM 框架及代码生成器 |
| Redis / Redisson | 3.17.7 | 缓存与分布式锁 |
| Knife4j (Swagger) | 3.0.3 | API 文档聚合 |
| Hutool | 5.8.9 | Java 工具包 |
| Fastjson2 | 2.0.16 | JSON 序列化 |
| Logstash + Logback | 7.2 | 日志收集 (→ Elasticsearch) |
| Lombok | 1.18.24 | 代码简化 |

### 环境要求

- **JDK 11** 及以上
- **Maven 3.6** 及以上
- **Nacos** 服务端（默认地址 `127.0.0.1:8848`，可在 `bootstrap.yml` 中修改）
- **MySQL** 数据库（使用 MyBatis 模块时需要）
- **Redis** 服务（使用 Redis 模块时需要）
- **ELK**（Elasticsearch + Logstash + Kibana，使用日志收集模块时需要）

---

## 项目架构

```
cloud-cli
├── cloud-cli-common                    —— 工具库及通用代码
│   ├── cloud-common-core               —— 通用核心包（统一返回体、全局异常处理、跨域配置）
│   ├── cloud-common-modules            —— 微服务基础设施（Nacos 注册/配置、Sentinel、OpenFeign）
│   ├── cloud-common-knife4j            —— API 文档生成（Knife4j/Swagger，一键注解启用）
│   ├── cloud-common-mybatis            —— 数据库操作（MyBatis-Plus + 代码生成器）
│   ├── cloud-common-redis              —— 缓存操作（RedisTemplate + Redisson 分布式锁）
│   └── cloud-common-logs               —— 日志收集（Logstash → Elasticsearch）
├── cloud-gateway                       —— API 网关（路由转发 + 文档聚合）
└── pom.xml                             —— 父 POM，统一依赖版本管理
```

---

## 快速开始

### 1. 克隆项目

```bash
git clone <repo-url>
cd cloud-cli
```

### 2. 修改配置

根据实际环境修改各模块的配置文件：

- **Nacos 地址**：`cloud-cli-common/cloud-common-modules/src/main/resources/bootstrap.yml`
- **数据库连接**：`cloud-cli-common/cloud-common-mybatis/src/main/resources/application.yml`
- **Redis 连接**：`cloud-cli-common/cloud-common-redis/src/main/resources/application.yml`
- **Logstash 地址**：`cloud-cli-common/cloud-common-logs/src/main/resources/logback-spring.xml`
- **网关路由**：`cloud-gateway/src/main/resources/application.yml`

### 3. 编译安装

```bash
mvn clean install -DskipTests
```

### 4. 使用脚手架创建业务模块

在你的业务模块 `pom.xml` 中按需引入各 common 包即可。

---

## 模块详解

### 一、cloud-common-core（核心包）

提供项目级通用能力，建议所有业务模块都引入。

```xml
<dependency>
    <groupId>com.cli</groupId>
    <artifactId>cloud-common-core</artifactId>
    <version>${Cloud-cli.version}</version>
</dependency>
```

**包含功能：**

| 类 | 说明 |
|----|------|
| `Result<T>` | 统一 API 返回体，支持 `Result.ok(data)` / `Result.fail(msg)` 链式调用 |
| `GlobalExceptionHandler` | 全局异常拦截，处理 `@Valid` 参数校验失败，返回统一错误格式 |
| `CorsFilter` | 跨域过滤器，自动处理 CORS 请求头 |
| `Constants` | 通用常量（字符集、HTTP 协议、成功/失败状态码、分页参数、登录状态等） |

---

### 二、cloud-common-modules（微服务基础设施）

集成 Nacos 服务发现、OpenFeign 远程调用、Sentinel 流量控制。

```xml
<dependency>
    <groupId>com.cli</groupId>
    <artifactId>cloud-common-modules</artifactId>
    <version>${Cloud-cli.version}</version>
</dependency>
```

**配置方式**（`bootstrap.yml`）：

```yaml
spring:
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
      config:
        server-addr: 127.0.0.1:8848
    sentinel:
      transport:
        dashboard: 192.168.213.250:8080
        port: 8719
```

**自动启用：**
- `@EnableDiscoveryClient` —— 服务注册与发现
- `@EnableFeignClients` —— 声明式服务调用

---

### 三、cloud-common-knife4j（API 文档）

基于 Knife4j + Swagger 的 API 文档方案，与 Gateway 配合实现多模块文档聚合。

```xml
<dependency>
    <groupId>com.cli</groupId>
    <artifactId>cloud-common-knife4j</artifactId>
    <version>${Cloud-cli.version}</version>
</dependency>
```

**使用步骤：**

1. 引入依赖
2. 在 `application.yml` 中配置：
   ```yaml
   spring:
     application:
       name: 模块名
     mvc:
       pathmatch:
         matching-strategy: ant_path_matcher
   ```
3. 在启动类上添加 `@EnableKnife4jApi` 注解
4. 在网关路由中配置对应路由规则（见下文网关章节）

---

### 四、cloud-common-mybatis（数据库操作）

集成 MyBatis-Plus，提供分页插件、逻辑删除、自动填充等能力，附带 **代码生成器**。

```xml
<dependency>
    <groupId>com.cli</groupId>
    <artifactId>cloud-common-mybatis</artifactId>
    <version>${Cloud-cli.version}</version>
</dependency>
```

**配置方式**（`application.yml`）：

```yaml
spring:
  datasource:
    url: jdbc:mysql://host:port/database?serverTimezone=Asia/Shanghai&useUnicode=true&characterEncoding=utf-8&useSSL=false
    username: root
    password: root
    driver-class-name: com.mysql.cj.jdbc.Driver
```

> **注意**：使用 MyBatis 模块前，需将 `MybatisConfig` 中的 `@MapperScan("com.xxxx.mapper")` 改为你项目的实际 mapper 包路径。

#### 代码生成器

修改 `MyBatisGenerator` 类中的配置参数（作者、包名、数据库连接信息、输出目录），运行 `CodeGenerator()` 方法，即可自动为数据库中 **所有表** 生成对应的 Controller、Service、ServiceImpl、Entity、Mapper 及 Mapper XML 文件。

主要特性：
- 自动识别数据库中所有表名
- 生成代码包含 Swagger 注解
- 支持逻辑删除字段（`deleted`）
- 自动填充字段（`gmt_create`、`gmt_modified`）
- 实体属性自动生成 `@TableField` 注解
- 使用 Freemarker 模板引擎

---

### 五、cloud-common-redis（缓存操作）

提供预配置的 `RedisTemplate`（FastJSON2 序列化）以及 Redisson 分布式锁支持。

```xml
<dependency>
    <groupId>com.cli</groupId>
    <artifactId>cloud-common-redis</artifactId>
    <version>${Cloud-cli.version}</version>
</dependency>
```

**配置方式**（`application.yml`）：

```yaml
spring:
  redis:
    host: 192.168.213.250
    port: 6379
    # password: your-password  （如有密码请取消注释）
```

**已提供的能力：**
- `RedisTemplate<Object, Object>` —— Key 使用 String 序列化，Value 使用 FastJSON2 序列化
- `RedissonClient` —— 代码已预留，取消 `RedissonConfig` 中的注释即可启用分布式锁

---

### 六、cloud-common-logs（日志收集）

集成 Logstash，将日志以 JSON 格式输出到 Elasticsearch，配合 Kibana 实现集中式日志检索。

```xml
<dependency>
    <groupId>com.cli</groupId>
    <artifactId>cloud-common-logs</artifactId>
    <version>${Cloud-cli.version}</version>
</dependency>
```

**无需额外配置**，引入依赖即自动生效。默认 Logstash 地址为 `localhost:5044`，可在 `logback-spring.xml` 中修改。

日志格式包含：日志级别、进程 PID、线程名、类名、TraceId（Sleuth 链路追踪）、SpanId 等字段。

> ELK 环境搭建可参考：[搭建 ELK 日志系统](https://blog.csdn.net/qq_57474766/article/details/127311188#4ELKes_868)

---

### 七、cloud-gateway（API 网关）

基于 Spring Cloud Gateway 的网关服务，提供路由转发和统一的 API 文档聚合入口。

**核心功能：**

1. **动态路由** —— 结合 Nacos 实现服务名自动路由（`lb://service-name`）
2. **路径重写** —— 自动剥离请求路径中的服务名前缀
3. **文档聚合** —— 聚合所有微服务的 Knife4j 文档，访问 `http://网关IP:网关端口/doc.html` 即可查看所有模块的 API 文档
4. **自动发现** —— `SwaggerResourceConfig` 通过 `RouteLocator` 动态发现所有已注册的微服务文档

**路由配置示例**（`application.yml`）：

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: cloud-api
          uri: lb://cloud-api
          predicates:
            - Path=/cloud-api/**
          filters:
            - RewritePath=/cloud-api/(?<segment>.*), /$\{segment}
```

> 网关默认端口为 **8888**，启动后访问 `http://localhost:8888/doc.html` 即可查看聚合 API 文档。

---

## 项目依赖关系图

```
cloud-common-core
    ├── cloud-common-modules  (Nacos + Sentinel + OpenFeign)
    └── cloud-common-knife4j  (API 文档)

cloud-common-redis            (Redis + Redisson)
cloud-common-mybatis          (MyBatis-Plus + 代码生成器)
cloud-common-logs             (Logstash → ES)

cloud-gateway
    ├── cloud-common-modules
    └── knife4j-spring-boot-starter
```

---

## 开发建议

1. **新建业务模块**时，按需引入上面的 common 包，无需重复编写基础配置
2. 使用 `cloud-common-mybatis` 的代码生成器前，先确认数据库表结构已定型
3. 网关路由配置中的 `id` 和 `uri` 需要与实际注册到 Nacos 的服务名对应
4. Sentineil 控制台和 Nacos 控制台请确保在开发环境中正常运行
5. 生产环境部署时，Knife4j 文档会自动关闭（通过 `spring.profiles.active=real` 控制）

## License

本项目基于 MIT License 开源。
