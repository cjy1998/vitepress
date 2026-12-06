+++
title = "服务保护：限流、线程隔离、熔断与 Sentinel 实战"
date = 2026-12-06
original = false
copyright = false
hiddenInHomeList = false
tags = ["后端", "Java", "Spring Cloud", "Sentinel"]
+++

# 服务保护：限流、线程隔离、熔断与 Sentinel 实战

> 按飞书《day05.服务保护、分布式事务》的主线，结合本地 `hmall` 项目，把服务保护拆成四个问题：入口怎么限流、依赖怎么隔离、故障怎么熔断、失败怎么降级。文末按飞书文档末尾的面试题做了对应整理。

## 一、问题从哪里来

### 1. 一次慢调用如何拖垮整条链路

查询购物车时，购物车服务要调用商品服务补齐价格、库存和状态：

```text
GET /carts
  → CartController.queryMyCarts()
  → CartServiceImpl.handleCartItems()
  → itemClient.queryItemByIds(itemIds)
  → item-service GET /items
```

`CartServiceImpl` 里的关键代码：

```java
private void handleCartItems(List<CartVO> vos) {
    Set<Long> itemIds = vos.stream().map(CartVO::getItemId).collect(Collectors.toSet());
    List<ItemDTO> items = itemClient.queryItemByIds(itemIds);
    // ...
}
```

商品服务变慢时，每个购物车请求都会占住一个 Tomcat 线程等待下游返回。并发一上来，线程池被占满，购物车服务自己也会不可用，故障再沿着网关向上扩散。

`ItemController.queryItemByIds()` 和 `ItemServiceImpl.queryItemByIds()` 各写了一次 `Thread.sleep(500)`，一次查询实际会慢 1 秒。这是课程里用来放大问题的实验代码，生产环境要删掉。

### 2. 四种手段各管什么

| 手段 | 作用位置 | 解决的问题 | Sentinel 对应 |
| ---- | ---- | ---- | ---- |
| 请求限流 | 入口或调用方 | 请求量超过系统容量 | 流控规则，QPS 或并发线程数 |
| 线程隔离 | 调用方 | 一个慢依赖占满所有线程 | 流控规则，`grade=THREAD` |
| 服务熔断 | 调用方 | 下游持续失败，继续调用没有意义 | 熔断规则 |
| 服务降级 | 调用方 | 失败后给用户一个兜底结果 | Feign `fallbackFactory`、`@SentinelResource` |

熔断是开关，降级是兜底逻辑。熔断打开后通常走降级，但限流、超时、业务异常也可以触发降级。

## 二、四种保护手段

### 1. 请求限流

限流控制单位时间内允许多少请求进来，常见两种口径：

- QPS 限流，适合保护接口和数据库。
- 并发线程数限流，适合保护慢调用。

Sentinel 的流控行为：

| 行为 | 说明 | 适用场景 |
| ---- | ---- | ---- |
| 直接拒绝 | 超过阈值立即抛 `BlockException` | 大多数接口的默认选择 |
| Warm Up | 冷启动预热，阈值逐步升到设定值 | 刚启动、缓存未热、连接未建立 |
| 匀速排队 | 请求排队，按固定间隔放行 | 削峰填谷，会增加响应时间 |

限流可以放在网关、服务接口或 Feign 调用上。网关挡外部流量，服务接口保护具体业务，Feign 调用保护某个下游依赖。

### 2. 线程隔离

线程隔离给慢依赖划一个并发上限。以购物车服务为例，最多让 N 个线程卡在商品查询上，剩余请求快速失败，避免整个 Tomcat 线程池被拖死。

这里有两个容易混淆的实现：

- Hystrix 给每个依赖创建独立线程池，业务线程把任务丢进线程池后继续做别的事。
- Sentinel 的线程隔离本质是并发线程数限流，通过 `grade=THREAD` 限制同时执行该资源的线程数，不额外创建线程池。

