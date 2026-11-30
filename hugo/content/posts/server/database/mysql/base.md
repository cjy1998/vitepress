+++
aliases = ["/posts/server-database-mysql-base/"]
title = "base"
date = "2026-11-16"
original = false
copyright = false
hiddenInHomeList = false
tags = ["后端", "数据库", "MySQL"]
+++

## SQL 分类

| 分类 | 全称 | 说明 |
|------|------|------|
| DDL | Data Definition Language | 数据定义语言，用来定义数据库对象（数据库、表、字段） |
| DML | Data Manipulation Language | 数据操作语言，用来对数据库表中的数据进行增删改 |
| DQL | Data Query Language | 数据查询语言，用来查询数据库中表的记录 |
| DCL | Data Control Language | 数据控制语言，用来创建数据库用户、控制数据库的访问权限 |

对应到具体语句：

| 分类 | 常见语句 | 作用对象 |
|------|----------|----------|
| DDL | `CREATE` / `ALTER` / `DROP` / `TRUNCATE` | 结构（库、表、字段、索引） |
| DML | `INSERT` / `UPDATE` / `DELETE` | 表中的数据行 |
| DQL | `SELECT` | 表中的数据行（只读） |
| DCL | `CREATE USER` / `GRANT` / `REVOKE` | 用户与权限 |

四类语句速览：

```sql
-- DDL：定义结构
CREATE TABLE emp (id INT PRIMARY KEY, name VARCHAR(20));
ALTER TABLE emp ADD COLUMN salary INT;

-- DML：增删改数据
INSERT INTO emp (id, name) VALUES (1, '张三');
UPDATE emp SET salary = 8000 WHERE id = 1;
DELETE FROM emp WHERE id = 1;

-- DQL：查询数据
SELECT * FROM emp WHERE salary > 5000;

-- DCL：用户与权限
CREATE USER 'dev'@'%' IDENTIFIED BY 'pwd';
GRANT SELECT ON db.* TO 'dev'@'%';
```

### DDL 常用语句示例

DDL 操作的是**结构**而不是数据行。下面以 `company` 库的 `dept` / `emp` 两张表为例，按「库 → 建表 → 改字段/表 → 索引约束 → 删除」串一遍。

**1. 数据库**

```sql
CREATE DATABASE IF NOT EXISTS company
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;

SHOW DATABASES;                    -- 列出所有库
SHOW CREATE DATABASE company;      -- 查看建库语句（字符集、排序规则）
USE company;                       -- 切换当前库

ALTER DATABASE company CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;  -- MySQL 8.0 可用 utf8mb4_0900_ai_ci

-- 危险：删库会连带删除其中所有表，不可回滚。此处仅演示语法，别在下面建表前执行
-- DROP DATABASE IF EXISTS company;
```

**2. 建表：列类型、约束、默认值、注释**

```sql
CREATE TABLE IF NOT EXISTS dept (
  id   INT UNSIGNED PRIMARY KEY AUTO_INCREMENT COMMENT '部门ID',
  name VARCHAR(50) NOT NULL UNIQUE COMMENT '部门名称'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='部门表';

CREATE TABLE IF NOT EXISTS emp (
  id         INT UNSIGNED  PRIMARY KEY AUTO_INCREMENT  COMMENT '员工ID',
  name       VARCHAR(20)   NOT NULL                    COMMENT '姓名',
  salary     DECIMAL(10,2) NOT NULL DEFAULT 0.00       COMMENT '薪资',
  dept_id    INT UNSIGNED                             COMMENT '部门ID',
  created_at DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  CONSTRAINT fk_emp_dept FOREIGN KEY (dept_id) REFERENCES dept(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='员工表';

SHOW TABLES;
DESC emp;                  -- 等价 SHOW COLUMNS FROM emp
SHOW CREATE TABLE emp;     -- 完整建表语句：引擎、字符集、被引擎改写过的约束名
```

**3. 改字段 / 改表**

```sql
ALTER TABLE emp ADD COLUMN phone  VARCHAR(20) DEFAULT NULL COMMENT '手机号' AFTER name;
ALTER TABLE emp ADD COLUMN status TINYINT NOT NULL DEFAULT 1 FIRST;  -- 放到第一列

ALTER TABLE emp MODIFY COLUMN salary DECIMAL(12,2) NOT NULL DEFAULT 0.00;  -- 只改类型/属性
ALTER TABLE emp CHANGE COLUMN phone mobile VARCHAR(30);                    -- 可同时改列名

ALTER TABLE emp DROP COLUMN status;
ALTER TABLE emp RENAME TO employee;        -- 等价 RENAME TABLE emp TO employee
ALTER TABLE employee ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
ALTER TABLE employee AUTO_INCREMENT = 1000;
```

**4. 索引与约束**

