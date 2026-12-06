+++
title = "分布式事务：CAP、BASE 与 Seata 的 XA/AT/TCC 实战"
date = 2026-12-06
original = false
copyright = false
hiddenInHomeList = false
tags = ["后端", "Java", "Spring Cloud", "Seata", "分布式事务"]
+++

# 分布式事务：CAP、BASE 与 Seata 的 XA/AT/TCC 实战

> 以 `hmall` 的下单链路为例，先讲清楚本地事务为什么不够用，再按 CAP/BASE、Seata 角色、XA/AT/TCC/SAGA 的顺序展开。文末按飞书文档末尾的面试题做了对应整理。

## 一、下单链路

### 1. 一次下单跨了三个库

`OrderServiceImpl.createOrder()` 大致做四件事：

```text
1. 查询商品、计算总价
2. 写 trade 库：order、order_detail
3. 调 cart-service：删除购物车商品
4. 调 item-service：扣减库存
```

对应代码：

```java
@Override
@GlobalTransactional
public Long createOrder(OrderFormDTO orderFormDTO) {
    // 1. 查询商品、计算总价
    // 2. save(order)、detailService.saveBatch(details)
    // 3. cartClient.deleteCartItemByIds(itemIds)
    // 4. itemClient.deductStock(...)
    int i = 1 / 0;
    return order.getId();
}
```

四步分别落在三个服务的数据库：

| 步骤 | 服务 | 数据库 |
| ---- | ---- | ---- |
| 写订单、订单详情 | trade-service | hm-trade |
| 删除购物车 | cart-service | hm-cart |
| 扣减库存 | item-service | hm-item |

本地 `@Transactional` 只能管住一个数据库连接里的事务。它能保证 `order` 和 `order_detail` 同时成功或同时失败，但管不了 cart-service 和 item-service 的数据库。

### 2. 没有分布式事务会发生什么

订单写成功、购物车删了、扣库存失败：

```text
order、order_detail 已提交
cart 商品已删除
item 库存没扣
→ 用户下单成功，但库存没减，超卖
```

库存扣了、购物车删了、订单写失败：

```text
item 库存已减
cart 商品已删除
order 没写成功
→ 用户没订单，库存却少了，购物车也没了
```

分布式事务要保证跨服务、跨数据库的一组操作整体成功，或者整体回滚并最终一致。

### 3. 本地事务和分布式事务的边界

| 范围 | 事务类型 | 例子 |
| ---- | ---- | ---- |
| 一个数据库、一个连接 | 本地事务 | `order` + `order_detail` |
| 多个数据库或多个服务 | 分布式事务 | 订单 + 购物车 + 库存 |

能在一个库完成的，不要拆到多个库。必须跨库时，再引入分布式事务。

## 二、CAP 与 BASE

### 1. CAP

| 属性 | 含义 |
| ---- | ---- |
| 一致性（Consistency） | 所有节点在同一时刻看到同一份数据 |
| 可用性（Availability） | 每个请求都能在有限时间内得到非错误响应 |
| 分区容错（Partition tolerance） | 网络分区时系统仍能继续运行 |

分布式系统里网络分区客观存在，P 通常必须保留，真正要取舍的是 C 和 A。

- CP，网络分区时牺牲可用性保证一致性，例如支付、库存扣减。
- AP，网络分区时牺牲强一致性保证可用性，事后通过补偿达到最终一致，例如商品详情、购物车、订单状态展示。

### 2. BASE

| 字母 | 含义 | 落地方式 |
| ---- | ---- | ---- |
| BA（Basically Available） | 基本可用 | 降级、限流、排队，保证核心链路 |
| S（Soft state） | 软状态 | 允许中间状态，例如支付中、库存锁定中 |
| E（Eventually consistent） | 最终一致 | 重试、补偿、对账，最终达到一致 |

大多数互联网业务允许短暂不一致，但最终不能错。Seata 的 AT、TCC、SAGA 都属于这个方向，XA 更偏强一致。

## 三、Seata 的角色与流程

