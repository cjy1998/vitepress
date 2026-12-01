+++
title = "Nacos：从服务发现到配置治理"
date = 2026-12-01
original = false
copyright = false
hiddenInHomeList = false
tags = ["后端", "Java", "Spring Cloud"]
+++

# Nacos：从服务发现到配置治理

> Nacos 在微服务里有两个核心身份：**注册中心**和**配置中心**。前者解决「服务在哪」，后者解决「配置怎么统一管理和动态生效」。本文把服务注册发现、配置共享、配置热更新和网关动态路由串在一起。

## 一、为什么需要 Nacos

微服务拆分后，原来一个应用里的调用变成了多个服务之间的远程调用，原来的本地配置也变成几十份服务配置。Nacos 主要解决两类问题。

### 1. 服务发现：服务在哪

假设订单服务要调用商品服务：

```text
商品服务启动 → 注册到 Nacos：「我叫 item-service，地址是 192.168.1.10:8081」
订单服务调用 → 问 Nacos：「item-service 有哪些实例？」
Nacos        → 返回实例列表
商品服务下线 → Nacos 通过心跳感知并剔除实例
```

它的价值是：调用方不需要写死 IP 和端口，也不用关心目标服务部署了几份、IP 有没有变化。业务代码里只认服务名。

### 2. 配置治理：配置怎么改

服务数量多了之后，会遇到两个典型痛点：

- 重复配置多：JDBC、MyBatisPlus、日志、Swagger、OpenFeign 等配置在每个服务里重复一份，维护成本高。
- 改配置要重启：限购数量、开关、阈值等业务参数写死在本地，改一次就得重新发布服务。

Nacos 配置中心把配置集中管理，启动时统一下发，变更时推送到服务。

### 3. 和周边组件的边界

```text
Nacos          → 服务名对应哪些实例，配置放在哪里
LoadBalancer   → 从实例列表里选一个
OpenFeign      → 把 Java 方法调用翻译成 HTTP 请求
feign-okhttp   → 用带连接池的 OkHttp 真正发出请求
Gateway        → 外部请求统一入口，按服务名转发
```

Nacos 只负责「服务名 → 实例列表」和配置下发，不负责真正发请求，也不负责从多个实例里选一个。服务发现拿到列表后，实例选择交给 LoadBalancer。

## 二、服务注册与发现

### 1. Nacos 安装与端口

学习阶段用 Docker 单机模式启动即可：

```bash
docker run --name nacos-standalone \
  -e MODE=standalone \
  -p 8080:8080 \
  -p 8848:8848 \
  -p 9848:9848 \
  -d nacos/nacos-server:latest
```

三个端口的含义：

| 端口 | 用途 |
| ---- | ---- |
| `8080` | Nacos 3.x 的 Web 控制台 |
| `8848` | HTTP / OpenAPI 主端口 |
| `9848` | 客户端 gRPC 通信端口，等于 `8848 + 1000` |

Spring Boot 侧只需要配置一个地址：

```yaml
spring:
  cloud:
    nacos:
      server-addr: 127.0.0.1:8848
```

### 2. 服务注册流程

服务注册就是服务启动时把自己的地址写进 Nacos。基本步骤：

1. 引入 `spring-cloud-starter-alibaba-nacos-discovery`；
2. 配置 `spring.application.name`，例如 `item-service`；
3. 配置 `spring.cloud.nacos.server-addr`；
4. 启动服务；
5. 服务自动注册到 Nacos，并定时发送心跳。

这套 Spring Cloud 版本里，一般不需要手写 `@EnableDiscoveryClient`，自动配置就能完成注册。

服务表里的关键信息大致是：

```text
serviceName: item-service
ip: 192.168.1.10
port: 8081
clusterName: DEFAULT
weight: 1.0
healthy: true
metadata: {}
```

业务侧不关心这些字段，Nacos 控制台和客户端会自动维护。

