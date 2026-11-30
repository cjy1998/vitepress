+++
aliases = ["/posts/server-java-springcloud-gateway/"]
title = "Spring Cloud Gateway 网关总结"
date = 2026-11-30
original = false
copyright = false
hiddenInHomeList = false
tags = ["后端", "Java", "Spring Cloud"]
+++

# Spring Cloud Gateway 网关总结

> 以 `hmall` 项目为例，串清楚网关的路由、过滤器、登录校验和用户信息传递。配置管理和动态路由另文整理，本文不展开。

## 一、为什么需要网关

黑马商城从单体 `hm-service` 拆成 5 个微服务后，前端和后端各暴露出一组问题。

### 1. 入口分散，地址难维护

拆分前所有接口都在 `http://localhost:8080` 下；拆分后每个服务有自己的端口：

```text
user-service   8083
item-service   8081
cart-service   8082
trade-service  ...
pay-service    ...
```

前端要按业务去记不同地址，联调、部署、扩容时都要改配置。

### 2. 前端接不了注册中心

微服务把实例注册到 Nacos，调用方通过服务名拉取实例列表。但浏览器不能、也不应该直接访问 Nacos：

- 前端拿不到服务实例的实时上下线状态；
- 即使拿到，也要自己实现负载均衡；
- Nacos 地址、网络拓扑会暴露给外部。

### 3. 登录校验重复，用户信息难传递

单体时代一次登录校验、一次 `ThreadLocal` 就能让所有业务拿到当前用户。拆开后变成三个问题：

1. 每个微服务都要重复写 JWT 解析和用户上下文？
2. 网关校验完，怎么把用户告诉下游服务？
3. `trade-service` 调 `cart-service`、`item-service` 时，用户信息怎么继续传下去？

### 4. 网关的职责

网关就是所有外部请求的统一关口：

```text
浏览器 / App
      │
      ▼
┌──────────────────────────────┐
│          网关 8080            │
│  路由 / 负载均衡 / 身份校验    │
└──────────────┬───────────────┘
               │
      ┌────────┼────────┬────────┬────────┐
      ▼        ▼        ▼        ▼        ▼
   user     item     cart     trade     pay
 service   service  service  service  service
```

### 5. 选型：Spring Cloud Gateway

Spring Cloud 里有两种网关实现：

| 对比 | Spring Cloud Gateway | Netflix Zuul |
| ---- | ---- | ---- |
| 来源 | Spring 官方 | Netflix |
| 编程模型 | WebFlux 响应式、非阻塞 | Servlet 阻塞式 |
| 性能 | 无需调优即可获得较好性能 | 需要调优 |
| 现状 | 当前主流 | 老项目里常见，Netflix 套件已陆续淘汰 |

`hmall` 使用 Spring Cloud `2021.0.3` + Spring Cloud Alibaba `2021.0.4.0`（版本统一在父 `pom.xml` 管理）。网关模块 `hm-gateway` 的完整 `pom.xml` 如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.heima</groupId>
        <artifactId>hmall</artifactId>
        <version>1.0.0</version>
    </parent>

    <artifactId>hm-gateway</artifactId>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
    <dependencies>
        <!--common-->
        <dependency>
            <groupId>com.heima</groupId>
            <artifactId>hm-common</artifactId>
            <version>1.0.0</version>
        </dependency>
        <!--网关-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-gateway</artifactId>
        </dependency>
        <!--nacos discovery-->
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
        </dependency>
        <!--负载均衡-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-loadbalancer</artifactId>
        </dependency>
        <!--加密-->
        <dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-crypto</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-rsa</artifactId>
            <version>1.0.9.RELEASE</version>
        </dependency>
    </dependencies>
    <build>
        <finalName>${project.artifactId}</finalName>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

> 一个容易忽略的点：Gateway 跑在 Netty + WebFlux 上，不是 Spring MVC。网关里不能用 `ThreadLocal` 透传用户，也不能注册 `HandlerInterceptor`，公共模块里带 MVC 的配置必须做条件装配，示例代码见「四、3. 用户信息下传链路」中的 `MvcConfig`。

## 二、请求处理模型

这一层决定后面所有代码该怎么写。

### 1. 三个核心概念

| 概念 | 作用 | 对应类型 |
| ---- | ---- | ---- |
| Route 路由 | 一条转发规则 | `RouteDefinition` |
| Predicate 断言 | 判断请求是否匹配这条路由 | `RoutePredicateFactory` |
| Filter 过滤器 | 在转发前后修改请求、响应或拦截 | `GatewayFilter` / `GlobalFilter` |