| 角色 | 全称 | 职责 | 在代码里是谁 |
| ---- | ---- | ---- | ---- |
| TC | Transaction Coordinator | 维护全局事务和分支事务状态，驱动提交或回滚 | 独立部署的 Seata Server |
| TM | Transaction Manager | 定义全局事务边界，发起 begin、commit、rollback | `@GlobalTransactional` 标注的方法 |
| RM | Resource Manager | 管理分支事务和数据库资源，上报状态并执行提交或回滚 | 数据源代理、各微服务 |

一次全局事务的主流程：

```text
TM 向 TC 申请开启全局事务
  → TC 生成全局唯一 XID
  → TM 把 XID 带到业务调用链里
  → 每个 RM 执行本地事务，向 TC 注册分支
  → 业务全部成功：TM 请求 TC 提交，TC 通知各 RM 提交
  → 业务失败：TM 请求 TC 回滚，TC 通知各 RM 回滚
```

`XID` 是全局事务的唯一标识。跨服务调用时，XID 要能透传，否则下游 RM 不知道自己属于哪个全局事务。`hmall` 用 OpenFeign 调用，Seata 的 Feign 集成会处理 XID 透传。如果换成自定义 HTTP 客户端，就需要自己把 XID 放进请求头。

## 四、TC 部署与微服务接入

### 1. TC 配置

本地 `docker/seata/application.yml` 是一份典型的 TC 配置：

```yaml
server:
  port: 7099

seata:
  config:
    type: nacos
    nacos:
      server-addr: nacos:8848
      group: DEFAULT_GROUP
      namespace: ""
      dataId: seataServer.properties
  registry:
    type: nacos
    nacos:
      application: seata-server
      server-addr: nacos:8848
      group: DEFAULT_GROUP
  store:
    mode: db
    db:
      url: jdbc:mysql://mysql:3306/seata?rewriteBatchedStatements=true
```

要点：

- TC 注册到 Nacos，客户端按 `seata-server` 找到它。
- TC 的配置放在 Nacos 的 `seataServer.properties`。
- `store.mode=db` 时，全局事务、分支事务、锁信息落到 `global_table`、`branch_table`、`lock_table` 等表。
- 控制台端口 7099，TC 服务端口默认是 `server.port + 1000`，即 8091。

### 2. 依赖与共享配置

`trade-service`、`cart-service`、`item-service` 的 `pom.xml` 都有：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
</dependency>
```

`bootstrap.yaml` 通过 Nacos 共享配置引入 `shared-seata.yaml`：

```yaml
spring:
  cloud:
    nacos:
      config:
        shared-configs:
          - data-id: shared-seata.yaml
```

`shared-seata.yaml` 的典型内容：

```yaml
seata:
  enabled: true
  application-id: ${spring.application.name}
  tx-service-group: hmall
  service:
    vgroup-mapping:
      hmall: default
  registry:
    type: nacos
    nacos:
      application: seata-server
      server-addr: 127.0.0.1:8848
      group: DEFAULT_GROUP
      namespace: ""
  config:
    type: nacos
    nacos:
      server-addr: 127.0.0.1:8848
      group: DEFAULT_GROUP
      data-id: seataServer.properties
