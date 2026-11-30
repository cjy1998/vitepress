+++
aliases = ["/posts/server-java-springboot-task/"]
title = "Spring Task 定时任务使用总结"
date = "2026-11-16"
original = false
copyright = false
hiddenInHomeList = false
tags = ["后端", "Java", "Spring Boot"]
+++


# Spring Task 定时任务使用总结

Spring Task 是 Spring Framework 自带的轻量调度方案，`@EnableScheduling` + `@Scheduled` 就能跑，不需要额外中间件。

它的定位很明确：**应用内的简单定时任务**。多实例协调、动态改 cron、失败重试、分片、可视化这些能力，企业里通常直接上 XXL-Job，而不是在 Spring Task 上继续堆功能。

## 一、企业里的真实使用情况

| 用法 | 常见度 | 实际情况 |
| --- | --- | --- |
| `@Scheduled` 基础任务 | 很高 | 缓存刷新、临时文件清理、报表、数据同步、补偿任务 |
| 自定义线程池 | 高 | 多数只是把 `pool.size` 调到 4-8，或定义一个 `ThreadPoolTaskScheduler` |
| 集群防重复执行 | 高 | 单实例开关、ShedLock、Redis 锁，或者直接换 XXL-Job |
| 编程式调度/动态任务 | 低 | 需要运行时增删改任务时，基本都用 XXL-Job / PowerJob |
| 事务、测试、优雅停机 | 中 | 知道即可，按项目需要处理，不需要复杂封装 |

一句话选型：

- 单机、任务少、不需要人工管理 → Spring Task；
- 多实例、任务多、需要动态配置/重试/告警/分片 → XXL-Job。

## 二、快速开始

Spring Boot 项目不需要额外依赖，`spring-boot-starter` 已经包含 `spring-context`。

开启调度：

```java
@Configuration
@EnableScheduling
public class SchedulingConfig {
}
```

写任务：

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class ReportTask {

    private final ReportService reportService;

    @Scheduled(cron = "0 0 2 * * *", zone = "Asia/Shanghai")
    public void generateDailyReport() {
        log.info("开始生成日报");
        reportService.generateDailyReport();
    }
}
```

`@Scheduled` 方法的限制：

- 必须是 Spring Bean 中的方法；
- 不能有参数，返回值应为 `void`；
- 用 `public`，不要用 `private`、`static`；
- `cron`、`fixedRate`、`fixedDelay` 只能选一个。

## 三、三种触发方式

### 1. fixedRate

以上一次**开始时间**为基准：

```java
@Scheduled(fixedRate = 5000)
public void runEvery5Seconds() {
}
```

任务耗时超过周期时，不会并发，但会背靠背补跑：

```text
周期 3 秒，任务执行 5 秒：
0s ──5s──> 5s 立即开始下一次 ──5s──> 10s 立即开始下一次
```

所以只适合耗时稳定、明显小于周期的任务。耗时不可控就用 `fixedDelay`。

### 2. fixedDelay

以上一次**结束时间**为基准：

```java
@Scheduled(fixedDelay = 5000)
public void runAfterPreviousFinished() {
}
```

业务任务建议默认用这个，不会因为一次执行变慢而堆积。

### 3. cron

按日历时间触发，适合「每天 2 点」「每月 1 号」：

```java
@Scheduled(cron = "0 0 2 * * *", zone = "Asia/Shanghai")
public void runAtTwoEveryDay() {
}
```

`zone` 建议显式指定。不写时用 JVM 默认时区，容器里通常是 UTC。

### 对比

| 方式 | 计时基准 | 超时后的行为 | 适用场景 |
| --- | --- | --- | --- |
| `fixedRate` | 上次开始时间 | 不并发，背靠背补跑 | 固定节拍、耗时稳定 |
| `fixedDelay` | 上次结束时间 | 自然顺延 | 大多数业务任务 |
| `cron` | 日历时间 | 按 cron 重新计算 | 指定时刻执行 |

## 四、Cron 表达式

Spring 是 **6 段式**，第一位是秒：

```text
秒  分  时  日  月  周
```

| 字段 | 允许值 | 说明 |
| --- | --- | --- |
| 秒 | `0-59` | |
| 分 | `0-59` | |
| 时 | `0-23` | |
| 日 | `1-31` | 支持 `?`、`L`、`W` |
| 月 | `1-12` 或 `JAN-DEC` | |
| 周 | `0-7` 或 `SUN-SAT` | `0`、`7` 都是周日 |

常用示例：

| 表达式 | 含义 |
| --- | --- |
| `0 0 2 * * *` | 每天 02:00 |
| `0 0/30 * * * *` | 每 30 分钟 |
| `0 0 9 * * MON-FRI` | 工作日 09:00 |
| `0 0 0 1 * *` | 每月 1 日 00:00 |
| `0 0 2 L * *` | 每月最后一天 02:00 |
| `0 0 2 * * MON#2` | 每月第二个周一 02:00 |

