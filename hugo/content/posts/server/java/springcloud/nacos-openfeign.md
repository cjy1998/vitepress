+++
aliases = ["/posts/server-java-springcloud-nacos-openfeign/"]
title = "Nacos + OpenFeign 使用总结：从组件到 hmall 实战"
date = "2026-11-24"
original = false
copyright = false
hiddenInHomeList = false
tags = ["后端", "Java", "Spring Cloud"]
+++

# Nacos + OpenFeign 使用总结：从组件到 hmall 实战

> 本文基于 `hmall` 项目当前代码总结。先分别用最短篇幅介绍 Nacos、OpenFeign、LoadBalancer、`feign-okhttp`，再结合项目里新增的 `hm-api` 模块，完整讲清楚 OpenFeign 的使用步骤、最佳实践和日志配置。

## 一、先分开认识这几个组件

### 1. Nacos：服务注册与发现

Nacos 在这里只承担一个职责：**让调用方按服务名找到服务实例**。

```text
服务启动 → 注册到 Nacos：「我叫 item-service，地址是 192.168.1.10:8081」
调用方   → 问 Nacos：「item-service 有哪些实例？」
Nacos    → 返回实例列表
服务下线 → Nacos 通过心跳感知并剔除实例
```

它的价值是：业务代码不需要写死 IP 和端口，也不关心目标服务部署了几份、IP 有没有变化。

#### Nacos 安装与配置

用 Docker 单机模式启动最简单：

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

#### 服务注册流程

1. 引入 `spring-cloud-starter-alibaba-nacos-discovery`
2. 配置 `spring.application.name`
3. 配置 `spring.cloud.nacos.server-addr`
4. 启动服务
5. 自动注册到 Nacos，并定时发送心跳

这套 Spring Cloud 版本里，一般不需要再写 `@EnableDiscoveryClient`，自动配置就能完成注册。

#### 服务发现流程

1. 调用方引入 `nacos-discovery`
2. 通过服务名向 Nacos 查询实例列表
3. 结果会在客户端缓存并更新
4. 调用方拿到实例后，再交给负载均衡器选择其中一个

一句话概括：**注册是把自己的地址写进 Nacos，发现是按服务名把别人的地址取出来。**

### 2. OpenFeign：声明式 HTTP 调用

OpenFeign 解决的是：服务之间「怎么调用」。

它让你写一个 Java 接口：

```java
@FeignClient("item-service")
public interface ItemClient {
    @GetMapping("/items")
    List<ItemDTO> queryItemByIds(@RequestParam("ids") Collection<Long> ids);
}
```

然后业务代码像调用本地方法一样调用：

```java
List<ItemDTO> items = itemClient.queryItemByIds(itemIds);
```

实际执行时，OpenFeign 会生成代理对象，把方法调用翻译成一次 HTTP 请求：

```text
Java 方法调用
  → 解析注解，构造请求路径和参数
  → 通过服务名找到目标实例
  → 发送 HTTP 请求
  → 把响应 JSON 反序列化成方法返回值
```

它本质上还是 HTTP，不是 RPC，也不是本地方法。

### 3. LoadBalancer：从多个实例里选一个

Nacos 可能返回多个 `item-service` 实例：

```text
item-service
├── 192.168.1.10:8081
├── 192.168.1.11:8081
└── 192.168.1.12:8081
```

Spring Cloud LoadBalancer 负责从列表里选一个实例，默认策略是轮询。

在当前这套版本里，Ribbon 已经移除，OpenFeign 要基于服务名调用，必须显式引入：

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>
```

### 4. `feign-okhttp`：替换底层 HTTP 客户端

`feign-okhttp` 不是一个新的远程调用框架，它只是把 OpenFeign 底层默认的 HTTP 客户端换成 OkHttp。

开启方式：

```yaml
feign:
  okhttp:
    enabled: true
```

同时引入依赖：

```xml
<dependency>
    <groupId>io.github.openfeign</groupId>
    <artifactId>feign-okhttp</artifactId>