两种方式都能防止线程被无限占用。Sentinel 更轻量，但它隔离的是并发数，CPU、连接池等资源仍要单独配置。

线程数可以按下面的公式估算：

```text
最大并发线程数 ≈ 下游 QPS × P99 响应时间（秒） + 缓冲
```

下游 QPS 50、P99 200ms，大约需要 `50 × 0.2 = 10` 个线程，再留一点缓冲，可以设 12～15。设太小会误杀正常请求，设太大就失去隔离意义。

### 3. 服务熔断

熔断器有三个状态：

```text
CLOSED（关闭）
  → 统计窗口内慢调用比例 / 异常比例 / 异常数超过阈值
  → OPEN（打开）
  → 在 timeWindow 内直接拒绝请求
  → timeWindow 结束进入 HALF_OPEN（半开）
  → 放一个探测请求
      ├─ 成功：回到 CLOSED
      └─ 失败：回到 OPEN
```

Sentinel 支持三种熔断策略：

| 策略 | `grade` | `count` 的含义 | 适用场景 |
| ---- | ---- | ---- | ---- |
| 慢调用比例 | `0` | 最大响应时间（ms） | 下游变慢但没完全挂 |
| 异常比例 | `1` | 异常比例阈值（0～1） | 下游大量报错 |
| 异常数 | `2` | 统计窗口内的异常数量 | 小流量接口，比例不明显 |

慢调用比例的规则示例：

```json
[
  {
    "resource": "GET:http://item-service/items",
    "grade": 0,
    "count": 200,
    "slowRatioThreshold": 0.5,
    "timeWindow": 10,
    "minRequestAmount": 20,
    "statIntervalMs": 10000
  }
]
```

含义是统计窗口 10 秒，至少 20 个请求，响应时间超过 200ms 的请求占比超过 50% 时熔断 10 秒。异常比例和异常数只需把 `grade`、`count` 换成对应策略的阈值。

熔断不能替代超时。下游只是慢、还没达到熔断阈值时，请求仍然会一直等，Feign 的 connect/read timeout 必须单独设置。

### 4. 服务降级

降级是失败之后返回什么，常见兜底方式包括默认值、空列表、缓存旧数据、友好提示、排队重试，或者直接失败让上游回滚。

OpenFeign 提供两种写法：

| 写法 | 特点 |
| ---- | ---- |
| `fallback` | 只能拿到异常后的兜底结果，拿不到具体异常 |
| `fallbackFactory` | 可以拿到 `Throwable cause`，能按异常类型做不同处理 |

本地 `ItemClient` 使用 `fallbackFactory`：

```java
@FeignClient(
    value = "item-service",
    configuration = DefaultFeignConfig.class,
    fallbackFactory = ItemClientFallback.class
)
public interface ItemClient {
    @GetMapping("/items")
    List<ItemDTO> queryItemByIds(@RequestParam("ids") Collection<Long> ids);

    @PutMapping("/items/stock/deduct")
    void deductStock(@RequestBody List<OrderDetailDTO> items);
}
```

```java
@Slf4j
public class ItemClientFallback implements FallbackFactory<ItemClient> {
    @Override
    public ItemClient create(Throwable cause) {
        return new ItemClient() {
            @Override
            public List<ItemDTO> queryItemByIds(Collection<Long> ids) {
                log.error("查询商品，走了降级");
                return List.of();
            }

            @Override
            public void deductStock(List<OrderDetailDTO> items) {
                log.error("扣减库存，走了降级");
                throw new RuntimeException("扣减库存失败");
            }
        };
    }
}
```

查询商品返回空列表，购物车至少还能展示条目，只是价格、库存、状态缺失。扣库存直接抛异常，让下单失败并回滚，避免库存假成功造成超卖。