几个注意点：

- **不是 Linux 的 5 段式**，少写秒字段会直接解析失败；
- 不支持 Quartz 的第 7 段「年」；
- 「日」和「周」都写具体值时是 AND 关系，通常把其中一个写成 `?`；
- `cron` 和 `initialDelay` 不能同时使用，首次执行时间直接写进 cron；
- 支持 `@daily`、`@hourly` 等宏。

实际项目把 cron 放到配置：

```yaml
app:
  task:
    report-cron: "0 0 2 * * *"
```

```java
@Scheduled(cron = "${app.task.report-cron:0 0 2 * * *}", zone = "Asia/Shanghai")
public void generateDailyReport() {
}
```

`cron = "-"` 可以禁用任务。

## 五、线程池：上线前一定要改

没有自定义 `TaskScheduler` 时，Spring 默认只用一个线程；Spring Boot 自动配置的 `ThreadPoolTaskScheduler`，`spring.task.scheduling.pool.size` 默认也是 `1`。

结果是所有任务串行。一个任务跑 30 秒，其他任务全部排队。

最常见的两种改法：

```yaml
spring:
  task:
    scheduling:
      pool:
        size: 4
      thread-name-prefix: scheduling-
      shutdown:
        await-termination: true
        await-termination-period: 30s
```

或者自己定义一个 Bean：

```java
@Bean(name = "taskScheduler")
public ThreadPoolTaskScheduler taskScheduler() {
    ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
    scheduler.setPoolSize(4);
    scheduler.setThreadNamePrefix("scheduling-");
    scheduler.setWaitForTasksToCompleteOnShutdown(true);
    scheduler.setAwaitTerminationSeconds(30);
    return scheduler;
}
```

线程数按任务类型调整即可，不需要过度设计。多个调度器按业务隔离属于小众场景，任务真的很多、互相影响明显时再拆。

如果任务耗时长，可以加 `@Async` 让调度线程只负责触发（需要自行定义 `bizExecutor` 并开启 `@EnableAsync`）：

```java
@Scheduled(fixedDelay = 1000)
@Async("bizExecutor")
public void syncOrders() {
}
```

注意 `@Async` 方法必须是 `public`、通过代理调用；并发执行后要自己保证幂等。

## 六、集群：别让任务跑 N 遍

Spring Task 没有集群协调，每个实例都会加载 `@Scheduled`。3 个 Pod 就是 3 次执行。

企业里常见的三种处理：

| 方案 | 做法 | 适用情况 |
| --- | --- | --- |
| 单实例开关 | 只在一个实例开启调度，其他实例关闭 | 任务少、能接受单点 |
| ShedLock | 用数据库/Redis 锁保证同一时间只有一个节点执行 | 不想引入调度中心 |
| XXL-Job | 调度中心统一派发 | 任务多、要可视化/重试/告警 |

单实例开关最省事：

```yaml
app:
  scheduling:
    enabled: true
```

```java
@Configuration
@EnableScheduling
@ConditionalOnProperty(name = "app.scheduling.enabled", havingValue = "true")
public class SchedulingConfig {
}
```

其他实例不配这个属性，或者显式配成 `false`。

ShedLock 适合「留在一个应用里解决问题」。依赖 `shedlock-spring` 和 `shedlock-provider-jdbc-template`（版本保持一致，ShedLock 不在 Spring Boot BOM 里），并配合 `@EnableScheduling` 使用。