```sql
CREATE INDEX idx_emp_name ON employee(name);                     -- 普通索引
ALTER TABLE employee ADD UNIQUE KEY uk_mobile (mobile);          -- 唯一索引
ALTER TABLE employee ADD INDEX idx_dept_salary (dept_id, salary); -- 联合索引

SHOW INDEX FROM employee;
DROP INDEX idx_emp_name ON employee;                 -- 等价 ALTER TABLE employee DROP INDEX idx_emp_name
ALTER TABLE employee DROP FOREIGN KEY fk_emp_dept;
ALTER TABLE employee DROP PRIMARY KEY;              -- 主键列带 AUTO_INCREMENT 时须先 MODIFY 去掉自增
```

**5. 清空 / 删除**

```sql
TRUNCATE TABLE employee;   -- DDL：重建表、重置自增、隐式提交，不能回滚
DROP TABLE IF EXISTS employee;  -- 先删引用别人的子表
DROP TABLE IF EXISTS dept;      -- 再删被引用的父表
```

> 补充与易混淆点：
>
> - **分类口径**：很多教材只分 DDL / DML / DCL 三类，把 `SELECT`（DQL）归到 DML；此外还有图中未列的 **TCL**（`START TRANSACTION` / `COMMIT` / `ROLLBACK`）负责事务控制。
> - **`MODIFY` vs `CHANGE`**：`MODIFY` 只改类型/属性，`CHANGE` 能同时改列名，但必须写「旧名 + 新名」两个列名。
> - **DDL 隐式提交**：`TRUNCATE` / `DROP` / 大部分 `ALTER` 会隐式提交当前事务，之后无法 `ROLLBACK`；要可回滚地清空数据用 DML 的 `DELETE`，但它不会重置自增值。
> - **大表变更**：线上 `ALTER` 可能锁表并耗时很长，MySQL 8.0 部分操作支持 `ALGORITHM=INPLACE`；执行前先用 `SHOW CREATE TABLE` 确认现状。

**记忆点**：DDL 管「结构」、DML 管「数据」、DQL 只「读」、DCL 管「谁能做什么」。

## 多表查询

- **连接查询**：基于表间关联关系进行数据合并
- **子查询（嵌套查询）**：在 SELECT 语句中嵌套另一个 SELECT 语句

### 连接查询细分

#### 内连接（INNER JOIN）

仅返回两表关联字段匹配的**交集**数据。

1. 隐式内连接

```sql
select emp.id,emp.name,dept.name from emp,dept where emp.dept_id = dept.id;
```

2. 显式内连接

```sql
select emp.id,emp.name,dept.name from emp inner join dept on emp.dept_id = dept.id;
```

#### 外连接（OUTER JOIN）

- **左外连接（LEFT OUTER JOIN）**：以左表为基准，返回左表全部数据 + 右表匹配数据（无匹配则补 NULL）
- **右外连接（RIGHT OUTER JOIN）**：以右表为基准，返回右表全部数据 + 左表匹配数据（无匹配则补 NULL）

```sql
# 左外：所有员工 + 部门（没有部门也显示）
select e.id,e.name,d.name as dept_name from emp as e left join dept as d on e.dept_id = d.id;
# 右外：所有部门 + 员工（没有员工也显示）
select e.id,e.name,d.name as dept_name from emp as e right join dept as d on e.dept_id = d.id;
```

### 子查询

SQL 语句中嵌套 select 语句，称为嵌套查询，又称子查询。

```sql
select * from t1 where column1 = (select column1 from t2 ...);
```

子查询外部的语句可以是 insert/update/delete/select 的任何一个，最常见的是 select。

分类：

- 标量子查询：子查询返回的结果为单个值

```sql
# 查询 最早入职 的员工信息
select * from emp where entry_date = (select min(emp.entry_date) from emp);
```

- 列子查询：子查询返回的结果为一行

```sql
# 查询“教研部”和“咨询部”的所有员工信息
select * from emp where dept_id in (SELECT id FROM dept WHERE name IN ('教研部', '咨询部'));
```

- 行子查询：子查询返回的结果为一行

```sql
# 和张三同薪资、同部门，且不是张三本人。
select * from emp where ( salary,dept_id) = (select salary, dept_id from emp where name = '张三') and name != '张三';
```

- 表子查询：子查询返回的结果为多行多列

```sql
-- 获取每个部门中薪资最高的员工信息

-- a. 每个部门中的最高薪资

 select dept_id,max(salary) from emp group by dept_id;

-- b.每个部门中薪资最高的员工信息

select  * from emp e,(select dept_id,max(salary) as max_salary from emp group by dept_id) g where e.dept_id = g.dept_id and e.salary = g.max_salary;

```

## 计算函数

### 聚合函数（常和 GROUP BY 一起用）

| 函数 | 作用 | 示例 |
|------|------|------|
| `COUNT(*)` | 行数（含 NULL） | `COUNT(*)` |
| `COUNT(col)` | 非 NULL 个数 | `COUNT(salary)` |
| `COUNT(DISTINCT col)` | 去重计数 | `COUNT(DISTINCT dept_id)` |
| `SUM(col)` | 求和 | `SUM(salary)` |
| `AVG(col)` | 平均（忽略 NULL） | `AVG(salary)` |
| `MAX(col)` | 最大 | `MAX(salary)` |
| `MIN(col)` | 最小 | `MIN(salary)` |
| `GROUP_CONCAT(col)` | 分组拼接字符串 | `GROUP_CONCAT(name)` |