`DefaultFeignConfig` 里还注册了 `ItemClientFallback` 的 Bean。在当前这套 Spring Cloud Alibaba 版本里，把工厂注册成 Bean 更稳妥，也方便后续在工厂里注入其他依赖。

#### 同一个空列表，两个调用方含义不同

购物车拿到空列表时，`CartServiceImpl` 会直接返回已有购物车条目：

```java
List<ItemDTO> items = itemClient.queryItemByIds(itemIds);
if (CollUtils.isEmpty(items)) {
    return;
}
```

下单链路拿到空列表时，`OrderServiceImpl` 会认为商品不存在：

```java
List<ItemDTO> items = itemClient.queryItemByIds(itemIds);
if (items == null || items.size() < itemIds.size()) {
    throw new BadRequestException("商品不存在");
}
```

同样是商品服务降级，购物车表现为“商品信息缺失”，下单却表现为“商品不存在”。用户会以为是商品被下架，实际上是远程调用失败。这个语义偏差需要在设计降级逻辑时处理。

一种做法是给不同业务提供不同降级策略。购物车查询允许返回空列表并标记“信息暂不可用”，下单查询则抛出一个明确的远程调用异常，让全局事务回滚：

```java
@Override
public List<ItemDTO> queryItemsForOrder(Collection<Long> ids) {
    log.error("商品服务不可用，下单查询失败", cause);
    throw new RemoteAccessException("商品服务暂不可用");
}
```

另一种做法是让 `ItemClient` 返回带状态的结果对象，调用方根据 `degraded` 标志决定展示降级提示还是终止下单。无论选哪种，都不要把传输层失败伪装成“商品不存在”。

### 5. `@SentinelResource` 的 blockHandler 与 fallback

业务方法也可以直接声明 Sentinel 资源：

```java
@SentinelResource(
    value = "queryItem",
    blockHandler = "queryItemBlocked",
    fallback = "queryItemFallback",
    exceptionsToIgnore = BizIllegalException.class
)
public List<ItemDTO> queryItem(Collection<Long> ids) {
    return itemClient.queryItemByIds(ids);
}

public List<ItemDTO> queryItemBlocked(Collection<Long> ids, BlockException ex) {
    log.warn("查询商品被限流或熔断", ex);
    return List.of();
}

public List<ItemDTO> queryItemFallback(Collection<Long> ids, Throwable ex) {
    log.error("查询商品失败", ex);
    return List.of();
}
```

`blockHandler` 处理规则拦截产生的 `BlockException`，包括限流、熔断、授权拦截。`fallback` 处理业务异常。两者可以同时配置，规则触发时走 `blockHandler`，其他异常走 `fallback`。

如果只配置 `fallback`，`BlockException` 也会进入 fallback，除非通过 `exceptionsToIgnore` 排除。这时要注意别把“被限流”记录成业务失败。

方法签名要匹配，通常是原方法参数加 `BlockException` 或 `Throwable`。`blockHandlerClass` 和 `fallbackClass` 可以把处理方法放到单独的类里。

## 三、Sentinel 在 hmall 中怎么落地

### 1. 依赖与开关

`trade-service` 和 `cart-service` 的 `pom.xml` 都引入了：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
</dependency>
```

两个服务的 `application.yaml` 都开启了 Feign 对 Sentinel 的支持：

```yaml
feign:
  okhttp:
    enabled: true
  sentinel:
    enabled: true
```

`cart-service` 还配置了控制台和请求方式前缀：

```yaml
spring:
  cloud:
    sentinel:
      transport:
        dashboard: localhost:8090
      http-method-specify: true
```

`transport.dashboard` 是控制台地址，`http-method-specify` 让资源名带 HTTP 方法前缀，例如 `GET:/carts`。`trade-service` 目前只开了 Feign 支持，没有配 dashboard，仓库里也看不到它的 Sentinel 规则文件。

### 2. 资源模型

Sentinel 的资源可以来自三处：

1. Controller 接口，例如 `GET:/carts`。
2. Feign 客户端方法，开启 `feign.sentinel.enabled` 后会显示成 `GET:http://item-service/items` 这一类名称。
3. `@SentinelResource` 标注的方法。