```sql
CREATE TABLE shedlock (
    name       VARCHAR(64)  NOT NULL,
    lock_until TIMESTAMP(3) NOT NULL,
    locked_at  TIMESTAMP(3) NOT NULL,
    locked_by  VARCHAR(255) NOT NULL,
    PRIMARY KEY (name)
);
```

```java
@Configuration
@EnableSchedulerLock(defaultLockAtMostFor = "PT10M")
public class ShedLockConfig {

    @Bean
    public LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(
                JdbcTemplateLockProvider.Configuration.builder()
                        .withJdbcTemplate(new JdbcTemplate(dataSource))
                        .usingDbTime()
                        .build()
        );
    }
}
```

```java
@Scheduled(cron = "0 0 2 * * *", zone = "Asia/Shanghai")
@SchedulerLock(name = "generateDailyReport", lockAtMostFor = "PT5M")
public void generateDailyReport() {
}
```

`lockAtMostFor` 要大于任务最长执行时间。`@SchedulerLock` 依赖 AOP，方法必须是 `public`。

ShedLock 只保证「不并发执行」，不负责调度、重试、告警。任务再多、要求再高，就该换 XXL-Job 了。

## 七、动态任务：多数项目不需要

`@Scheduled` 的 cron 是静态的，改配置后需要重启。多数企业能接受这一点，因为改 cron 通常跟着发版走。

需要运行时新增、取消、修改任务时，优先用 XXL-Job 的控制台，而不是自己写一套任务管理。

如果只是想在代码里动态注册，可以直接用 `TaskScheduler`：

```java
ScheduledFuture<?> future = taskScheduler.schedule(
        () -> orderTask.execute(taskId),
        new CronTrigger("0 0/10 * * * *", ZoneId.of("Asia/Shanghai"))
);

future.cancel(false);   // 取消后续调度，不打断正在执行的任务
```

但像「从数据库读 cron、每次触发重新计算、配套管理页面和日志」这种完整方案，已经是一个小调度平台了。除非团队就是做基础设施，否则不建议在业务项目里自己造。

## 八、生产上还要注意什么

**优雅停机**：开启 `await-termination`，K8s 的 `terminationGracePeriodSeconds` 要大于等待时间，避免任务执行到一半被 kill。

**异常处理**：`@Scheduled` 方法抛异常时，Spring 默认会记录日志并继续下一次调度，不会自动停止。但「继续跑」不等于「没问题」，任务入口还是要 try/catch 并接告警。

**事务**：`@Scheduled` 方法可以加 `@Transactional`，调度器是通过代理调用的，事务能生效。但方法必须是 `public`，同类自调用无效。批量任务建议分页 + 每批一个事务，不要包一个大事务。

**日志**：至少记录任务开始、结束、处理条数、耗时和异常。出了问题能直接定位，比任何调度框架都重要。

## 九、常见坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 任务互相排队 | 默认只有 1 个调度线程 | 调整 `pool.size` |
| 配了每 3 秒，实际一直在跑 | `fixedRate` 背靠背补跑 | 改 `fixedDelay` 或加 `@Async` |
| 3 个实例执行 3 次 | 每个实例都会加载任务 | 单实例开关、ShedLock 或 XXL-Job |
| 启动报 cron 解析失败 | 写成了 Linux 的 5 段式 | 改成 6 段式，第一位是秒 |
| 每天 2 点实际 10 点跑 | JVM 时区是 UTC | 显式写 `zone` |
| cron 配 `initialDelay` 启动失败 | 两者不能同时使用 | 首次执行时间写进 cron |
| 方法没有被调度 | 有参数、`private`，或类不是 Bean | 改成无参 `public` 方法 |
| 改 cron 必须重启 | `@Scheduled` 是静态配置 | 接受发版，或换 XXL-Job |
| 发布时任务被 kill | 没有优雅停机 | 开启 `await-termination` |

## 十、结论

Spring Task 不是「缩水版 XXL-Job」，它是应用内的调度能力，优势是简单、零依赖、和 Spring 集成自然。

企业里最常见的组合是：

- 轻量、和业务应用强相关的任务用 Spring Task；
- 核心的、多实例的、需要统一管理的任务用 XXL-Job；
- 不要为了「动态任务」在 Spring Task 上造一套调度平台。

## 参考资料

- [Spring Framework - Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Boot - Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [ShedLock - GitHub](https://github.com/lukas-krecan/ShedLock)