### 2. 一次请求的完整链路

```text
客户端请求
   │
   ▼
RoutePredicateHandlerMapping
   │  根据 Predicate 找到匹配的 Route，存入 exchange
   ▼
FilteringWebHandler
   │  把 GlobalFilter + 路由上的 GatewayFilter 合成一条过滤器链
   ▼
Filter pre（按 order 从小到大，正序执行）
   │  任一过滤器不放行 → 直接响应，后续不再执行
   ▼
NettyRoutingFilter
   │  通过 LoadBalancer 从 Nacos 选实例，发 HTTP 请求
   ▼
Filter post（按 order 从大到小，倒序执行）
   │
   ▼
返回客户端
```

`NettyRoutingFilter` 负责真正把请求发给微服务，并把响应写回上下文；它的 order 是 `Ordered.LOWEST_PRECEDENCE`，所以业务过滤器都排在它前面。

### 3. 两种过滤器

| 类型 | 作用范围 | 生效方式 |
| ---- | ---- | ---- |
| `GatewayFilter` | 指定路由 | 要配在 `routes.filters` 或 `default-filters` 下才生效 |
| `GlobalFilter` | 所有路由 | 注册成 Bean 后自动生效 |

两者的过滤方法签名完全一样：

```java
Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain);
```

- `ServerWebExchange`：请求上下文，整条过滤器链共享，里面有 request、response 和 attributes；
- `GatewayFilterChain`：调用 `chain.filter(exchange)` 才会进入下一个过滤器；
- `Mono<Void>`：响应式返回，不能用同步思维写阻塞代码。

执行顺序由 `Ordered#getOrder()` 决定，**值越小越先执行 pre，也越后执行 post**。

### 4. 自定义 GlobalFilter

实现 `GlobalFilter` 并交给 Spring 管理即可，`getOrder()` 控制顺序：

```java
@Component
public class MyGlobalFilter implements GlobalFilter, Ordered {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        // pre：转发前
        return chain.filter(exchange)
                .then(Mono.fromRunnable(() -> {
                    // post：微服务返回后
                }));
    }

    @Override
    public int getOrder() {
        return 0;
    }
}
```

### 5. 自定义 GatewayFilter

自定义 `GatewayFilter` 不是直接实现接口，而是继承 `AbstractGatewayFilterFactory<Config>`，类名必须以 `GatewayFilterFactory` 结尾。配置里用去掉后缀的名字引用：

```java
@Component
public class PrintAnyGatewayFilterFactory
        extends AbstractGatewayFilterFactory<PrintAnyGatewayFilterFactory.Config> {

    public PrintAnyGatewayFilterFactory() {
        super(Config.class);
    }

    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) -> {
            // pre 逻辑，config.a / config.b / config.c 来自 YAML
            return chain.filter(exchange);
        };
    }

    @Override
    public List<String> shortcutFieldOrder() {
        return List.of("a", "b", "c");
    }

    @Data
    public static class Config {
        private String a;
        private String b;
        private String c;
    }
}
```

```yaml
spring:
  cloud:
    gateway:
      default-filters:
        - PrintAny=1,2,3
```

`shortcutFieldOrder()` 的顺序决定 YAML 里逗号分隔的参数怎么映射到 `Config` 字段；`default-filters` 会对所有路由生效。

### 6. 内置 Predicate 速查

Spring 提供了 12 种基本断言工厂：

| 名称 | 说明 | 示例 |
| ---- | ---- | ---- |
| `After` | 某个时间点之后 | `After=2037-01-20T17:42:47.789-07:00[America/Denver]` |
| `Before` | 某个时间点之前 | `Before=2031-04-13T15:14:47.433+08:00[Asia/Shanghai]` |
| `Between` | 两个时间点之间 | `Between=时间点1, 时间点2` |
| `Cookie` | 请求含指定 Cookie | `Cookie=chocolate, ch.p` |
| `Header` | 请求含指定头 | `Header=X-Request-Id, \d+` |
| `Host` | 访问指定域名 | `Host=**.somehost.org,**.anotherhost.org` |
| `Method` | 指定请求方法 | `Method=GET,POST` |
| `Path` | 路径匹配 | `Path=/red/{segment},/blue/**` |
| `Query` | 含指定参数 | `Query=name` 或 `Query=name, Jack` |
| `RemoteAddr` | 来源 IP 范围 | `RemoteAddr=192.168.1.1/24` |
| `Weight` | 按权重分流 | `Weight=group1, 2` |
| `XForwardedRemoteAddr` | 基于 `X-Forwarded-For` 判断 | `XForwardedRemoteAddr=192.168.1.1/24` |