资源名必须和规则里的 `resource` 完全一致。开了 `http-method-specify` 后，规则也要带方法前缀，否则不会命中。

### 3. 规则持久化

在 Sentinel Dashboard 里配的规则默认只存在客户端内存，服务重启就没了。生产环境要接 Nacos、ZooKeeper 等动态数据源：

```yaml
spring:
  cloud:
    sentinel:
      datasource:
        flow:
          nacos:
            server-addr: 127.0.0.1:8848
            data-id: sentinel-flow-rules
            group-id: DEFAULT_GROUP
            data-type: json
            rule-type: flow
```

`hmall` 仓库里没有 `sentinel-flow-rules` 这类规则文件，说明规则不在代码仓库里，实际配置要查看运行环境。要把这套方案带到生产，需要把规则补进 Nacos。

### 4. 验证步骤

启动 item-service、cart-service 和 Sentinel Dashboard 后，可以按下面的顺序验证：

1. 用 JMeter 压购物车查询，观察 `GET:http://item-service/items` 的 QPS 和 RT。
2. 分别给该资源配置 QPS 限流、`grade=THREAD` 的并发线程数限流和慢调用比例熔断，观察拒绝、线程占用和 `CLOSED → OPEN → HALF_OPEN` 的变化。
3. 触发降级后检查 `ItemClientFallback` 的日志和接口返回。

这些是验证步骤，不代表本地环境已经跑过。实际结果要以 Dashboard 的实时监控和接口返回为准。

## 四、限流算法

### 1. 固定窗口计数

把时间切成固定长度窗口，每个窗口一个计数器，超过阈值拒绝。实现简单，但窗口边界会放过双倍流量：在 `00:00.990` 打 100 个，在 `00:01.010` 再打 100 个，0.02 秒内实际通过了 200 个。

### 2. 滑动窗口计数

把大窗口拆成多个小格子，统计最近一个窗口的总数。1 秒拆成 10 个 100ms 的格子，每次统计最近 10 个格子。滑动窗口比固定窗口平滑，能缓解边界突刺，代价是需要维护更多计数格子。Sentinel 的 `LeapArray` 就是滑动窗口的实现基础。

### 3. 令牌桶算法

系统按固定速率往桶里放令牌，桶有容量上限。请求来了先拿令牌，拿到才放行。平均速率受令牌生成速率限制，桶里攒下的令牌允许一定程度的突发流量。

### 4. 漏桶算法

请求先进入桶，桶底按固定速率漏水，桶满则拒绝。输出速率恒定，流量非常平滑，不允许突发，突发请求会排队增加延迟，适合保护数据库、第三方接口这类处理能力固定的下游。

### 5. 对比

| 算法 | 是否允许突发 | 流量平滑度 | 主要代价 | 典型场景 |
| ---- | ---- | ---- | ---- | ---- |
| 固定窗口 | 边界处可能双倍 | 一般 | 实现简单，边界不准 | 粗粒度限流 |
| 滑动窗口 | 有限突发 | 较好 | 需要更多计数空间 | 通用 API 限流 |
| 令牌桶 | 允许，受桶容量限制 | 较好 | 需要维护令牌 | 允许突发的在线接口 |
| 漏桶 | 不允许 | 最好 | 排队增加延迟 | 数据库、第三方调用 |

Sentinel 默认的流控基于滑动窗口，`Warm Up` 做冷启动预热，`匀速排队` 更接近漏桶。

## 五、本地代码里的几个坑

### 1. `deductStock` 吞异常

`ItemServiceImpl` 里捕获异常后直接 `return`：

```java
try {
    r = executeBatch(items, (sqlSession, entity) -> sqlSession.update(sqlStatement, entity));
} catch (Exception e) {
    log.error("更新库存异常", e);
    return;
}
```