### 3. 服务发现流程

服务发现是按服务名取实例列表：

1. 调用方引入 `nacos-discovery`；
2. 通过服务名向 Nacos 查询实例列表；
3. 结果会在客户端缓存并更新；
4. 调用方拿到实例后，再交给负载均衡器选择其中一个；
5. 发起真正的 HTTP 调用。

一句话概括：**注册是把自己的地址写进 Nacos，发现是按服务名把别人的地址取出来。**

### 4. 心跳、健康检查与实例剔除

Nacos 通过心跳判断实例是否还活着：

- 临时实例默认由客户端定时上报心跳；
- 超过一定时间没收到心跳，实例会被标记为不健康并剔除；
- 服务恢复后重新注册，实例再次进入可用列表；
- 客户端会缓存实例列表，Nacos 短暂不可用时，已缓存的服务仍能继续调用一段时间。

这也是为什么「注册中心挂了」不等于「所有服务立刻不能调用」。但新服务注册、实例变更、配置变更会受到影响。

### 5. 临时实例与永久实例

| 类型 | 默认 | 保活方式 | 适合场景 |
| ---- | ---- | ---- | ---- |
| 临时实例 | 是 | 客户端心跳 | 普通微服务实例，重启频繁 |
| 永久实例 | 否 | Nacos 服务端主动探测 | 数据库、中间件等长期存在的节点 |

业务微服务一般用临时实例。实例进程退出后，Nacos 自动摘除，不需要手工删除。

### 6. 优雅下线

直接 kill 服务进程时，Nacos 需要等心跳超时才会摘除实例。这段时间内，调用方仍可能把请求发到已经下线的实例。

生产中常见做法：

1. 先从注册中心摘除实例，或把权重置为 0；
2. 等待调用方刷新实例列表；
3. 再停止服务进程。

Kubernetes 里通常配合 `preStop`、readinessProbe 和优雅停机一起处理。

## 三、Nacos 的核心模型

### 1. Namespace、Group、DataId、Service、Cluster

| 概念 | 作用 | 常见用法 |
| ---- | ---- | ---- |
| Namespace | 环境或租户级隔离 | `dev`、`test`、`prod` |
| Group | 同一 Namespace 下的分组 | `DEFAULT_GROUP` |
| Service | 服务名 | `item-service`、`cart-service` |
| Cluster | 同一服务下的集群 | 同城、同机房、灰度集群 |
| DataId | 配置唯一标识 | `cart-service-dev.yaml` |
| Metadata | 实例自定义元数据 | 版本、灰度标记 |

环境隔离优先用 Namespace，不要用服务名后缀硬编码环境，例如 `item-service-dev`、`item-service-prod`，否则调用方也要跟着改服务名。

### 2. AP 与 CP

Nacos 同时支持 AP 和 CP，但不同能力侧重点不同：

- 服务发现偏 **AP**：instance 列表短暂不一致，比整个服务发现不可用要好。客户端有缓存，实例变化最终一致即可。
- 配置管理偏 **CP**：配置变更需要可靠地同步到多数节点，避免不同实例读到不同配置。

常见实现：

- 临时实例和服务发现走 Distro 协议，偏 AP；
- 永久实例和配置信息走 Raft 协议，偏 CP。

面试时不要只回答「Nacos 是 AP」或「Nacos 是 CP」，要分清服务发现和配置管理的场景。

### 3. 权重、元数据与灰度

Nacos 实例可以配置权重，LoadBalancer 可以按权重分配流量。例如：

```text
item-service  v1   weight=9
item-service  v2   weight=1
```

这样可以把 10% 流量导到新版本，做灰度验证。元数据也可以放版本号，网关或调用方根据元数据做更细的路由。

## 四、配置共享

### 1. 公共配置抽到 Nacos

多个服务都需要 JDBC、日志、Swagger、OpenFeign 等配置，可以把它们抽成共享配置：