```sql
SELECT dept_id,
       COUNT(*) AS cnt,
       SUM(salary) AS total,
       AVG(salary) AS avg_sal,
       MAX(salary) AS max_sal,
       MIN(salary) AS min_sal
FROM emp
GROUP BY dept_id;
```

### 数值计算

| 函数 | 作用 | 示例 |
|------|------|------|
| `ABS(x)` | 绝对值 | `ABS(-5)` → 5 |
| `CEIL(x)` / `CEILING(x)` | 向上取整 | `CEIL(3.2)` → 4 |
| `FLOOR(x)` | 向下取整 | `FLOOR(3.8)` → 3 |
| `ROUND(x, n)` | 四舍五入 | `ROUND(3.1415, 2)` → 3.14 |
| `TRUNCATE(x, n)` | 截断小数 | `TRUNCATE(3.189, 2)` → 3.18 |
| `MOD(a, b)` / `a % b` | 取余 | `MOD(10, 3)` → 1 |
| `POW(x, y)` / `POWER` | 幂 | `POW(2, 3)` → 8 |
| `SQRT(x)` | 平方根 | `SQRT(9)` → 3 |
| `GREATEST(a,b,...)` | 多个值取最大 | `GREATEST(1,5,3)` → 5 |
| `LEAST(a,b,...)` | 多个值取最小 | `LEAST(1,5,3)` → 1 |

> `MAX/MIN` 是**聚合**（多行一列）；`GREATEST/LEAST` 是**同行多列/多值**比较。

### 字符串

| 函数 | 作用 |
|------|------|
| `CONCAT(a,b)` | 拼接 |
| `LENGTH(s)` / `CHAR_LENGTH(s)` | 字节长 / 字符长 |
| `UPPER` / `LOWER` | 大小写 |
| `SUBSTRING(s, pos, len)` | 截取 |
| `REPLACE(s, from, to)` | 替换 |
| `TRIM(s)` | 去首尾空格 |

### 日期时间

| 函数 | 作用 |
|------|------|
| `NOW()` / `CURDATE()` / `CURTIME()` | 当前日期时间 / 日期 / 时间 |
| `DATE_ADD(d, INTERVAL n DAY)` | 加时间 |
| `DATE_SUB(d, INTERVAL n MONTH)` | 减时间 |
| `DATEDIFF(d1, d2)` | 相差天数 |
| `YEAR` / `MONTH` / `DAY` | 取年/月/日 |
| `DATE_FORMAT(d, '%Y-%m-%d')` | 格式化 |

### 条件 / 空值

| 函数 | 作用 | 示例 |
|------|------|------|
| `IF(cond, a, b)` | 三元 | `IF(salary>10000,'高','低')` |
| `IFNULL(a, b)` | a 为 NULL 用 b | `IFNULL(salary, 0)` |
| `COALESCE(a,b,c)` | 第一个非 NULL | `COALESCE(phone, '无')` |
| `CASE WHEN ... END` | 多分支 | 见下 |

```sql
SELECT name,
       CASE
         WHEN salary >= 15000 THEN '高'
         WHEN salary >= 10000 THEN '中'
         ELSE '低'
       END AS level
FROM emp;
```

```sql
-- CASE 简单形式 + GROUP BY：把 job 编码翻译成职位名，并统计各职位人数
SELECT CASE job
         WHEN 1 THEN '班主任'
         WHEN 2 THEN '讲师'
         WHEN 3 THEN '学工主管'
         WHEN 4 THEN '教研主管'
         ELSE '其他'
       END AS pos,
       COUNT(*) AS num
FROM emp
GROUP BY job;
```

> `CASE` 有两种写法：`CASE 表达式 WHEN 值 THEN ...`（简单形式，判断相等）与 `CASE WHEN 条件 THEN ...`（搜索形式，判断布尔条件），上例可改写为 `CASE WHEN job = 1 THEN '班主任' ...`。
>
> `GROUP BY job` 分组后 `COUNT(*)` 统计每组人数；SELECT 中除了聚合函数外，只能出现分组列（job 经 CASE 转换后别名 pos）。

### 练习示例

```sql
-- 全表
SELECT COUNT(*), AVG(salary), MAX(salary), MIN(salary), SUM(salary) FROM emp;

-- 按部门
SELECT d.name, COUNT(e.id), ROUND(AVG(e.salary), 2)
FROM dept d
LEFT JOIN emp e ON e.dept_id = d.id
GROUP BY d.id, d.name;

-- 高于平均薪资
SELECT * FROM emp
WHERE salary > (SELECT AVG(salary) FROM emp);
```

**记忆点**：`SUM/AVG/COUNT/MAX/MIN` = 聚合；`ROUND/CEIL/FLOOR` = 单行计算；`GROUP BY` 后才能 `SELECT` 非聚合列。