调用方会以为扣库存成功。放到分布式事务里更危险，订单、购物车都成功了，库存却没扣，全局事务也不会因为这次异常回滚。记录日志后继续抛出，让上层和事务框架感知失败。

### 2. 降级日志没带异常

本地 `ItemClientFallback` 的日志只写了“查询商品，走了降级”和“扣减库存，走了降级”，没有把 `cause` 带进日志。排查熔断、超时、连接失败时，异常类型和堆栈是关键信息。建议写成 `log.error("查询商品，走了降级", cause)`。

### 3. 降级不能吞掉该失败的异常

查询商品可以降级为空列表，但扣库存不能降级为“成功”。如果 `deductStock` 的 fallback 直接 `return`，就会造成超卖。当前代码选择抛 `RuntimeException`，方向是对的，同时要确认全局事务的 `rollbackFor` 能覆盖这个异常。

### 4. 控制台规则默认不持久化

生产环境要接 Nacos 等动态数据源，把流控、熔断、热点、系统规则都持久化。只靠 Dashboard 手工配置，服务重启或换实例后规则就丢了。

### 5. 规则名要和资源名对上

开了 `http-method-specify: true` 后，资源名会变成 `GET:/carts` 这种形式。如果规则里还写 `/carts`，就不会命中。Feign 资源也要以控制台实际显示的名称为准。

## 六、面试题

### 1. 常见限流算法有哪些？

固定窗口、滑动窗口、令牌桶、漏桶。固定窗口简单但有边界突刺，滑动窗口更平滑，令牌桶允许突发，漏桶输出最平稳。Sentinel 的默认流控基于滑动窗口，另有 `Warm Up` 预热和 `匀速排队` 两种流控行为。

### 2. 什么是熔断降级？你们项目中有用到吗？用的什么框架？

熔断是下游持续失败或变慢时快速失败，避免请求继续堆积。降级是失败后返回兜底结果。`trade-service` 和 `cart-service` 引入了 Sentinel，并开启 Feign 对 Sentinel 的支持。从代码能确认的是 OpenFeign 的 `fallbackFactory` 降级，`ItemClientFallback` 对查询商品返回空列表，对扣库存直接抛异常让事务回滚。具体熔断限流规则要在 Dashboard 或 Nacos 配置，仓库里没有规则文件。

### 3. 你们是怎么配置熔断策略的？降级逻辑怎么写？

熔断策略可以在 Sentinel Dashboard 或 Nacos 持久化配置，按慢调用比例、异常比例、异常数三种维度设置阈值、统计窗口、最小请求数和熔断时长。降级逻辑实现 `FallbackFactory`，在 `create(Throwable cause)` 里返回目标接口的匿名实现，按方法返回兜底值或抛异常。业务方法也可以用 `@SentinelResource` 的 `blockHandler` 和 `fallback` 分别处理规则拦截和业务异常。

### 4. 线程隔离和熔断有什么区别？

线程隔离控制的是并发资源，最多让 N 个线程同时执行某个依赖，防止线程被慢调用占满。熔断控制的是调用开关，下游失败率达到阈值后直接拒绝请求，过一段时间再半开探测。两者经常一起用，先隔离资源，再用熔断快速失败。

### 5. Sentinel 的规则为什么重启会丢？怎么持久化？

Dashboard 推送的规则默认保存在客户端内存，服务重启后不会自动恢复。可以把规则写到 Nacos、ZooKeeper 等配置中心，通过 `spring.cloud.sentinel.datasource` 配置动态数据源，客户端启动时拉取，变更时刷新。

## 七、小结

限流保入口，隔离保线程，熔断保链路，降级保体验。落地时重点检查四件事：入口有没有限流，远程依赖有没有并发上限和超时，规则有没有持久化，降级有没有把应该失败的异常吞掉。