</dependency>
```

#### 连接池讲清楚

Spring Cloud OpenFeign 在开启 OkHttp 后，会自动配置一个 `okhttp3.ConnectionPool`，并由 `FeignHttpClientProperties` 提供参数。本项目使用 Spring Cloud `2021.0.3`，对应的 `spring-cloud-openfeign-core` 是 `3.1.3`，默认值为：

| 配置项 | 默认值 | 含义 |
| ---- | ---- | ---- |
| `feign.httpclient.max-connections` | `200` | 连接池最大空闲连接数上限 |
| `feign.httpclient.time-to-live` | `900` | 空闲连接的存活时间 |
| `feign.httpclient.time-to-live-unit` | `SECONDS` | 即 900 秒 / 15 分钟 |
| `feign.httpclient.connection-timeout` | `2000` ms | 建立连接超时时间 |
| `feign.httpclient.ok-http.read-timeout` | `60s` | 读取响应超时时间 |

也就是说，即使项目自己没有写一行连接池配置，开启 `feign.okhttp.enabled=true` 后，Feign 使用的也不是「每次调用都新建连接」：OkHttp 的 `ConnectionPool` 会复用空闲连接，默认最多保留 200 个空闲连接，空闲 15 分钟后清理。

自动配置大致做了这几件事：

```text
读取 FeignHttpClientProperties
  → 创建 okhttp3.ConnectionPool(maxConnections, timeToLive, unit)
  → 用这个连接池构造 OkHttpClient
  → 把 OkHttpClient 包装成 feign.Client
  → OpenFeign 后续的 HTTP 请求都走这个客户端
```

如果项目需要调整连接池，可以通过配置覆盖默认值：

```yaml
feign:
  httpclient:
    max-connections: 500
    time-to-live: 300
    time-to-live-unit: seconds
    connection-timeout: 3000
    ok-http:
      read-timeout: 10s
```

也可以完全自定义：

```java
@Configuration
public class FeignOkHttpConfig {

    @Bean
    public okhttp3.ConnectionPool feignConnectionPool() {
        return new okhttp3.ConnectionPool(500, 5, TimeUnit.MINUTES);
    }

    @Bean
    public okhttp3.OkHttpClient feignOkHttpClient(
            okhttp3.ConnectionPool connectionPool) {
        return new okhttp3.OkHttpClient.Builder()
                .connectionPool(connectionPool)
                .connectTimeout(3, TimeUnit.SECONDS)
                .readTimeout(10, TimeUnit.SECONDS)
                .build();
    }
}
```

> `hmall` 项目里没有自定义 `ConnectionPool` 或 `OkHttpClient`，因此当前使用的是自动配置提供的默认连接池。

连接池带来的实际收益是：多个请求可以复用已经建立好的 TCP / HTTP 连接，减少频繁握手和连接创建的开销。但它不负责服务发现，也不负责选择实例；服务名解析仍然靠 Nacos，实例选择仍然靠 LoadBalancer。

### 5. 四个组件怎么串起来

```text
Nacos           → 服务名对应哪些实例
LoadBalancer    → 从实例列表里选一个
OpenFeign       → 把 Java 方法调用翻译成 HTTP 请求
feign-okhttp    → 用带连接池的 OkHttp 真正发出请求
```

后面进入 `hmall` 项目时，会看到这四个组件各自落在哪几行配置和代码里。

## 二、hmall 项目当前结构

项目现在多了一个 `hm-api` 模块：

```text
hmall
├── hm-common        # 通用工具、统一异常、统一返回
├── hm-api           # 新增：对外暴露的 FeignClient、DTO、Feign 配置
│   ├── client/ItemClient.java
│   ├── dto/ItemDTO.java
│   └── config/DefaultFeignConfig.java
├── hm-service       # 单体遗留服务
├── item-service     # 商品服务：服务提供方
└── cart-service     # 购物车服务：服务消费方
```

| 角色 | 服务 | 关键能力 |
| ---- | ---- | ---- |
| 注册中心 | Nacos | 保存 `item-service`、`cart-service` 实例 |
| 服务提供方 | `item-service` | 注册到 Nacos，暴露 `/items` 接口 |
| 服务消费方 | `cart-service` | 注册到 Nacos，依赖 `hm-api`，通过 `ItemClient` 调用商品服务 |

业务目标：购物车服务查询自己的购物车数据后，需要拿到商品最新价格、库存和状态，因此它要调用 `item-service`。

父工程 `pom.xml` 里也把新模块加入聚合：

```xml
<modules>
    <module>hm-common</module>
    <module>hm-service</module>
    <module>item-service</module>
    <module>cart-service</module>
    <module>hm-api</module>