```text
shared-jdbc.yaml
shared-log.yaml
shared-swagger.yaml
shared-openfeign.yaml
```

这样新增一个服务时，只需要引用共享 dataId，不需要复制一整套 YAML。

### 2. 引入依赖

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>
```

`spring-cloud-starter-bootstrap` 用于让 Spring Boot 读取 `bootstrap.yaml`。

### 3. bootstrap.yaml 的作用

Spring Cloud 应用启动顺序大致是：

```text
加载 bootstrap.yaml
        │
        ▼
初始化 Spring Cloud 上下文
        │
        ▼
从 Nacos 拉取配置
        │
        ▼
合并到 application 配置
        │
        ▼
初始化 Spring Boot 上下文
```

示例：

```yaml
spring:
  application:
    name: cart-service
  profiles:
    active: dev
  cloud:
    nacos:
      server-addr: 127.0.0.1:8848
      config:
        file-extension: yaml
        shared-configs:
          - dataId: shared-jdbc.yaml
          - dataId: shared-log.yaml
          - dataId: shared-swagger.yaml
```

关键点：`bootstrap.yaml` 比 `application.yml` 更早加载。配置必须先从 Nacos 拿到，再初始化应用上下文，否则很多启动期参数来不及生效。

### 4. dataId 命名规则

服务专属配置一般命名为：

```text
[服务名]-[spring.profile.active].[后缀名]
```

例如：

```text
cart-service-dev.yaml
cart-service-prod.yaml
cart-service.yaml
```

含义：

- `cart-service`：服务名，对应 `spring.application.name`；
- `dev`：环境，对应 `spring.profiles.active`；
- `yaml`：后缀，对应 `spring.cloud.nacos.config.file-extension`。

### 5. shared-configs 与 extension-configs

| 类型 | 用途 | 特点 |
| ---- | ---- | ---- |
| `shared-configs` | 多个服务共享的公共配置 | 更偏向「大家都一样」 |
| `extension-configs` | 额外扩展配置 | 更偏向「某个服务额外引用」 |

两者都可以配多个 dataId。实际项目里，公共配置放 `shared-configs`，某个服务独有的跨文件配置放 `extension-configs`。

### 6. 配置优先级

同名配置发生冲突时，通常优先级从高到低是：

```text
bootstrap.yaml / application.yml 本地配置
> 服务专属配置 cart-service-dev.yaml
> extension-configs
> shared-configs
```

具体优先级还受 Spring Cloud 版本和配置项影响，但实践原则不变：**越靠近当前服务的配置，优先级越高**。公共配置写默认值，服务专属配置覆盖差异值。

## 五、配置热更新

### 1. @ConfigurationProperties 自动刷新

推荐把一组业务配置封装成配置类：

```yaml
hm:
  cart:
    max-items: 100
```

```java
@Component
@Data
@ConfigurationProperties(prefix = "hm.cart")
public class CartProperties {
    private Integer maxItems;
}
```

业务代码直接使用：

```java
private final CartProperties cartProperties;

public void addItem() {
    int max = cartProperties.getMaxItems();
}
```

当 Nacos 中 `hm.cart.max-items` 改变时，Nacos 会推送变更，`CartProperties` 里的值会刷新，无需重启服务。

### 2. @Value 与 @RefreshScope

如果只注入单个属性：

```java
@Value("${hm.cart.max-items}")
private Integer maxItems;
```

通常需要配合 `@RefreshScope` 才能让 Bean 在配置刷新后重建：

```java
@RefreshScope
@Component
public class CartService {
    @Value("${hm.cart.max-items}")
    private Integer maxItems;
}
```

实际项目中更推荐 `@ConfigurationProperties`：类型安全、成组管理、刷新逻辑更清晰。

### 3. 长轮询机制

Nacos 客户端通过长轮询感知配置变化：

```text
客户端向 Nacos 发起配置查询
        │
        ▼
