---
title: "MySQL 索引与事务 — B+树、回表与隔离级别"
type: resource
tags: [csharp, mysql, 数据库, 面试]
created: "2026-12-08"
updated: "2026-12-14"
status: active
summary: "InnoDB 为什么用 B+ 树（矮胖、范围查询友好、叶子双向链）；聚簇索引叶子存整行 vs 二级索引叶子存主键 → 回表与覆盖索引；联合索引最左前缀与失效场景；ACID 靠 undo/redo log、锁 + MVCC；四隔离级别与脏读/不可重复读/幻读；InnoDB RR 用 MVCC（快照读）+ Next-Key Lock（当前读）压幻读；对照 MySQLConnectionMgr 手算 lastID+1 的并发竞态；**好友关系建模**——每用户一张表 vs 单表复合主键、表名不能参数化、DDL 隐式提交使「插入 + 建表」无法同事务、`ExecuteNonQuery` 返回值不能当成功判据；2026-12-14 补 6.6 好友状态机（0 待同意 / 1 已同意）——`AgreeAddFriend` 仍是两条 `UPDATE` 无事务、不校验状态迁移、拒绝分支无落库。"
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

## 六、好友关系建模：每用户一张表 vs 单表（2026-12-11 补）

2026-12-11 的 `AddFriend` 落了「每用户建一张好友表」：

```csharp
string sql = $"create table `{account}` (id INT PRIMARY KEY AUTO_INCREMENT," +
             $"friendAccount VARCHAR(255), state INT, creatTime DATETIME)";
```

表名 = 账号名，表数 = 用户数。这个设计在真实项目里几乎只在一种场景出现：**按时间/租户切分的日志或分区表**（MySQL 原生 `PARTITION BY` 的本质也是单表多物理文件，逻辑上仍是一张表）。好友关系不属于这一类。

### 6.1 两种模型对照

| 维度 | 每用户一张表 | 单表 `friend(self_account, target_account, state, create_time)` |
| --- | --- | --- |
| 表数量 | = 用户数（10 万用户 10 万张表） | 1 |
| 双向查询「我和他是不是好友」 | 查两张表，在内存里对 | 一次 `where a=? and b=?`（或 `in`） |
| 「我的好友列表」 | 查一张表 | `where self_account=?`（复合主键最左前缀命中） |
| 统计（总关系数 / 平均好友数） | 遍历 `information_schema` + 逐表 `count(*)` | `select count(*) group by self_account` |
| 加索引 | 每张表单独 `ALTER`，10 万次 DDL | 一次 |
| 备份 / 迁移 / 分库分表 | 表清单本身就是状态 | 常规 |
| 表名注入面 | **表名不能参数化 → 只能白名单** | 表名是常量，零注入面 |
| 元数据锁 | 大量 DDL 撞 `metadata lock`，DDL 还会阻塞同表查询 | 无 |

**表名不能参数化的原因**：`@table` 在预编译语句里是**字符串字面量**，`select * from @t` 会被当成「从一张名字叫 `@t` 的表查」而不是替换标识符。标识符（库/表/列名）走的是 SQL 语法层，参数走的是数据层，两者不通。所以拼接表名时唯一可靠的防线是**白名单校验**（`^[A-Za-z0-9_]+$`），反引号只能防「撞关键字」，防不住「账号名里自带反引号」的 breakout。

### 6.2 推荐的单表 DDL

```sql
create table friend (
  self_account   varchar(64) not null,
  target_account varchar(64) not null,
  state          tinyint     not null default 0,   -- 0=Pending 1=Accepted 2=Blocked
  create_time    datetime    not null,
  update_time    datetime    not null,
  primary key (self_account, target_account),      -- 天然防重复 + 最左前缀查「我的好友」
  key idx_target (target_account)                  -- 反查「谁加了我」
) engine=InnoDB;
```

