---
title: "MySQL 索引与事务 — B+树、回表与隔离级别"
type: resource
tags: [csharp, mysql, 数据库, 面试]
created: "2026-12-08"
updated: "2026-12-08"
status: active
summary: "InnoDB 为什么用 B+ 树（矮胖、范围查询友好、叶子双向链）；聚簇索引叶子存整行 vs 二级索引叶子存主键 → 回表与覆盖索引；联合索引最左前缀与失效场景；ACID 靠 undo/redo log、锁 + MVCC；四隔离级别与脏读/不可重复读/幻读；InnoDB RR 用 MVCC（快照读）+ Next-Key Lock（当前读）压幻读；对照 MySQLConnectionMgr 手算 lastID+1 的并发竞态"
source: "unitykit《数据库与存储》面试题；xirain《数据库面试题 — 从索引原理到分布式存储的深度问答》；OfferGo《SQL与数据库面试全指南》"
related: ["[[MySQL 数据访问 — MySqlConnector 连接池与参数化查询]]", "[[List Capacity 与 Count — 环形索引的经典误用]]"]
---

# MySQL 索引与事务 — B+树、回表与隔离级别

> 2026-12-08 Day 79 的 S1 / S3（都是空白）讲透后归档。这是「客户端 → 服务端」扩张后的第一组数据库基础笔记；连接池/参数化/`lastID+1` 的代码侧问题见 [[MySQL 数据访问 — MySqlConnector 连接池与参数化查询]]，本篇讲**索引与事务的原理**。

## 一、为什么是 B+ 树

### 1.1 结构

- **非叶子节点只存键（+ 指针），不存数据行** → 一个页能塞下更多键 → 树更矮胖 → 磁盘 IO 次数少（InnoDB 页默认 16 KB，三层 B+ 树可索引千万级行）。
- **所有数据都在叶子节点**，叶子之间用**双向链表**串起来 → 范围查询 `where id between 10 and 100` 定位到起点后顺着链表扫，不用回溯。
- 查询任何一条记录，**路径长度相同** → 性能稳定。

### 1.2 为什么不是 B 树 / 哈希索引

| 候选 | 为什么落选 |
|:----|:-----------|
| B 树 | 非叶子也存数据 → 同样页大小下键更少、树更高 → IO 更多；范围查询要中序遍历跨层回溯，不如叶子链表顺扫 |
| 哈希索引 | 只适合等值查询；**不支持范围 / 排序 / 最左前缀**；哈希冲突要链表遍历 |
| 二叉搜索树 | 树高 log₂n（千万级 ≈ 24 层），每一层可能一次磁盘 IO，太慢 |

**面试一句话**：B+ 树 = 用「非叶子只存键」换矮树高（少 IO），用「叶子双向链」换范围查询友好。

## 二、聚簇索引 vs 二级索引：回表

| | 聚簇索引（Clustered） | 二级索引（Secondary） |
|:--|:---------------------|:---------------------|
| 叶子存什么 | **整行数据** | **主键值** |
| 一张表能有几个 | 1 个（InnoDB 主键即聚簇） | 多个 |
| 查到之后 | 直接拿数据 | 拿到主键，再去聚簇索引查一次 → **回表** |

**覆盖索引**：如果查询需要的字段**都在二级索引里**（比如 `select ID from account where UserName = @u`，且 `(UserName)` 上有索引——注意二级索引叶子本身带主键），就**不用回表**，`EXPLAIN` 的 `Extra` 会出现 `Using index`。

**为什么推荐自增主键**：顺序插入只在页尾追加，减少**页分裂**；UUID 随机插入会到处裂页、碎片化。这正好是 [[MySQL 数据访问 — MySqlConnector 连接池与参数化查询]] 里「手算 `lastID+1`」的第四个问题——删掉最大 ID 后 `lastID+1` 会复用旧 ID，顺序性也靠不住。

### 2.1 最左前缀原则

联合索引 `(a, b, c)` 等价于建了 `(a)`、`(a,b)`、`(a,b,c)` 三个索引。查询必须从**最左列**开始且不能跳过中间列：

- ✅ `where a=1`、`where a=1 and b=2`、`where a=1 and b=2 and c=3`
- ❌ `where b=2`、`where a=1 and c=3`（`c` 用不上）
- ⚠️ `where a=1 and b>2 and c=3`：`c` 用不上（范围查询后面的列停止匹配）

**索引失效四大常见场景**：隐式类型转换、前导模糊查询（`like '%abc'`）、对列做函数计算、`OR` 连接非索引列。

### 2.2 对照你的代码

```sql
select * from account where UserName = @username
```

- `UserName` 上**没有索引** → 全表扫描（`EXPLAIN` 的 `type=ALL`），行数一多就是线性慢查询；
- `select *` 即使有二级索引也**必然回表**（要拿整行）；
- `AddWithValue` 推断出的类型若与列类型不一致，会触发隐式转换 → 索引失效（详见 MySQL 数据访问笔记）。

**看执行计划**：`EXPLAIN` 重点看 `type`（`const > eq_ref > ref > range > index > ALL`）、`key`（实际用到的索引）、`rows`（预估扫描行数）、`Extra`（`Using filesort` / `Using temporary` 要优化）。