如果配置没变，请求挂起一段时间
        │
        ▼
配置变更或超时后返回
        │
        ▼
客户端对比 md5，发现变化后拉取新配置
        │
        ▼
刷新 Spring 环境中的配置值
```

这比客户端每秒轮询更高效，也比单纯依赖服务端推送更适合网络不稳的场景。

### 4. 哪些配置适合热更新

适合：

- 限购数量、最大重试次数等阈值；
- 功能开关、灰度开关；
- 超时时间、降级开关；
- 文案、规则参数。

不适合：

- 服务端口；
- 数据库连接地址；
- 连接池大小；
- 启动时初始化的 Bean 参数。

这类配置改动后仍然需要重启，否则会出现「配置变了，但应用没按新配置重建」的问题。

### 5. 配置版本、回滚与加密

生产环境还要注意：

- **版本记录**：Nacos 保留配置历史，出错时可以快速回滚；
- **灰度发布**：先给部分实例新配置，验证后再全量；
- **权限控制**：不同环境、不同业务的配置权限隔离；
- **敏感信息加密**：数据库密码、密钥等不要明文放配置中心，可配合加密插件或外部密钥管理。

## 六、动态路由

动态路由是配置管理在网关上的应用，解决的是：**网关路由规则变更后不用重启网关**。

### 1. 为什么路由不能自动热更新

网关路由不是普通的业务配置属性，它由 `CompositeRouteDefinitionLocator` 负责加载。把 YAML 放进 Nacos 后，Nacos 能刷新 Spring 配置，但不会自动重建网关路由表。

所以要自己实现两件事：

1. 监听 Nacos 中路由配置变化；
2. 配置变化时更新网关路由表。

### 2. Nacos 中存 JSON

```json
[
  {
    "id": "item",
    "predicates": [
      {
        "name": "Path",
        "args": {
          "_genkey_0": "/items/**",
          "_genkey_1": "/search/**"
        }
      }
    ],
    "filters": [],
    "uri": "lb://item-service"
  }
]
```

等价于：

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: item
          uri: lb://item-service
          predicates:
            - Path=/items/**,/search/**
```

其中 `_genkey_0`、`_genkey_1` 是 Spring 解析可变参数时使用的 key，不按这个格式写，反序列化后可能拿不到参数。

### 3. 监听配置变更

使用 `NacosConfigManager` 注册监听器：

```java
public void initRouteConfigListener() throws NacosException {
    String configInfo = nacosConfigManager
            .getConfigService()
            .getConfigAndSignListener(dataId, group, 5000, new Listener() {
                @Override
                public Executor getExecutor() {
                    return null;
                }

                @Override
                public void receiveConfigInfo(String configInfo) {
                    // 配置变更，重新解析并更新路由
                }
            });

    // 首次启动时，主动加载一次配置
    refreshRoutes(configInfo);
}
```

注意：监听器主要接收后续变更。应用启动时必须主动拉取一次配置，否则第一次启动没有路由。

### 4. 更新路由表

Spring Cloud Gateway 提供 `RouteDefinitionWriter`：

```java
private final RouteDefinitionWriter routeDefinitionWriter;

public Mono<Void> updateRoute(RouteDefinition routeDefinition) {
    return routeDefinitionWriter.save(Mono.just(routeDefinition));
}

public Mono<Void> deleteRoute(String routeId) {
    return routeDefinitionWriter.delete(Mono.just(routeId));
}
```

流程：

```text
Nacos 配置变更
        │
        ▼
Listener.receiveConfigInfo(configInfo)
        │
        ▼
解析 JSON → List<RouteDefinition>
        │
        ▼
删除旧路由，或按 id 覆盖
        │
        ▼
RouteDefinitionWriter.save(...)
        │
        ▼
网关路由表刷新
```

### 5. 动态路由的坑

