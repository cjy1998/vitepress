+++
aliases = ["/server/java/base/Maven.html", "/server/java/base/Maven/"]
title = "Maven"
date = "2026-11-24"
original = false
copyright = false
hiddenInHomeList = false
tags = ["后端", "Java", "Maven"]
+++

# Maven

> 基础知识待补充。本文先记录一次完整的实战：单体项目改造为 Maven 多模块工程。

## 单体项目改造为 Maven 多模块工程

改造动机：项目从单一业务走向多业务模块（例如主业务之外还要加新的业务线），单体结构无法支撑模块边界管理时，就需要拆成多模块。

目标结构示例：

```text
demo/
├── pom.xml                # 聚合器：packaging=pom，只管版本和聚合
├── demo-common/           # 常量、异常、统一返回（全模块共享）
├── demo-domain/           # DO / DTO / VO（被业务模块共享）
└── demo-web/              # 启动模块：配置、controller、mapper、service、资源文件
```

依赖方向：`web → domain → common`，未来业务模块与 web 平行、同样依赖 domain/common。

### 阶段一：设计（动代码之前）

#### 第 0 步：先提交一次基线快照

改造是大规模结构手术，动手前让仓库处于干净可回退状态。不是 git 仓库先 `git init`。

为什么放在第一步而不是收尾：改到一半发现方向错了，快照是唯一的退路。

#### 第 1 步：画依赖方向图，定模块边界

- 画出模块和依赖箭头，确定每个模块的职责，一句话说不清的边界先不拆。
- 两条铁律：**箭头只指向底层、禁止循环依赖**；**common 只放 ≥2 个模块都用的东西**，只被一个模块用的代码留在那个模块里（过早抽 common 是最常见的过度设计）。

### 阶段二：搭骨架

#### 第 2 步：根 pom 改为聚合器

- `<packaging>pom</packaging>`，`<modules>` 列出子模块（顺序无所谓，Maven 按依赖自动排序）。
- 所有带版本的依赖收进 `<dependencyManagement>`（含 BOM import）；**根的 `<dependencies>` 清空**。
- **内部模块引用也在 dependencyManagement 里用 `${project.version}` 收口**，子模块引用时不用写版本——将来整体升版本只改根一处。
- 插件同理：版本和默认配置进 `<pluginManagement>`，根的 `<plugins>` 只留真正所有模块都要执行且无害的（如 compiler 注解处理器配置）。

根 pom 关键结构：

```xml
<groupId>com.example</groupId>
<artifactId>demo</artifactId>
<version>0.0.1-SNAPSHOT</version>
<packaging>pom</packaging>

<modules>
    <module>demo-common</module>
    <module>demo-domain</module>
    <module>demo-web</module>
</modules>

<dependencyManagement>
    <dependencies>
        <!-- 内部模块版本收口 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>demo-common</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>demo-domain</artifactId>
            <version>${project.version}</version>
        </dependency>
        <!-- 三方带版本的依赖、BOM import 也收在这里 -->
    </dependencies>
</dependencyManagement>
```

#### 第 3 步：子模块 pom 最小依赖

- `<parent>` 指向根；按**本模块实际用到的**声明依赖，不多不少——这就是模块边界的物理形态。
- `spring-boot-maven-plugin`（repackage）只在有 main class 的启动模块声明，版本和 repackage 绑定由 `spring-boot-starter-parent` 管理，不用写。
- 产物大小是边界健康度的直观指标：启动模块 fat jar 百 MB 级，library 模块应该是几 KB～几十 KB 的普通 jar。

启动模块的插件声明（版本、executions 都不用写）：

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <configuration>
                <excludes>
                    <!-- lombok 是纯编译期工具，不打进 fat jar -->
                    <exclude>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                    </exclude>
                </excludes>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### 阶段三：搬移（从底层往上）

#### 第 4 步：按依赖方向搬代码，每层构建一次

- 顺序：最底层模块开始（common → pojo → server），搬一层 `mvnw package` 验一层，不要一口气搬完再编译。
- 改包名时**必须全仓搜全限定名**：不只 .java 的 import，还有 MyBatis XML 的 `namespace`/`resultType`、logback 配置、`spring.factories`、反射字符串——这些编译器不检查，运行期才爆。
- 测试类跟着被测代码走；`@SpringBootTest` 上下文测试跟启动类走。