</modules>
```

## 三、项目依赖与版本

| 组件 | 版本 |
| ---- | ---- |
| Spring Boot | `2.7.12` |
| Spring Cloud | `2021.0.3` |
| Spring Cloud Alibaba | `2021.0.4.0` |
| Spring Cloud OpenFeign | `3.1.3` |
| `feign-okhttp` | `11.8` |
| OkHttp | `4.9.3` |

父工程用 `dependencyManagement` 统一锁定 Spring Cloud 和 Spring Cloud Alibaba 版本：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-alibaba-dependencies</artifactId>
            <version>${spring-cloud-alibaba.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

## 四、项目实战：使用步骤速览

1. 给两个服务分别设置服务名
2. 给两个服务配置 Nacos 地址
3. `item-service` 编写普通 Spring MVC 接口
4. 新建 `hm-api` 模块，把 FeignClient、DTO、Feign 配置抽进去
5. `cart-service` 引入 Nacos、OpenFeign、LoadBalancer、OkHttp 以及 `hm-api`
6. `cart-service` 启动类用 `@EnableFeignClients` 指定扫描包和默认配置
7. `cart-service` 业务代码注入 `ItemClient` 并直接调用
8. 启动 Nacos、两个服务，验证注册结果、远程调用和 Feign 日志

下面按这个顺序展开。

## 五、第一步：服务注册配置

### 1. `item-service`

```yaml
server:
  port: 8081

spring:
  application:
    name: item-service
  cloud:
    nacos:
      server-addr: 127.0.0.1:8848
```

引入服务注册依赖：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

启动后，`item-service` 会以 `spring.application.name` 的值注册到 Nacos。

### 2. `cart-service`

```yaml
server:
  port: 8082

spring:
  application:
    name: cart-service
  cloud:
    nacos:
      server-addr: 127.0.0.1:8848

feign:
  okhttp:
    enabled: true
```

`cart-service` 虽然主要是调用方，但也引入了 `nacos-discovery`，所以它自己同样会注册到 Nacos。

## 六、第二步：最佳实践——抽取 `hm-api` 模块

### 1. 为什么要抽

早期写法是：哪个服务要调用别人，就在自己模块里写一个 `ItemClient` 和一份 `ItemDTO`。

这种方式在小 demo 里没问题，但服务一多就会出问题：

- 多个消费方各写一份 `ItemClient`，路径、参数、返回值容易不一致
- 每个消费方都复制一份 `ItemDTO`，字段改了要到处同步
- Feign 日志、编码器、拦截器等配置无法统一复用
- 消费方直接持有别人的接口定义，提供方改接口时很难统一通知

所以 OpenFeign 的常见最佳实践是：**由服务提供者维护一个独立的 API 模块，把 FeignClient 和相关 DTO 抽出来，消费方只依赖这个模块。**

> 更彻底的做法是让 `item-service` 自己维护并发布这个 API 模块；当前项目先建了一个公共 `hm-api` 模块，用来承载 `item-service` 对外暴露的契约，效果等价于「把契约从消费方挪到独立模块」。

### 2. `hm-api` 的依赖

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>

<dependency>
    <groupId>io.swagger</groupId>
    <artifactId>swagger-annotations</artifactId>
    <version>1.6.6</version>
    <scope>compile</scope>
</dependency>
```