- **路由 id 冲突**：`save()` 遇到相同 id 会覆盖旧路由，设计时要明确是新增、修改还是删除。
- **全量覆盖 vs 增量更新**：全量覆盖简单，但要先删除旧路由；增量更新复杂，但更好控制影响范围。
- **多网关实例一致性**：所有网关实例都要监听同一份配置，否则实例之间路由不一致。
- **错误配置校验**：JSON 格式错误、服务名写错、Path 冲突都可能把路由刷坏，更新前要校验。
- **回滚能力**：路由变更最好保留历史版本，出错时能快速切回。

## 七、部署与高可用

### 1. 单机模式与集群模式

单机模式适合学习和本地开发：

```text
Nacos standalone + 内嵌数据库
```

生产环境应使用集群：

```text
3 个 Nacos 节点 + MySQL 持久化 + 前置负载均衡
```

至少 3 节点，是为了满足 Raft 选主的多数派要求。

### 2. 环境隔离

推荐用 Namespace 隔离环境：

```text
namespace: dev
namespace: test
namespace: prod
```

同一服务在不同Namespace下可以使用相同服务名和 dataId，调用方切换 namespace 即可，不需要改代码。

### 3. 权限与配置安全

- 控制台开启鉴权，避免任何人都能改配置；
- 配置中心最小权限原则，生产配置单独授权；
- 数据库密码、密钥等敏感信息不要明文存储；
- 配置变更保留历史，方便审计和回滚。

### 4. 客户端缓存的影响

Nacos 客户端会缓存服务列表和配置：

- 优点：Nacos 短暂不可用时，已有服务仍能调用；
- 缺点：实例上下线、配置变更会有秒级延迟；
- 排查问题时，不要只看服务端，也要看客户端缓存是否刷新。

## 八、面试高频

| 问题 | 回答要点 |
| ---- | ---- |
| Nacos 是 AP 还是 CP？ | 服务发现偏 AP，配置管理偏 CP；不要笼统回答一种 |
| 服务注册与发现流程？ | 启动注册、按服务名拉取、客户端缓存、负载选实例、心跳保活 |
| Nacos 挂了服务还能调用吗？ | 已缓存实例通常还能调用一段时间，但新注册和变更受影响 |
| 临时实例和永久实例区别？ | 临时实例默认，靠心跳；永久实例靠服务端探测 |
| 为什么需要 bootstrap.yaml？ | 它在 application 之前加载，用于先拉取 Nacos 配置 |
| dataId 怎么命名？ | 服务名-环境.后缀，例如 `cart-service-dev.yaml` |
| 配置热更新原理？ | 客户端长轮询 + md5 对比 + 拉取新配置 + 刷新 Bean |
| `@ConfigurationProperties` 和 `@Value` 刷新区别？ | 前者成组绑定、类型安全、自动刷新更友好；后者常配合 `@RefreshScope` |
| shared-configs 和 extension-configs 区别？ | 公共配置 vs 额外扩展配置 |
| 动态路由为什么不能直接把 YAML 放 Nacos？ | 网关路由表不会随普通配置自动重建，需要监听 + `RouteDefinitionWriter` |
| Namespace / Group / DataId 怎么隔离？ | Namespace 环境级，Group 分组级，DataId 配置唯一标识 |

## 九、最小记忆版

```text
Nacos = 注册中心 + 配置中心

注册：服务启动写自己的地址到 Nacos
发现：调用方按服务名取实例列表，客户端缓存，负载选一个

配置：
  shared-configs 抽公共配置
  dataId 按服务名 + profile 放专属配置
  bootstrap.yaml 先拉配置再启动
  @ConfigurationProperties 热更新
  长轮询感知变更

动态路由：
  Nacos 存 JSON → 监听变更 → RouteDefinitionWriter 刷路由表

面试：
  Discovery 偏 AP，Config 偏 CP
  临时实例默认，靠心跳保活
  Nacos 挂了，客户端缓存仍可支撑一段时间
```