复合主键 `(self_account, target_account)` 一次解决三件事：**唯一性**（同一对关系不会重复插入）、**查询**（`where self_account=?` 直接走聚簇索引）、**幂等**（重复加好友用 `insert ... on duplicate key update` 就够，不需要先 `select` 判存在）。

### 6.3 事务边界：双向写必须原子

```csharp
// ❌ 2026-12-11 的写法：同一连接，两次写，没有事务
if (IsFriendExist(self, target)) result += UpdateFriendTabel(conn, self, target);
else                             result += InsertFriend(conn, self, target);
if (IsFriendExist(target, self)) result += UpdateFriendTabel(conn, target, self);
else                             result += InsertFriend(conn, target, self);
```

第一次写成功、第二次抛异常（连接断、锁等待超时、表不存在）→ **单向好友**：我列表里有他，他列表里没我。数据库完全合法，没有任何约束能发现这种不一致。

```csharp
// ✅ 一个事务包住两步
using var tx = connection.BeginTransaction();
try
{
    UpsertFriend(connection, tx, friend.SelfAccount,   friend.TargetAccount);
    UpsertFriend(connection, tx, friend.TargetAccount, friend.SelfAccount);
    tx.Commit();
}
catch { tx.Rollback(); throw; }
```

`UpsertFriend` 内部一条语句即可（有了复合主键）：

```sql
insert into friend (self_account, target_account, state, create_time, update_time)
values (@self, @target, 0, now(), now())
on duplicate key update update_time = now();     -- 注意：不要动 create_time
```

顺带修掉今天另一个问题：`UpdateFriendTabel` 把 `creatTime` 覆盖成 `DateTime.Now`，原始加好友时间永久丢失。「创建时间只在插入时写、更新时间只在更新时写」是审计字段的基本纪律。

### 6.4 DDL 隐式提交：建表不能和插入同事务

MySQL 的 `CREATE TABLE` / `ALTER TABLE` / `DROP TABLE` 都是 **DDL，会隐式提交当前事务**（无法回滚）。所以「注册时插入账号 + 建好友表」这两步**不可能放进同一个事务**：

```csharp
int result = RegisterAccount(accountdata);          // 插入成功
tips.Success = true;                                 // 已经告诉用户成功
result = CtreaFriendTable(accountdata.Account);      // 建表失败 → 半成品账号
```

这个账号此后每次加好友都会 `Table 'xxx' doesn't exist`。在「每用户建表」模型下这是**无法用事务修复**的结构性缺陷；换成单表后，问题自动消失（不需要建表）。如果暂时不改模型，退路是：注册只做插入，建表放到「登录时惰性执行 `create table if not exists`」，失败可重试。

### 6.5 `ExecuteNonQuery` 的返回值不是「成功/失败」

`AddFriend` 注释写「`result == 2` 表示双方表格均更新成功」，实现是两次 `ExecuteNonQuery` 返回值相加。两个问题：

1. `INSERT` 通常返回 1，但 `UPDATE` 命中而**值未变化**时可能返回 0（changed rows 语义，取决于 `UseAffectedRows` / `CLIENT_FOUND_ROWS` 是否开启）→ 好友已存在且 `state` 本来就是 0 时，两边都返回 0，`result = 0`，误判失败。
2. 调用方 `OnAddFriend` 用的是 `r > 0` 判成功 → 只有一边写成功也报「添加成功」，与注释的 `== 2` 直接矛盾。

**结论**：受影响行数只能回答「有几行被处理了」，回答不了「业务是否成功」。成功判据应该是**事务提交是否抛异常**，而不是数字。若确实需要区分「新增」与「已存在」，让方法返回枚举而不是 `int` 相加。

### 6.6 好友状态机：0 待同意 / 1 已同意，`AgreeAddFriend` 仍是两连 UPDATE 无事务（2026-12-14 补）

`AddFriend` 不再直接成为好友，而是双向各插一行 `state = 0`（待同意）；对方点「同意」走 `AgreeAddFriend`，把两张表的 `state` 改成 1：