这里放的是「契约」需要的依赖：Feign 注解、负载均衡能力、DTO 上的 Swagger 注解。

### 3. `hm-api` 里的内容

`com.hmall.api.client.ItemClient`：

```java
@FeignClient("item-service")
public interface ItemClient {

    @GetMapping("/items")
    List<ItemDTO> queryItemByIds(@RequestParam("ids") Collection<Long> ids);
}
```

`com.hmall.api.dto.ItemDTO`：

```java
@Data
@ApiModel(description = "商品实体")
public class ItemDTO {
    private Long id;
    private String name;
    private Integer price;
    private Integer stock;
    private String image;
    private String category;
    private String brand;
    private String spec;
    private Integer sold;
    private Integer commentCount;
    private Boolean isAD;
    private Integer status;
}
```

`com.hmall.api.config.DefaultFeignConfig`：

```java
public class DefaultFeignConfig {

    @Bean
    public Logger.Level feignLogLevel() {
        return Logger.Level.FULL;
    }
}
```

### 4. 消费方怎么依赖

`cart-service` 的 `pom.xml` 中直接引入 `hm-api`：

```xml
<dependency>
    <groupId>com.heima</groupId>
    <artifactId>hm-api</artifactId>
    <version>1.0.0</version>
</dependency>
```

引入后：

- `cart-service` 不再自己写 `ItemClient`
- `CartServiceImpl` 的 `ItemDTO` 改为 `com.hmall.api.dto.ItemDTO`
- 原来 `cart-service` 里的 `client/ItemClient.java` 和 `domain/dto/ItemDTO.java` 都已删除

### 5. 当前项目的一个注意点

`item-service` 目前仍然保留自己的 `com.hmall.item.domain.dto.ItemDTO`，并没有依赖 `hm-api`。

也就是说，现在有两份结构相同的 `ItemDTO`：

```text
hm-api              / com.hmall.api.dto.ItemDTO
item-service        / com.hmall.item.domain.dto.ItemDTO
```

它们靠 JSON 字段名兼容，不靠同一个 Java 类。下一步更彻底的重构是让 `item-service` 也依赖 `hm-api`，使用同一个 `ItemDTO`，这样提供方和消费方就完全共享同一份契约。

## 七、第三步：提供方暴露普通接口

`item-service` 的 `ItemController`：

```java
@RestController
@RequestMapping("/items")
@RequiredArgsConstructor
public class ItemController {

    private final IItemService itemService;

    @GetMapping
    public List<ItemDTO> queryItemByIds(@RequestParam("ids") List<Long> ids) {
        return itemService.queryItemByIds(ids);
    }
}
```

这里没有 Feign，也没有 Nacos 相关代码。

**服务提供方只暴露普通 HTTP 接口即可**。它不需要知道谁会调用自己，也不需要写 Feign 接口。

对应的请求类似：

```http
GET /items?ids=1,2,3
```

## 八、第四步：消费方引入依赖

`cart-service` 的关键依赖如下：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>

<dependency>
    <groupId>io.github.openfeign</groupId>
    <artifactId>feign-okhttp</artifactId>
</dependency>

<!-- 新增：Feign 契约模块 -->
<dependency>
    <groupId>com.heima</groupId>
    <artifactId>hm-api</artifactId>
    <version>1.0.0</version>
</dependency>
```

| 依赖 | 对应组件速览里的角色 |
| ---- | ---- |
| `nacos-discovery` | Nacos 服务注册与发现 |
| `openfeign` | 声明式 HTTP 调用 |
| `loadbalancer` | 多实例选择 |
| `feign-okhttp` | OkHttp 客户端与连接池 |
| `hm-api` | 共享 FeignClient、DTO、Feign 配置 |

> `hm-api` 自身已经引入了 `openfeign` 和 `loadbalancer`，理论上消费方可以不再重复声明；当前项目两边都写了，属于冗余但不影响运行。

## 九、第五步：开启 Feign 扫描与日志配置

`CartApplication` 现在是这样：

```java
import com.hmall.api.config.DefaultFeignConfig;