#### 第 5 步：搬资源，核对 classpath 路径

- `application*.yaml`、`db/migration`、mapper XML 跟启动模块走。
- 核对 `mybatis.mapper-locations`、`flyway.locations` 等配置的路径仍能对上；将来资源分散多模块时改用 `classpath*:` 通配。
- 环境文件（.env 等）不参与构建，但**它的读取路径随启动方式绑定**——搬到新位置后，IDEA（EnvFile 插件/环境变量配置）和终端启动脚本都要同步指向新路径。

#### 第 6 步：组件扫描确认

`@SpringBootApplication` 默认扫启动类所在包及子包。启动类包比业务代码浅就不用动；深了要 `scanBasePackages` 或调整启动类位置。

### 阶段四：验证

#### 第 7 步：构建验证

- `./mvnw clean package`：全部模块绿，启动模块产出 fat jar、其余产出普通 jar。
- 单模块加速命令：`./mvnw -pl <module> -am package`（`-am` 连依赖模块一起构建，缺了会因仓库里没有旧构件而失败）。

#### 第 8 步：运行回归

- 起服务（注意端口避让），跑接口冒烟：登录态接口、鉴权拦截、swagger/health、核心业务只读接口、缓存/会话读写。
- 回归要对照改造前的行为基线，而不是"没报错就行"。
- 前端/调用方联调一次，确认对它们零感知。
- 运行报错先区分**结构问题**（MyBatis binding、bean 找不到、配置注入失败）和**环境问题**（.env 没注入、端口冲突）——多模块改造只引入前者，别把后者误诊成拆坏了。

一个有用的判断技巧：登录接口给错密码，返回干净的"邮箱或密码错误"（400 业务码）而不是 500，就证明请求走完了拦截器 → controller → service → MyBatis XML → MySQL 的完整链路——XML 包名错了这里会直接 500。

### 阶段五：收尾

#### 第 9 步：清理

- 删根目录旧 `src/` 和过时文档（此刻有第 0 步的快照兜底）。
- IDEA：Maven 面板 reload、Run Configuration 切到启动模块的主类、确认旧源目录不再被索引。

#### 第 10 步：文档与里程碑

- README 补模块结构图（职责 + 依赖方向）。
- 提交"多模块基线"作为后续新模块的起点。

## 坑清单（实战验证过）

1. **根 `<dependencies>` 会被所有子模块无条件继承**——重依赖堆根 pom 等于模块边界名存实亡。版本归 `dependencyManagement`，声明归子模块。
2. **`<plugins>` 同样被子模块继承**：spring-boot-maven-plugin 放根里，library 模块 repackage 报 `Unable to find main class`。`<pluginManagement>` 只登记版本和配置、不生效，子模块自己声明才执行。
3. **内部模块依赖不写版本必须有人在 dependencyManagement 里管**，Maven 不会"猜"它跟 parent 同版本。
4. **包名改动要搜的不止 .java**：mapper XML 里的 namespace/resultType 编译期不报错、启动才爆。
5. **.env 的注入随启动方式走**，不随工程结构走——Boot 不原生读 .env，IDEA 要 EnvFile 插件，终端要 `set -a; . .env; set +a`。搬了位置两条启动路都要同步改。
6. **`annotationProcessorPaths` 必须显式写版本**：IDEA 导入时不回退 dependencyManagement，缺版本注解处理器静默失效（生成 `lombok-unknown.jar`，`@Data` 的 getter 全部"找不到符号"）。

## 核心机制速查

| 配置 | 语义 |
| --- | --- |
| 根 pom `<packaging>pom</packaging>` | 聚合器，无代码，只管版本和子模块列表 |
| `<dependencies>` | 实际引入，**被子模块无条件继承** |
| `<dependencyManagement>` | 只统一版本，子模块不声明就不引入 |
| `<plugins>` | 实际执行，**被子模块无条件继承** |
| `<pluginManagement>` | 只登记插件版本/配置，子模块声明才生效 |
| `${project.version}` | 当前 pom 自身版本，内部模块引用收口用 |
| `mvnw -pl <module> -am package` | 只构建指定模块及其依赖 |