```

三组对应关系要一致：

1. `tx-service-group` 和 `vgroup-mapping` 的 key。
2. `vgroup-mapping` 的值和 TC 的集群名，默认是 `default`。
3. 客户端和 TC 的 Nacos `group`、`namespace`、`data-id`。

### 3. 业务库加 `undo_log`

AT 模式要求每个参与事务的业务库都有 `undo_log` 表：

```sql
CREATE TABLE undo_log (
  branch_id BIGINT NOT NULL,
  xid VARCHAR(128) NOT NULL,
  context VARCHAR(128) NOT NULL,
  rollback_info LONGBLOB NOT NULL,
  log_status INT NOT NULL,
  log_created DATETIME(6) NOT NULL,
  log_modified DATETIME(6) NOT NULL,
  ext VARCHAR(100) DEFAULT NULL,
  UNIQUE KEY ux_undo_log (xid, branch_id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;
```

`hm-trade`、`hm-cart`、`hm-item` 都要有这张表。没有它，AT 模式无法记录回滚镜像。

### 4. 在入口方法加 `@GlobalTransactional`

```java
@Override
@GlobalTransactional
public Long createOrder(OrderFormDTO orderFormDTO) {
    // 1. 本地写订单、订单详情
    // 2. 远程删除购物车
    // 3. 远程扣减库存
    return order.getId();
}
```

使用规则：

- 加在 public 方法上，并且通过 Spring 代理调用，同类内部 `this.createOrder()` 不会触发全局事务。
- 全局事务入口尽量靠外层，一次业务只开一个全局事务。
- 远程调用放在全局事务范围内，XID 才能透传。
- 全局事务里不要做太久的事情，例如大文件、长时间等待、批量循环调用。

### 5. 测试回滚的预期

`createOrder()` 末尾有一行：

```java
int i = 1 / 0;
```

这是课程里故意制造的运行时异常。预期结果是订单、购物车、库存都恢复到调用前，生产代码要删掉。

实际是否回滚，取决于 TC 是否可用、分支是否注册成功、`undo_log` 是否存在、代理模式是否配置正确。仓库里只能看到测试代码，不能据此认定运行环境已经验证过跨库回滚。

## 五、XA 与 AT

### 1. XA 的两阶段提交

```text
阶段一：Prepare
  TM 通知所有 RM 执行事务，但不提交
  RM 锁定资源，返回“准备好了”

阶段二：Commit / Rollback
  所有 RM 都 Prepare 成功 → TM 通知全部 Commit
  任意一个 RM Prepare 失败 → TM 通知全部 Rollback
```

Seata 的 XA 模式把 XA 协议封装进全局事务，开启方式：

```yaml
seata:
  data-source-proxy-mode: XA
```

XA 的优点是强一致、业务侵入小、不需要 `undo_log`。缺点是两阶段都持锁，并发能力差，依赖数据库 XA 支持，长事务会长时间占用数据库锁。

### 2. AT 的执行流程

AT 的核心是 `undo_log` 加全局锁：

```text
TM 开启全局事务
  → RM 拦截业务 SQL
  → 查询 before image（修改前数据）
  → 执行业务 SQL
  → 查询 after image（修改后数据）
  → 把 before/after image 写入 undo_log
  → 向 TC 注册分支，申请全局锁
  → 提交本地事务
  → 上报分支状态
```

第二阶段：

- 全局提交时，TC 通知各 RM 提交，RM 异步删除 `undo_log`，释放全局锁。
- 全局回滚时，TC 通知各 RM 回滚，RM 用 `undo_log` 里的 before image 反向补偿，恢复数据。

业务代码还是普通的 MyBatis/MyBatis-Plus 写法，Seata 通过 `DataSourceProxy` 代理数据源，在 SQL 执行前后自动记录镜像、注册分支、加全局锁。

### 3. AT 的隔离性与脏写

AT 的默认隔离级别是读未提交的效果：

- 写隔离通过全局锁防止两个全局事务同时修改同一行，避免脏写。
- 读隔离默认不阻塞普通查询，可能读到其他全局事务尚未提交的数据。

如果业务要求读已提交，可以使用 `@GlobalLock` 配合 `SELECT ... FOR UPDATE`，让查询也参与全局锁，代价是并发下降。

AT 的全局锁只能约束也走 Seata 的事务。第三方系统直接改数据库，绕过了 Seata，就可能出现脏写：

```text
全局事务 A 修改了库存，本地已提交，但全局事务还没结束
第三方系统直接 UPDATE 库存
全局事务 A 回滚时，undo_log 发现 after image 和当前数据不一致
→ 无法安全回滚，只能告警或人工处理
```

应对方式是所有写操作都走 Seata 管理的数据源。必须并存的第三方写，使用 `@GlobalLock` 加 `SELECT ... FOR UPDATE` 缩小窗口，关键业务再加版本号或状态机。

### 4. AT 与 XA 的区别

| 维度 | XA | AT |
| ---- | ---- | ---- |
| 一致性 | 强一致 | 最终一致 |
| 事务资源 | 数据库 XA 事务 | 业务 SQL + undo_log |
| 锁 | 数据库锁一直持有到第二阶段 | 本地事务提交后释放本地锁，靠全局锁防脏写 |
| 性能 | 较低 | 较高 |
| 业务侵入 | 低 | 低 |
| 额外表 | 不需要 | 每个库需要 `undo_log` |
| 适用场景 | 强一致、低并发、短事务 | 大多数互联网业务 |

### 5. hmall 当前是什么模式

从代码看，`hmall` 走的是 AT 的典型接入方式。三个服务都引入了 Seata 依赖，`bootstrap.yaml` 都加载了 `shared-seata.yaml`，`createOrder()` 使用了 `@GlobalTransactional`，代码里没有显式配置 `data-source-proxy-mode: XA`。Seata 的默认数据源代理模式是 AT。

但仓库里看不到 Nacos 上 `shared-seata.yaml` 的实际内容，也看不到 TC 是否在运行、业务库是否都建了 `undo_log`、跨库回滚是否跑通。所以“当前运行实例确实使用 AT”还需要确认。可以按下面的顺序核对：

1. 查 Nacos 的 `shared-seata.yaml` 有没有 `seata.data-source-proxy-mode`。
2. 看服务启动日志里的数据源代理类型。
3. 查业务库 `undo_log` 是否有本次全局事务的记录。
4. 跑一次 `createOrder()` 的异常分支，确认订单、购物车、库存是否都回滚。

在这四步完成之前，只能说“代码按 AT 方式接入”，不能说“已经验证 AT 回滚成功”。

## 六、TCC

### 1. 三个阶段

| 阶段 | 做什么 | 例子：扣库存 |
| ---- | ---- | ---- |
| Try | 检查并预留资源 | 冻结 10 件库存 |
| Confirm | 确认使用预留资源 | 冻结转扣减 |
| Cancel | 释放预留资源 | 解冻 10 件 |

Try 成功不代表业务完成，只代表资源预留成功，Confirm 才是真正提交。

### 2. 代码形态

```java
@LocalTCC
public interface StockTccService {

    @TwoPhaseBusinessAction(
        name = "deductStock",
        commitMethod = "confirm",
        rollbackMethod = "cancel"
    )
    boolean tryDeduct(
        @BusinessActionContextParameter(paramName = "itemId") Long itemId,
        @BusinessActionContextParameter(paramName = "num") Integer num
    );

    boolean confirm(BusinessActionContext context);

    boolean cancel(BusinessActionContext context);
}
```

Try 里通常要写一张资源预留表或事务控制表，记录冻结了多少、属于哪个 XID。

### 3. 空回滚、悬挂和幂等

#### 空回滚

Try 还没执行或执行失败，TC 因为超时等原因发来了 Cancel。Cancel 不能报错，否则 TC 会一直重试。

处理方式：Cancel 先查事务控制表，如果没有 Try 记录，就插入一条“已取消”记录并返回成功。

#### 事务悬挂

Cancel 先到，Try 后到。如果 Try 不检查状态，就会在 Cancel 之后又冻结资源，形成悬挂。

处理方式：Try 执行前先查事务控制表，如果已经是“已取消”，直接拒绝或返回成功，不再预留资源。

#### 幂等

Confirm 和 Cancel 都可能被 TC 重试多次，必须保证重复执行结果一致。常用做法：

- 用 XID 加分支 ID 做唯一键。
- 每次操作先查状态，已处理就直接返回成功。
- 更新状态时带条件，例如 `WHERE status = 'TRYING'`。

### 4. 优缺点

| 优点 | 缺点 |
| ---- | ---- |
| 一阶段完成直接提交事务，释放数据库资源，性能好 | 业务侵入大，要写 Try、Confirm、Cancel 三个方法 |
| 不依赖数据库全局锁，也不需要生成快照 | 软状态，事务是最终一致 |
| 可以用于非事务型数据库、缓存、MQ、第三方接口 | 要处理 Confirm/Cancel 失败、幂等、空回滚和悬挂 |

TCC 常见于库存、账户、优惠券、支付等资源型业务。

## 七、SAGA

SAGA 把一个长事务拆成一系列本地事务，每个本地事务都有对应的补偿操作：

```text
T1 → T2 → T3 → T4
失败时反向执行：
C3 → C2 → C1
```

特点：

- 适合流程长、参与方多、无法长时间持锁的业务，例如旅行预订、订单履约。
- 没有全局锁，隔离性弱，中间状态对外可见。
- 补偿操作必须幂等，并且要能处理补偿失败。
- Seata 提供 Saga 状态机模式，用 JSON 定义流程和补偿。

短事务、强一致、资源型业务优先 AT 或 TCC。长流程、多个外部系统、补偿可定义时再考虑 SAGA。

## 八、选型与本地代码问题

### 1. 怎么选

| 模式 | 一致性 | 性能 | 业务侵入 | 适用场景 |
| ---- | ---- | ---- | ---- | ---- |
| XA | 强一致 | 低 | 低 | 强一致、低并发、短事务 |
| AT | 最终一致 | 较高 | 低 | 大多数基于关系型数据库的业务 |
| TCC | 最终一致 | 高 | 高 | 高并发、资源预留、可写补偿 |
| SAGA | 最终一致 | 高 | 中 | 长流程、多参与方、外部系统 |

选型顺序可以简单记成：

1. 能不用分布式事务就不用，先拆小事务、做本地事务。
2. 关系型数据库、短事务、想少改代码，选 AT。
3. 高并发、资源型业务、能接受写补偿，选 TCC。
4. 必须强一致、并发不高，选 XA。
5. 长流程、跨多个外部系统，选 SAGA。

### 2. `deductStock` 吞异常

`ItemServiceImpl.deductStock()` 里捕获异常后直接 `return`：

```java
try {
    r = executeBatch(items, (sqlSession, entity) -> sqlSession.update(sqlStatement, entity));
} catch (Exception e) {
    log.error("更新库存异常", e);
    return;
}
```

分支事务可能被当成成功，全局事务继续提交，结果是订单成功、库存没扣。正确做法是记录日志后抛出，让 Seata 收到失败并触发全局回滚。

### 3. 只有 `@GlobalTransactional`，本地多表原子性还不够

`createOrder()` 只加了 `@GlobalTransactional`。全局事务负责协调多个服务，但 `order` 和 `order_detail` 的本地多表写入，最好还是由 `@Transactional` 保证本地原子性：

```java
@GlobalTransactional
@Transactional(rollbackFor = Exception.class)
public Long createOrder(OrderFormDTO orderFormDTO) {
    // 本地多表写 + 远程调用
}
```

更稳妥的做法是把本地写操作收拢到一个带 `@Transactional` 的本地服务方法里，避免两个事务拦截器的执行顺序带来意外。

### 4. `int i = 1 / 0` 只是测试代码

这行是课程里用来验证回滚的，生产代码必须删掉。类似的还有 `Thread.sleep(500)`，都是实验用的延迟。

### 5. 远程调用要有超时

全局事务里调用 Feign，如果下游一直不返回，全局事务会一直挂着，全局锁和数据库连接都释放不了。要给 Feign 配 connect/read timeout，并给全局事务配超时：

```java
@GlobalTransactional(timeoutMills = 30000, rollbackFor = Exception.class)
```

超时后 TC 会触发回滚，但业务要能处理“回滚也可能失败”的情况。

### 6. 下单接口要考虑幂等

用户重复点击、网络重试、网关重试都可能让 `createOrder` 执行多次。分布式事务只保证一次全局事务内的一致性，不保证只下一单。常见做法：

- 前端传请求令牌，服务端用 Redis 做一次性校验。
- 订单号用业务唯一键，数据库加唯一索引。
- 支付回调按业务订单号幂等处理。

### 7. TC 不能是单点

本地学习环境一个 TC 就够了。生产环境要考虑 TC 集群、Nacos 注册、数据库存储、监控和故障恢复。TC 挂了，全局事务的提交和回滚都会受影响。

### 8. `undo_log` 要清理

AT 的 `undo_log` 会持续增长。Seata Server 侧有 `log-save-days`、`log-delete-period` 等配置，业务库也要有清理策略，避免磁盘被撑满。

### 9. 读隔离要单独考虑

AT 默认不阻塞普通查询，可能读到其他全局事务的中间状态。对读已提交有要求的查询，使用 `@GlobalLock` 加 `SELECT ... FOR UPDATE`，并评估并发影响。

## 九、面试题

### 1. 什么是分布式事务？你们项目怎么解决？

分布式事务是一组跨服务、跨数据库的操作需要整体成功或整体回滚。`hmall` 的下单链路同时写订单库、删购物车、扣库存，本地事务管不了三个库，所以引入 Seata。入口方法加 `@GlobalTransactional`，TC 协调各分支提交或回滚。代码按 AT 方式接入，各业务库需要 `undo_log` 支持回滚，实际是否生效还要结合 Nacos 配置和回滚测试确认。

### 2. XA 模式和 AT 模式各有哪些优缺点？什么是 TCC 模式，TCC 适用于什么场景？

XA 基于数据库两阶段提交，强一致，但两阶段持锁、并发低，适合强一致、低并发、短事务。AT 通过 `undo_log` 和全局锁实现最终一致，性能比 XA 好，业务侵入小，适合大多数关系型数据库业务。TCC 把每个分支拆成 Try、Confirm、Cancel，通过资源预留和补偿实现最终一致，适合高并发、需要精确控制资源、参与方包含缓存或第三方接口的场景。

### 3. 什么是 CAP 定理，什么是 BASE 理论？

CAP 指一致性、可用性、分区容错，网络分区客观存在时只能在 C 和 A 之间取舍。BASE 是基本可用、软状态、最终一致，用短暂不一致换可用性，通过重试、补偿和对账达到最终一致。

### 4. TCC 模式的每个阶段是做什么的？

Try 做资源检查和预留，Confirm 确认使用预留资源并完成业务提交，Cancel 释放预留资源。Try 成功只代表资源预留成功，Confirm 才是真正提交。

### 5. TCC 的优点是什么？

一阶段完成直接提交事务，释放数据库资源，性能好。相比 AT 不生成快照、不使用全局锁，性能更强。它依赖补偿操作而不是数据库事务，可以用于非事务型数据库、缓存、MQ 和第三方接口。

### 6. TCC 的缺点是什么？

代码侵入大，要人为编写 Try、Confirm、Cancel 三个接口。事务是软状态、最终一致。还要处理 Confirm 和 Cancel 失败、幂等、空回滚和事务悬挂，测试成本高。

### 7. 什么时候用 AT，什么时候用 TCC？你们项目用的什么？

业务逻辑简单、希望代码侵入小、参与者都是关系型数据库时用 AT。业务逻辑复杂、需要精确控制资源释放和预留、对性能要求高、参与者包含非数据库资源时用 TCC。`hmall` 的代码按 AT 方式接入，实际运行模式还要结合 Nacos 配置和回滚测试确认。

### 8. 空回滚和事务悬挂是什么？

空回滚是 Try 没执行或执行失败，Cancel 先到了，这时 Cancel 不能做真正的回滚，插入一条取消记录后返回成功即可。事务悬挂是 Cancel 先到、Try 后到，Try 必须检查事务控制表，发现已经取消就直接返回，不能再预留资源。

## 十、小结

本地事务保证一个库的原子性，Seata 保证跨库链路的整体提交或回滚。AT 适合大多数关系型数据库业务，TCC 适合高并发和资源预留，XA 适合强一致低并发，SAGA 适合长流程。

落地时重点检查：全局事务入口是否在最外层，每个业务库是否有 `undo_log`，本地多表写是否有 `@Transactional`，远程调用是否有超时和 XID 透传，分支失败是否会被吞异常，下单接口是否幂等，TC 是否高可用，`undo_log` 是否有清理策略。