@EnableFeignClients(
        basePackages = "com.hmall.api.client",
        defaultConfiguration = DefaultFeignConfig.class
)
@MapperScan("com.hmall.cart.mapper")
@SpringBootApplication
public class CartApplication {
    public static void main(String[] args) {
        SpringApplication.run(CartApplication.class, args);
    }
}
```

这里有两处关键变化：

| 配置 | 原因 |
| ---- | ---- |
| `basePackages = "com.hmall.api.client"` | `ItemClient` 已经不在 `com.hmall.cart` 包下，必须显式指定扫描路径 |
| `defaultConfiguration = DefaultFeignConfig.class` | 给所有 FeignClient 统一应用日志、编码器等配置 |

如果还沿用以前的 `@EnableFeignClients`，默认只扫描启动类所在包及子包，就会找不到 `com.hmall.api.client.ItemClient`。

### 日志级别怎么配

图片里的问题是：「如何配置 OpenFeign 输出日志的级别？」

答案是两步：

1. 声明一个类型为 `Logger.Level` 的 Bean
2. 在 `@FeignClient` 或 `@EnableFeignClients` 上引用这个配置类

项目用的是**全局配置**方式：

```java
public class DefaultFeignConfig {

    @Bean
    public Logger.Level feignLogLevel() {
        return Logger.Level.FULL;
    }
}
```

```java
@EnableFeignClients(
        basePackages = "com.hmall.api.client",
        defaultConfiguration = DefaultFeignConfig.class
)
```

`Logger.Level` 有四个级别：

| 级别 | 输出内容 |
| ---- | ---- |
| `NONE` | 不输出日志，默认 |
| `BASIC` | 只输出请求方法、URL、响应状态码、执行时间 |
| `HEADERS` | 在 BASIC 基础上增加请求头和响应头 |
| `FULL` | 在 HEADERS 基础上增加 body、metadata，最详细 |

当前项目使用 `FULL`，能完整看到 Feign 发出的请求参数和商品服务返回的响应内容，适合本地排查问题。

#### 还有两个容易漏的点

第一，`DefaultFeignConfig` 没有加 `@Configuration`，所以它**不会**被 Spring Boot 组件扫描自动加载。它只在被 `defaultConfiguration` 引用时，作为 Feign 子上下文的配置类生效。这是推荐写法：避免把这个 Bean 泄漏成全局应用 Bean。

第二，Feign 日志走 `DEBUG` 级别。即使声明了 `Logger.Level.FULL`，如果对应 Feign 接口的日志级别没放开，控制台也可能看不到内容。需要在消费方配置：

```yaml
logging:
  level:
    com.hmall.api.client: debug
```

或者按项目当前已有的写法放开整个业务包：

```yaml
logging:
  level:
    com.hmall: debug
```

`cart-service` 的 `application.yaml` 里已经有 `com.hmall: debug`，所以 `FULL` 日志可以正常输出。

#### 局部配置方式

如果只想给某一个 FeignClient 开日志，可以把配置类挂在注解上：

```java
@FeignClient(
        value = "item-service",
        configuration = DefaultFeignConfig.class
)
public interface ItemClient {
    // ...
}
```

两种位置的区别：

| 位置 | 作用范围 |
| ---- | ---- |
| `@EnableFeignClients(defaultConfiguration = ...)` | 所有被扫描到的 FeignClient |
| `@FeignClient(configuration = ...)` | 只作用于当前这一个 FeignClient |

也可以用配置文件按客户端指定：

```yaml
feign:
  client:
    config:
      default:
        loggerLevel: full
      item-service:
        loggerLevel: basic
```

## 十、第六步：业务代码直接调用

`CartServiceImpl` 中注入 `ItemClient`：

```java
import com.hmall.api.client.ItemClient;
import com.hmall.api.dto.ItemDTO;