## 三、ACID 与实现机制

| 特性 | 含义 | 靠什么实现 |
|:----|:-----|:----------|
| **A** 原子性 | 事务是不可分割的最小单位，要么全做要么全不做 | **undo log**（回滚日志） |
| **C** 一致性 | 事务前后数据都满足约束，从一个合法状态到另一个 | A/I/D 共同保证 + 业务约束 |
| **I** 隔离性 | 并发事务互不干扰 | **锁 + MVCC** |
| **D** 持久性 | 提交后结果永久保存，宕机也能恢复 | **redo log / WAL** |

> 游戏服务端典型场景：领邮件奖励——「删邮件」和「加道具」必须在一个事务里，否则要么重复领，要么道具丢了。你的 `RegisterAccount` 目前是「先 `select` 拿 ID，再另开连接 `insert`」，**两条连接、两个事务**，中间任何一步出错都不回滚。

## 四、四种隔离级别

### 4.1 三个并发问题

| 问题 | 描述 |
|:----|:-----|
| **脏读** | 读到别的事务**还没提交**的数据，对方一回滚你读的就是脏数据 |
| **不可重复读** | 同一事务内两次读**同一行**结果不同（别人 update 提交了） |
| **幻读** | 同一事务内两次**范围查询**行数不同（别人 insert 提交了） |

### 4.2 隔离级别矩阵

| 级别 | 脏读 | 不可重复读 | 幻读 | 备注 |
|:----|:-----|:----------|:-----|:-----|
| READ UNCOMMITTED | 可能 | 可能 | 可能 | 几乎不用 |
| READ COMMITTED | 防止 | 可能 | 可能 | Oracle/PG 默认；每次 SELECT 生成新快照 |
| REPEATABLE READ | 防止 | 防止 | 可能 | **InnoDB 默认**；事务开始时生成快照 |
| SERIALIZABLE | 防止 | 防止 | 防止 | 全加锁，性能最差 |

### 4.3 InnoDB 在 RR 下怎么压幻读

靠**两套机制分工**：

1. **快照读**（普通 `select`）→ **MVCC**：每行有隐藏列 `DB_TRX_ID`（最后修改的事务 ID）和 `DB_ROLL_PTR`（指向 undo log 版本链）。事务开始时创建 **ReadView**（活跃事务列表 + 上下界），按 `trx_id` 判断这个版本能否看见 → **读不加锁，读写不冲突**。
2. **当前读**（`select ... for update`、`update`、`insert`）→ **Next-Key Lock**（Record Lock + Gap Lock，左开右闭）把索引间隙也锁上，阻止别人在间隙插行 → 避免幻读。

⚠️ 注意措辞：InnoDB RR **大幅避免**幻读，不是 100% 杜绝——特定先快照读后当前读的交叉序列仍可能出现。面试时说「MVCC 解决快照读的幻读，Next-Key Lock 解决当前读的幻读」是加分答案。

## 五、对照 `MySQLConnectionMgr` 的并发竞态

```csharp
int lastID = GetLastID();                       // select * 全表扫，取最后一行 ID
insert ... values (@id, ...) with @id = lastID+1;
```

这是教科书式的 **read-modify-write 竞态**：

```
线程 A: GetLastID() → 100
线程 B: GetLastID() → 100   （A 还没 insert）
线程 A: insert ID=101  ✅
线程 B: insert ID=101  ❌  Duplicate entry → 注册失败
```

**正解**：

1. 主键改 `AUTO_INCREMENT`，insert 时**不要带 ID 列**，用 `LastInsertedId` 拿回；
2. `UserName` 加**唯一索引**，把「重复注册」变成数据库层的最后一道防线（即使业务层判重有漏洞也挡得住）；
3. 需要多步原子操作时用 `BeginTransaction()` / `Commit()` / `Rollback()`，别让两条连接各干一半。

## 六、面试延伸

1. **B+ 树和 B 树的区别？** 非叶子存不存数据、叶子有没有链表、范围查询效率。
2. **聚簇索引为什么只能有一个？** 数据行本身只能按一种顺序物理存放。
3. **MVCC 的 ReadView 怎么判断可见性？** `trx_id < min_trx_id` 可见；`> max_trx_id` 不可见；落在活跃列表里不可见。
4. **`undo log` 和 `redo log` 分别管什么？** undo 管回滚 + MVCC 版本链；redo 管崩溃恢复（物理日志，循环写）；binlog 管主从复制（逻辑日志，追加写）。
5. **慢查询怎么查？** 开 `slow_query_log` → `EXPLAIN` 看 type/key/rows/Extra → 加索引或改写 SQL → 必要时分库分表。

## 七、自测三问

1. 联合索引 `(UserName, Nickname)`，`where Nickname='x'` 用得上吗？`where UserName='a' and Nickname='x'` 呢？
2. 你的 `select * from account where UserName=@u` 在 100 万行表上为什么慢？说出 `EXPLAIN` 里会看到什么、怎么改。
3. 两个玩家同时注册同名账号，从「业务判重」到「数据库约束」到「事务」，你会加哪几层保护？