### 7. 内置 Filter 速查

常用路由过滤器：

| 名称 | 说明 | 示例 |
| ---- | ---- | ---- |
| `AddRequestHeader` | 给请求加头 | `AddRequestHeader=headerName,headerValue` |
| `RemoveRequestHeader` | 移除请求头 | `RemoveRequestHeader=headerName` |
| `AddResponseHeader` | 给响应加头 | `AddResponseHeader=headerName,headerValue` |
| `RemoveResponseHeader` | 移除响应头 | `RemoveResponseHeader=headerName` |
| `RewritePath` | 重写路径 | `RewritePath=/red/?(?<segment>.*), /$\{segment}` |
| `StripPrefix` | 去掉前 N 段路径 | `StripPrefix=1`：`/a/b` → `/b` |

## 三、网关路由：从零配置到能用

### 1. 四步搭建

1. 创建 `hm-gateway` 模块；
2. 引入 `spring-cloud-starter-gateway`、Nacos discovery、LoadBalancer；
3. 写启动类 `GateWayApplication`；
4. 在 `application.yml` 配置路由规则。

### 2. RouteDefinition 的四个属性

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: item                    # 路由唯一标识
          uri: lb://item-service      # 目标地址，lb 表示走负载均衡
          predicates:                 # 匹配条件
            - Path=/items/**,/search/**
          filters: []                 # 该路由专属过滤器
```

- `id`：自定义，唯一即可；
- `uri`：`lb://服务名` 里的服务名必须和 Nacos 注册名一致；
- `predicates`：全部满足才命中；
- `filters`：只对该路由生效，和 `default-filters` 区分开。

### 3. `lb://` 背后发生了什么

```text
GET http://127.0.0.1:8080/items/list
        │
        ▼
网关按 Path=/items/** 命中 item 路由
        │
        ▼
LoadBalancer 向 Nacos 拉取 item-service 实例列表
        │
        ▼
按负载均衡策略选一个实例，例如 127.0.0.1:8083
        │
        ▼
转发：GET http://127.0.0.1:8083/items/list
```

所以网关自己不保存实例地址，服务扩容、重启、换 IP 都不用改网关配置。

### 4. hmall 当前路由表

`hm-gateway/src/main/resources/application.yml` 中配置了 5 条路由：

| id | 路径 | 目标服务 |
| ---- | ---- | ---- |
| `cart` | `/carts/**` | `lb://cart-service` |
| `item` | `/items/**`、`/search/**` | `lb://item-service` |
| `user` | `/users/**` | `lb://user-service` |
| `trade` | `/orders/**` | `lb://trade-service` |
| `pay` | `/pay-orders/**` | `lb://pay-service` |

对应前端只需要记住 `http://localhost:8080` 一个入口。

### 5. 路由配置常见坑

- **多路由命中**：`Path` 按配置顺序匹配，越具体的规则应放前面；`/search/**` 被 `item` 路由吃掉，就不要再给别的路由配同样的路径。
- **404 与 503**：没匹配到路由是 404；命中了 `lb://` 但 Nacos 里没有 healthy 实例是 503。
- **服务名大小写**：`uri` 里的服务名要和 `spring.application.name` 完全一致。
- **StripPrefix**：网关默认不会去掉前缀。前端请求 `/items/list`，下游 Controller 也要能接 `/items/list`；如果下游只有 `/list`，才需要配 `StripPrefix=1`。
- **跨域**：浏览器统一走网关后，CORS 应在网关层统一处理，避免每个服务各配一份。

## 四、网关鉴权：统一登录校验

这是整套方案里最核心的一段：网关统一验 token，下游只认网关传下来的用户 ID。

### 1. 思路演进

```text
单体：LoginInterceptor 解析 JWT → UserContext → 所有业务共享

拆分后（未加网关校验）：每个服务都要复制一套 JWT + 拦截器

目标：网关统一校验
  浏览器 ──Authorization: token──▶ 网关
                                  │ 解析、失败直接 401
                                  ▼
                         写 user-info 请求头
                                  ▼
                              微服务
                                  │ UserInfoInterceptor
                                  ▼
                             UserContext
```

### 2. 逐段读 AuthGlobalFilter

本地文件：`hm-gateway/src/main/java/com/hmall/gateway/filter/AuthGlobalFilter.java`，核心逻辑简化后如下：

```java
@Component
@EnableConfigurationProperties(AuthProperties.class)
@RequiredArgsConstructor
public class AuthGlobalFilter implements GlobalFilter, Ordered {

    private final AuthProperties authProperties;
    private final JwtTool jwtTool;
    private final AntPathMatcher pathMatcher = new AntPathMatcher();

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        ServerHttpRequest request = exchange.getRequest();
        String path = request.getPath().toString();
        if (isExclude(path)) {
            return chain.filter(exchange);          // 白名单直接放行
        }
        String token = request.getHeaders().getFirst("Authorization");
        try {
            Long userId = jwtTool.parseToken(token); // 验签 + 取用户 ID
            // 把用户信息写进下游请求头；mutate() 返回新的 exchange
            ServerWebExchange mutated = exchange.mutate()
                    .request(builder -> builder.header("user-info", userId.toString()))
                    .build();
            return chain.filter(mutated);
        } catch (Exception e) {
            ServerHttpResponse response = exchange.getResponse();
            response.setStatusCode(HttpStatus.UNAUTHORIZED);
            return response.setComplete();           // 不再进入过滤器链
        }
    }

    @Override
    public int getOrder() {
        return 0;
    }
}
```

要点：

- 它是 `GlobalFilter`，对所有路由自动生效；
- 白名单由 `hm.auth.excludePaths` + `AntPathMatcher` 判断；
- 校验失败直接返回 `401`，不调用 `chain.filter()`，请求不会到微服务；
- `getOrder()` 返回 0，保证它排在真正转发的 `NettyRoutingFilter` 之前。

当前白名单：

```yaml
hm:
  auth:
    excludePaths:
      - /search/**
      - /users/login
      - /items/**
      - /hi
```

即商品浏览、搜索、登录、探活接口免登录，购物车、订单、支付、用户地址等接口必须带 token。

### 3. 用户信息下传链路

网关把 `user-info` 写进请求头后，下游需要把字符串还原成 `Long` 并放进线程上下文。这几段都在 `hm-common`，各微服务引入依赖即可生效：

```java
// UserInfoInterceptor
public boolean preHandle(HttpServletRequest request, ...) {
    String userId = request.getHeader("user-info");
    if (StrUtil.isNotBlank(userId)) {
        UserContext.setUser(Long.parseLong(userId));
    }
    return true;
}

public void afterCompletion(...) {
    UserContext.removeUser();   // 必须清理，防止线程复用串用户
}
```

```java
// UserContext
private static final ThreadLocal<Long> tl = new ThreadLocal<>();
public static void setUser(Long userId) { tl.set(userId); }
public static Long getUser() { return tl.get(); }
public static void removeUser() { tl.remove(); }
```

业务代码里直接用：

```java
order.setUserId(UserContext.getUser());
payOrder.setBizUserId(UserContext.getUser());
lambdaQuery().eq(Cart::getUserId, UserContext.getUser());
```

`MvcConfig` 负责注册拦截器，但有一个关键条件注解：

```java
@Configuration
@ConditionalOnClass(WebMvcConfigurer.class)
public class MvcConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new UserInfoInterceptor());
    }
}
```

`hm-gateway` 也依赖了 `hm-common`，但它是 WebFlux 应用，`spring-webmvc` 在 `hm-common` 里是 `provided` 且网关类路径下没有 `WebMvcConfigurer`，因此这个配置不会在网关里加载；否则响应式应用里注册 MVC 拦截器会直接报错。

### 4. 服务间传递用户：OpenFeign

网关只覆盖「浏览器 → 第一个微服务」。下单链路里 `trade-service` 还会通过 OpenFeign 调 `item-service`、`cart-service`、`user-service`，这些内部调用不经过网关，必须自己把用户带过去。

可以在 `hm-api` 的统一 Feign 配置里注册 `RequestInterceptor`，从 `UserContext` 取值写入 `RequestTemplate`：

```java
public class DefaultFeignConfig {

    @Bean
    public Logger.Level feignLogLevel() {
        return Logger.Level.FULL;
    }

    @Bean
    public RequestInterceptor userInfoRequestInterceptor() {
        return template -> {
            Long userId = UserContext.getUser();
            if (userId != null) {
                template.header("user-info", userId.toString());
            }
        };
    }
}
```

然后让服务启动类引用它：

```java
@EnableFeignClients(
        basePackages = "com.hmall.api.client",
        defaultConfiguration = DefaultFeignConfig.class
)
```

完整链路：

```text
浏览器带 JWT
   │
   ▼
网关 AuthGlobalFilter 验签 → 写 user-info
   │
   ▼
trade-service UserInfoInterceptor → UserContext
   │
   ├── 本地业务直接用 UserContext.getUser()
   │
   └── OpenFeign 调用 cart/item/user
          │ RequestInterceptor 读 UserContext，写 user-info
          ▼
       下游服务 UserInfoInterceptor → UserContext
```

## 五、全链路串联与排查

### 1. 一张图

```text
                    ┌──────────────────────────────────────────┐
                    │              浏览器 / App                  │
                    │  统一入口：http://localhost:8080           │
                    └───────────────────┬──────────────────────┘
                                        │ Authorization: <JWT>
                                        ▼
   ┌──────────────────────────────────────────────────────────────────┐
   │ hm-gateway : 8080                                                │
   │  1. RoutePredicateHandlerMapping 匹配 Route                       │
   │  2. AuthGlobalFilter：白名单？ → 验 JWT → 写 user-info             │
   │  3. LoadBalancer 从 Nacos 选实例                                  │
   │  4. NettyRoutingFilter 转发                                       │
   └───────────────────────────┬──────────────────────────────────────┘
                               │ user-info: 1001
               ┌───────────────┼───────────────┬───────────────┐
               ▼               ▼               ▼               ▼
         cart-service    trade-service   user-service    item-service
               │               │               │               │
      UserInfoInterceptor → UserContext（各服务独立 ThreadLocal）
               │               │
               │               └── OpenFeign + RequestInterceptor ──▶ 其他服务
               │                                      user-info 继续透传
               ▼
          业务 getUser()
```

### 2. 故障排查表

| 现象 | 优先检查 |
| ---- | ---- |
| `401` | 是否带 `Authorization`、token 是否过期或被篡改、是否在白名单外 |
| `404` | 路径是否命中任何 `predicates`、`Path` 是否被更靠前的路由截走 |
| `503` | Nacos 里目标服务是否有健康实例、`uri` 服务名是否拼对 |
| 下游 `getUser()` 为 `null` | 网关是否写入 `user-info`、请求头是否被清洗、是否绕过网关直连 |
| Feign 调用后下游没用户 | `DefaultFeignConfig` 是否注册 `RequestInterceptor`、各启动类是否引用 `defaultConfiguration` |
| CORS 报错 | 是否在网关层统一处理，而不是只在某个微服务里配 |

## 六、速记与延伸

### 1. 最小记忆版

```text
为什么：统一入口、屏蔽实例、统一鉴权
是什么：Route + Predicate + Filter，跑在 WebFlux 上
怎么配：lb://服务名 + Path 断言 + Nacos 服务发现
怎么验：GlobalFilter 验 JWT → 写 user-info → 401 拦截
怎么传：UserInfoInterceptor → UserContext → Feign RequestInterceptor
怎么排：pre 正序 / post 倒序 / order 越小越靠前
```

### 2. 高频问题

| 问题 | 回答要点 |
| ---- | ---- |
| 网关解决了什么？ | 多入口、前端无法服务发现、重复鉴权、用户传递 |
| Gateway 和 Zuul 区别？ | WebFlux 非阻塞 vs Servlet 阻塞；Zuul 已淘汰 |
| `GatewayFilter` 和 `GlobalFilter`？ | 路由级需配置 vs 全局自动生效；签名相同 |
| 过滤器执行顺序？ | `getOrder()` 小的先 pre、后 post；pre 全部通过才转发 |
| 用户信息怎么到微服务？ | 网关写头，MVC 拦截器读头进 `ThreadLocal`，用完清理 |
| 服务间调用怎么带用户？ | OpenFeign `RequestInterceptor` 从 `UserContext` 写入请求头 |
| 为什么 `MvcConfig` 要条件装配？ | 网关是 WebFlux，没有 Spring MVC |

### 3. 后续可补的方向

- 配置管理：`bootstrap.yaml`、Nacos 共享配置、`@ConfigurationProperties` 热更新；
- 动态路由：`NacosConfigManager` 监听 + `RouteDefinitionWriter` 刷新路由表；
- 网关治理：Sentinel 限流、熔断降级、统一跨域、traceId 链路追踪、灰度发布；
- 安全增强：token 刷新与注销黑名单、网关只做认证、下游做授权、内部服务网络隔离；
- 部署：网关自身多实例 + 前置 Nginx/LB，避免网关成为单点。