@Slf4j
@Service
@RequiredArgsConstructor
public class CartServiceImpl
        extends ServiceImpl<CartMapper, Cart>
        implements ICartService {

    private final ItemClient itemClient;

    private void handleCartItems(List<CartVO> vos) {
        Set<Long> itemIds = vos.stream()
                .map(CartVO::getItemId)
                .collect(Collectors.toSet());

        List<ItemDTO> items = itemClient.queryItemByIds(itemIds);

        if (CollUtils.isEmpty(items)) {
            return;
        }

        Map<Long, ItemDTO> itemMap = items.stream()
                .collect(Collectors.toMap(ItemDTO::getId, Function.identity()));

        for (CartVO vo : vos) {
            ItemDTO item = itemMap.get(vo.getItemId());
            if (item == null) {
                continue;
            }

            vo.setNewPrice(item.getPrice());
            vo.setStatus(item.getStatus());
            vo.setStock(item.getStock());
        }
    }
}
```

业务代码里看不到 URL、看不到 IP、看不到序列化逻辑。

这些方法调用最终由 OpenFeign 代理，经过 Nacos、LoadBalancer、OkHttp 连接池，变成一次真实的 HTTP 请求。

## 十一、完整调用链

```text
GET /carts
  ↓
CartController
  ↓
CartServiceImpl.queryMyCarts()
  ↓
查询购物车表，得到商品 id 集合
  ↓
ItemClient.queryItemByIds(itemIds)   ← 来自 hm-api
  ↓
OpenFeign 生成 HTTP 请求，按 DefaultFeignConfig 输出 FULL 日志
  ↓
通过服务名 item-service 获取 Nacos 实例列表
  ↓
LoadBalancer 选择一个实例
  ↓
feign-okhttp 从连接池取可用连接
  ↓
GET http://<item-service-instance>/items?ids=...
  ↓
ItemController.queryItemByIds()
  ↓
返回 List<ItemDTO>
  ↓
OpenFeign 反序列化成 hm-api 里的 ItemDTO
  ↓
CartServiceImpl 回填价格、库存、状态
```

## 十二、验证流程

1. 启动 Nacos，确认 `127.0.0.1:8848` 可访问
2. 启动 `item-service`
3. 启动 `cart-service`
4. 在 Nacos 控制台确认服务列表中出现：
   - `item-service`
   - `cart-service`
5. 先直接验证服务提供方：

```http
GET http://127.0.0.1:8081/items?ids=1,2,3
```

6. 再验证完整调用链：

```http
GET http://127.0.0.1:8082/carts
```

7. 观察 `cart-service` 控制台，确认能看到 `FULL` 级别的 Feign 请求 / 响应日志

如果购物车中已有商品，`cart-service` 会调用 `item-service`，并把最新商品信息补进返回结果。

## 十三、和手写 `DiscoveryClient` 的对比

项目里保留过一段手动服务发现的旧思路：

```java
List<ServiceInstance> instanceList =
        discoveryClient.getInstances("item-service");

ServiceInstance serviceInstance = instanceList
        .get(RandomUtil.randomInt(instanceList.size()));