```csharp
public int AgreeAddFriend(FindFriend findFriend)
{
    int result = 0;
    using (MySqlConnection connection = new(connectionString))
    {
        connection.Open();                                        // ⚠️ 仍然没有 BeginTransaction
        result += UpdateFriendTabel(connection, findFriend.SelfAccount, findFriend.TargetAccount, 1);
        result += UpdateFriendTabel(connection, findFriend.TargetAccount, findFriend.SelfAccount, 1);
    }
    return result;
}
```

对比 6.3 / 6.5，同一个病换了层皮：

1. **无事务**：两条 `UPDATE` 分处两次 `ExecuteNonQuery`，第二条失败（连接断、锁超时）→ 一边是好友一边不是，而调用方已经拿到异常或错误数字。一条 SQL 就能原子完成的事被拆成了两条：
   ```sql
   update friend set state = 1, update_time = now()
   where state = 0 and ((self_account = @a and target_account = @b)
                     or (self_account = @b and target_account = @a));
   -- 期望受影响 2 行；单条 UPDATE 本身是原子的
   ```
2. **`result == 2` 又不成立**：如果本来就是 1（重复点同意），`UPDATE ... set state=1` 值没变，按 changed-rows 语义返回 0 → `result == 0` → 回包「添加失败」。**幂等操作必须接受「已是目标状态」为成功**，判据应是「状态确实是 1」或「事务没抛异常」，不是行数。
3. **没有状态迁移校验**：`where friendAccount = @target` 没带 `and state = 0`，也没有校验请求确实存在。任何人构造一个 `AgreeAddFriend(SelfAccount=A, TargetAccount=B)` 就能把 A、B 直接改成好友（鉴权问题：`SelfAccount` 应该由服务端从会话里取，不能信客户端传的）。
4. **拒绝分支没有落库**：客户端弹窗「是否同意」的「否」是空分支，状态永远停在 0 → 列表里永远挂着这条申请。状态机要有终态：`0 待同意 / 1 已同意 / 2 已拒绝`，拒绝走 `where state = 0` 更新为 2，之后再次申请再改回 0。
5. **`GetAddFriends(selfAccount, state)` 按状态查**：`select * from {selfAccount} where state = @state`，没有 `order by`（顺序未定义），且表名仍是字符串插值（6.1 / 6.3 的老问题）。

**小结**：状态字段（state）是把「关系」变成可审计、可幂等、可重试的关键；配套要求是——每次状态迁移带上前置状态条件（乐观锁/条件更新）、迁移本身放进单条 SQL 或事务、`UPDATE` 的返回值用来判断「有没有从旧状态迁走」而不是「成没成功」。

## 七、面试延伸

1. **B+ 树和 B 树的区别？** 非叶子存不存数据、叶子有没有链表、范围查询效率。
2. **聚簇索引为什么只能有一个？** 数据行本身只能按一种顺序物理存放。
3. **MVCC 的 ReadView 怎么判断可见性？** `trx_id < min_trx_id` 可见；`> max_trx_id` 不可见；落在活跃列表里不可见。
4. **`undo log` 和 `redo log` 分别管什么？** undo 管回滚 + MVCC 版本链；redo 管崩溃恢复（物理日志，循环写）；binlog 管主从复制（逻辑日志，追加写）。
5. **慢查询怎么查？** 开 `slow_query_log` → `EXPLAIN` 看 type/key/rows/Extra → 加索引或改写 SQL → 必要时分库分表。

## 八、自测三问

1. 联合索引 `(UserName, Nickname)`，`where Nickname='x'` 用得上吗？`where UserName='a' and Nickname='x'` 呢？
2. 你的 `select * from account where UserName=@u` 在 100 万行表上为什么慢？说出 `EXPLAIN` 里会看到什么、怎么改。
3. 两个玩家同时注册同名账号，从「业务判重」到「数据库约束」到「事务」，你会加哪几层保护？