String url = serviceInstance.getUri() + "/items";
```

这种方式能体现 Nacos 的作用，但业务层需要自己处理：

1. 获取实例列表
2. 随机选择实例
3. 拼接 URL
4. 发起 HTTP 请求
5. 反序列化响应

换成 OpenFeign 后：

| 问题 | 手写 `DiscoveryClient` | OpenFeign |
| ---- | ---------------------- | --------- |
| 找服务 | 手动调用 `getInstances` | `@FeignClient("item-service")` |
| 选实例 | 手动随机 | LoadBalancer 自动选择 |
| 拼 URL | 手动拼接 | `@GetMapping("/items")` |
| 传参数 | 手动拼 query | `@RequestParam` |
| 解析响应 | 手动反序列化 | 方法返回值直接是 DTO |
| 连接复用 | 取决于自己封装的 HTTP 客户端 | `feign-okhttp` 自动配置连接池 |
| 契约共享 | 各自复制接口和 DTO | `hm-api` 统一模块 |

所以这几个组件不是互相替代，而是逐层分工：

```text
Nacos          → 我知道实例列表
LoadBalancer   → 我选一个实例
OpenFeign      → 我把方法调用变成 HTTP 请求
feign-okhttp   → 我用连接池把请求发出去
hm-api         → 我让所有消费方共享同一份接口契约
```

## 十四、两个问题直接作答

### OpenFeign 使用的最佳实践方式是什么？

由服务提供者维护一个独立 module，把 `FeignClient` 和 DTO 抽取进去，消费方只依赖这个模块。

在当前项目里，这个模块就是 `hm-api`：

```text
hm-api
├── client/ItemClient.java       # FeignClient 契约
├── dto/ItemDTO.java             # 返回结构
└── config/DefaultFeignConfig.java  # 统一 Feign 配置
```

消费方 `cart-service` 引入 `hm-api` 后，删除了自己包里的 `ItemClient` 和 `ItemDTO`，只保留业务代码里的调用。

### 如何配置 OpenFeign 输出日志的级别？

声明一个类型为 `Logger.Level` 的 Bean，再在 `@FeignClient` 或 `@EnableFeignClients` 上引用对应的配置类。

当前项目使用的是全局方式：

```java
public class DefaultFeignConfig {
    @Bean
    public Logger.Level feignLogLevel() {
        return Logger.Level.FULL;
    }
}
```

```java
@EnableFeignClients(
        basePackages = "com.hmall.api.client",
        defaultConfiguration = DefaultFeignConfig.class
)
```

同时保证 Feign 接口的日志级别放开到 `DEBUG`，例如 `com.hmall.api.client: debug`。

## 十五、常见注意事项

### 1. 服务名必须一致

`spring.application.name` 和 `@FeignClient` 的值必须完全相同。项目变大后建议把服务名放到常量或公共模块统一维护。

### 2. 接口契约要一致

Feign 不靠方法名匹配，真正生效的是：

- HTTP Method
- 请求路径
- 参数注解和参数名
- 返回 JSON 结构

消费方方法名可以任意，但 HTTP 契约必须和提供方一致。

### 3. 抽取模块后要改扫描路径

`ItemClient` 移到 `com.hmall.api.client` 后，`@EnableFeignClients` 必须写 `basePackages`，否则默认扫描不到。

### 4. 调用方不要漏掉 LoadBalancer

Spring Cloud 移除 Ribbon 后，只引入 Nacos Discovery 和 OpenFeign 不够；调用方还需要 `spring-cloud-starter-loadbalancer`。

### 5. 连接池不等于服务发现

`feign-okhttp` 只负责 HTTP 连接复用，不负责服务名解析，也不负责实例选择。它和配置中心、注册中心是不同层面的东西。

### 6. Feign 调用仍然是远程调用

即使写法像本地方法，依然可能遇到：

- 网络超时
- 目标服务宕机
- 实例上下线
- HTTP 状态码异常
- JSON 反序列化失败

生产环境通常还要继续补超时、重试、熔断、降级和链路追踪。

## 十六、最小记忆版

组件速览：

```text
Nacos          → 服务注册与发现
OpenFeign      → 声明式 HTTP 调用
LoadBalancer   → 多实例负载均衡
feign-okhttp   → OkHttp 客户端 + 连接池
hm-api         → 共享 FeignClient / DTO / 配置
```

项目里落地：

```text
1. 配置 spring.application.name
2. 配置 spring.cloud.nacos.server-addr
3. item-service 写普通 Controller
4. 建 hm-api，放 ItemClient、ItemDTO、DefaultFeignConfig
5. cart-service 依赖 hm-api
6. @EnableFeignClients(basePackages, defaultConfiguration)
7. 注入 ItemClient 直接调用
8. 放通 DEBUG 日志，观察 FULL 级别输出
```

核心代码只有一句：

```java
List<ItemDTO> items = itemClient.queryItemByIds(itemIds);
```

这一行背后，就是 `hmall` 项目里 Nacos + OpenFeign 的完整链路。
