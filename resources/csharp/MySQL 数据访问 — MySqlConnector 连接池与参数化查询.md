---
title: "MySQL 数据访问 — MySqlConnector 连接池与参数化查询"
type: resource
tags: [csharp, database, mysql, network, security]
created: "2026-12-08"
updated: "2026-12-11"
source: "灯皇 2026-12-08 在 EmptyServer 新建 MySQLConnectionMgr，接上注册/登录落库；2026-12-09 补 BLOB 头像列；2026-12-10 补 9.5 UnsafeWrap 零拷贝与两种 BLOB 读法；2026-12-11 补 3.1 标识符不能参数化（表名白名单）与拼接缺空格的 1064"
status: active
---

# MySQL 数据访问 — MySqlConnector 连接池与参数化查询

## 核心认知

**`new MySqlConnection(cs)` 不是「连数据库」，而是「从池里借一条逻辑连接」。**

三句话定性：

1. **ADO.NET 是三层对象模型**：`Connection`（会话）→ `Command`（语句 + 参数）→ `DataReader`（游标）。三层都要 `Dispose`，缺一层就有一条物理连接回不了池。
2. **连接池的复用单位是「逻辑连接」**：`Open()` 命中池就是一次字典查找（微秒级），不是 TCP 三次握手 + MySQL 认证（毫秒级）。所以「每次操作都 new + Open」在池化下**不是错误做法**——错的是不 Dispose。
3. **SQL 里绝不做字符串拼接**：`"... values ('" + user + "')"` 一旦 `user` 是 `' or '1'='1` 就是注入。参数化（`@name` + `AddWithValue`）把「数据」和「语句」分两条通道送进服务器，语法结构在参数绑定前就编译完了。

---

## 一、连接串的每个参数都在买什么

```csharp
private string connectionString = "database=empty;datasource=127.0.0.1;port=3306;" +
                                  "username=root;password=123456;" +
                                  "Pooling=true;Min Pool Size=5;Max Pool Size=100;";
```

| 参数 | 语义 | 代价 / 陷阱 |
| --- | --- | --- |
| `Pooling=true` | 开启连接池（默认就是 true） | 关掉它，每次 `Open` 都是真握手 |
| `Min Pool Size=5` | **首次 `Open` 时一次性预建 5 条物理连接** | 服务端启动瞬间就有 5 个连接常驻；`max_connections` 要留够；单机调试时这 5 条会一直挂着 |
| `Max Pool Size=100` | 池上限，超过则 `Open()` **阻塞等待**（默认 15s 超时抛异常） | 不是「拒绝」，是「排队」；线程池被大量同步查询占满时，这里会连锁超时 |
| `Connection Timeout` / `Default Command Timeout` | 建连超时（默认 15s）/ 命令超时（默认 30s） | 弱网下要显式调小，否则一条慢查询吊死一个线程 |

> ⚠️ **`Min Pool Size` 不是「保活数」而是「启动预建数」**。它不会在你空闲时补建，也不会因为连接失效而自动重建；半开连接（MySQL 侧 `wait_timeout` 断掉、客户端不知道）要靠 `ConnectionReset` / 心跳 `SELECT 1` 处理。

---

## 二、`using` 的三层：少一层就漏一条连接

```csharp
// ✅ 三层都有 using
using (MySqlConnection conn = new MySqlConnection(connectionString))
{
    conn.Open();
    using (MySqlCommand cmd = new MySqlCommand("select * from account where UserName=@u", conn))
    {
        cmd.Parameters.AddWithValue("@u", account);
        using (MySqlDataReader reader = cmd.ExecuteReader())
        {
            while (reader.Read()) { /* ... */ }
        }   // ← reader 关闭，命令才算结束
    }
}       // ← 连接归还池
```

**关键事实：Reader 没关，连接就回不了池。**

- `DataReader` 是**流式游标**，它读的时候底层连接处于「有未消费结果集」状态，此时连接不能被别的逻辑连接复用；
- `conn.Dispose()` 会尽力清理，但**清理路径上的未关闭 reader 在连接池实现里通常直接导致这条物理连接被销毁**（而非归还）——池里少一条，`Min Pool Size=5` 白设，压测时表现为「连接数一直涨、池里永远不够」；
- `using (MySqlCommand)` **不等于** `using (reader)`：Command 的 Dispose 只保证「没有更晚的 reader」，不保证「reader 已经关闭」。

> 2026-12-08 实战：`MySQLConnectionMgr.GetLastID()` 与 `LoginAccount()` 两处 `MySqlDataReader reader = ...ExecuteReader();` 都是裸声明，没有 `using`。功能上能跑（连接最终会被 Dispose 连带清理），但连接池的复用率归零。

---

## 三、参数化查询：防注入只是副产品

```csharp
string sql = "insert into account (ID,UserName,NickName,PassWord) values (@id,@username,@nickname,@password)";
using (MySqlCommand cmd = new MySqlCommand(sql, conn))
{
    cmd.Parameters.AddWithValue("@id",       lastID + 1);
    cmd.Parameters.AddWithValue("@username", accountData.Account);
    cmd.Parameters.AddWithValue("@nickname", accountData.Nickname);
    cmd.Parameters.AddWithValue("@password", accountData.Password);
    int rowsAffected = cmd.ExecuteNonQuery();
}
```

**为什么参数化能防注入**：不是「转义了引号」，而是**语句结构先被解析、参数后到**。`' or '1'='1` 作为参数值到达时，服务器已经知道「这里是一个字符串字面量」，它永远只是数据。

**`AddWithValue` 的两个隐性代价**（面试常问）：

1. **类型由 C# 值推断**，不是由列定义推断。传 `int` 走 `INT`、传 `string` 走 `VARCHAR`（MySqlConnector 会推断长度）；但 `DateTime` 可能被推断成 `DATETIME` 而列是 `DATE`，隐式转换会让**索引失效**（对列做函数/转换 = 无法走索引）。
2. **`string` 长度推断不准**：值长度决定参数长度，同一语句不同长度会生成不同的预处理计划，**plan cache 命中率下降**。规范做法是显式指定 `MySqlDbType` + `Size`。

### 3.1 标识符不能参数化：表名/列名只能白名单（2026-12-11 补）

参数化保护的是**数据层**（值），保护不了**语法层**（库名、表名、列名、排序字段）：

```csharp
// ❌ 拼表名 —— 这是今天 AddFriend / IsFriendExist 的实际写法
string sql = $"select * from {selfAccount} where friendAccount = @friendAccount";
```

`@selfAccount` 在这里是**标识符位置**，`select * from @t` 会被解析成「从一张名叫 `@t` 的表查」，而不是替换成账号名。所以标识符只能拼接，拼接就必须**白名单**：

```csharp
private static readonly Regex SafeIdent = new(@"^[A-Za-z0-9_]{1,64}$", RegexOptions.Compiled);

if (!SafeIdent.IsMatch(selfAccount))
    throw new ArgumentException($"非法账号名: {selfAccount}", nameof(selfAccount));

string sql = $"select * from `{selfAccount}` where friendAccount = @friendAccount";
```

反引号解决的是「账号名撞上 `select` / `order` 这类关键字」，**不解决**「账号名里自带反引号」——`a``; drop table account; --` 依然 breakout。白名单才是边界。更彻底的做法是让表名变成常量（好友关系用单表模型，见 [[MySQL 索引与事务 — B+树、回表与隔离级别]] 第六节），拼接面直接归零。

**附带一个纯文本坑**：字符串插值拼 SQL，编译器不解析 SQL，**少一个空格完全合法**。今天 16:57 的版本是 `$"select * from{selfAccount} where ..."`，拼出来是 `select * fromzhangsan where ...` → MySQL 报 `1064 (42000) syntax error`；而错误又被 `catch { Console.WriteLine(e); throw; }` 打到控制台后重抛，客户端只看到「连接被关闭」。一处空格，要靠三个环节的日志才拼得出真相。防御：分行拼 + `string.Join(" ", ...)`，或启动时把关键 SQL 走一次 `PREPARE` 做语法自检。

---

## 四、主键：手算 `lastID + 1` 的四个问题

```csharp
private int GetLastID()
{
    int lastID = 0;
    using (MySqlConnection connection = new MySqlConnection(connectionString))
    {
        connection.Open();
        using (MySqlCommand command = new MySqlCommand("select * from account", connection))
        {
            MySqlDataReader reader = command.ExecuteReader();
            while (reader.Read()) { lastID = reader.GetInt32("ID"); }   // 扫全表取最后一行
        }
    }
    return lastID;
}

// 注册时
int lastID = GetLastID();          // ① 开一条连接
... Parameters.AddWithValue("@id", lastID + 1);   // ② 又开一条连接
```

| 问题 | 说明 |
| --- | --- |
| **并发竞态（致命）** | 两个客户端同时注册：都读到 `lastID=100`，都插 `101` → 第二条 `Duplicate entry '101' for key 'PRIMARY'`。而服务端是 **thread-per-client**，两个线程天然并行，这不是理论风险 |
| **全表扫描（性能）** | `select *` 把所有列所有行拉回客户端只为拿最后一个 `ID`。1 万行 = 1 万次网络往返级的字节搬运。正确写法 `SELECT MAX(ID) FROM account`（走主键索引，O(log n)）或 `SELECT ID FROM account ORDER BY ID DESC LIMIT 1` |
| **不原子（事务）** | `GetLastID` 和 `INSERT` 在**两条不同连接**上，中间没有任何锁。即便加了事务也救不了——事务是连接作用域的，跨连接无事务 |
| **ID 复用（语义）** | 删掉最后一行后，下一个新账号会复用这个 ID。日志、外键、客户端缓存全部对不上 |

**正解（按推荐度排序）**：

1. **`AUTO_INCREMENT`**：`ID INT PRIMARY KEY AUTO_INCREMENT`，`INSERT` 时**不写 ID 列**。原子性由 InnoDB 的自增锁 / 轻量互斥保证，并发安全、单调递增。
2. **`LAST_INSERT_ID()`**：想拿到刚插入的 ID，用 `SELECT LAST_INSERT_ID()`——注意它是**连接作用域**的，必须同一条连接、紧跟 `INSERT`，池化下「换个方法再查」就串了。
3. **`ExecuteScalar` 一步搞定**：`INSERT ...; SELECT LAST_INSERT_ID();` 或 MySqlConnector 的 `cmd.LastInsertedId`。

> `AUTO_INCREMENT` 的两个已知行为：**不保证连续**（回滚、批量插入预分配都会留洞），**不保证不重复**（`innodb_autoinc_lock_mode=2` 下并发批量插入的洞更明显）。所以「ID 连续」永远不能当业务假设。

---

## 五、登录比对：SQL 条件比对 vs 取回 C# 比对

```csharp
// 现状：取回后在 C# 里比
string sql = "select * from account where UserName = @username";
MySqlDataReader reader = cmd.ExecuteReader();
while (reader.Read())
{
    string ps = reader.GetString("PassWord");
    if (ps.Equals(accountData.Password)) rowsAffected = 1;
    else                                 rowsAffected = 0;
}
```

| 维度 | 取回 C# 比对 | `where UserName=@u and PassWord=@p` |
| --- | --- | --- |
| 传输量 | 整行数据（含密码哈希、昵称、所有列） | 1 行或 0 行，只回 `count`/`ID` |
| 多行命中 | `while` 里**后者覆盖前者**，结果取决于行序 | 天然只有 0/1 行 |
| 语义 | 「账号存不存在」和「密码对不对」能在应用层区分 → 便于给「账号不存在 / 密码错误」两种提示 | 两者合一，提示只能给「账号或密码错误」（更安全，防用户枚举） |
| 性能 | 需要 `LIMIT 1` 兜底 | 一次索引查询 |

**注意**：这段代码有三个真实缺陷 —— ① `reader` 未 `using`；② 没有 `LIMIT 1`，多行时结果不确定；③ `-1 / 0 / 1` 三态里 `-1`（查不到）依赖 `rowsAffected` 初值，变量名与语义完全不符（它是「结果码」不是「影响行数」）。

---

## 六、密码存储：明文入库是最贵的技术债

现状：`Parameters.AddWithValue("@password", accountData.Password)` —— **明文落库**，且日志里 `Console.WriteLine("... 密码" + accountData.Password)` 又打了一遍。

**为什么明文是 P0**：一次库泄露 = 全量账号可登录，且用户往往跨站复用密码。合规上（等保 / GDPR / 个保法）直接不合格。

**正确做法：不可逆 + 加盐 + 慢哈希**

| 方案 | 说明 |
| --- | --- |
| `MD5` / `SHA1` / 单次 `SHA256` | ❌ 不能用于密码。GPU 每秒百亿次，彩虹表现成 |
| **`PBKDF2`** | .NET 内置 `Rfc2898DeriveBytes`（`SHA256` + 迭代 ≥ 10 万次 + 16 字节随机盐）。零依赖、够用 |
| **`BCrypt`** | 自适应 cost（每次翻倍算力），盐内嵌在哈希串里（`$2a$12$...`）。需第三方包 |
| **`Argon2id`** | 当前最优（内存硬），抗 GPU/ASIC。需第三方包 |

```csharp
// PBKDF2：注册存 (salt, hash)，登录重算比对
byte[] salt = RandomNumberGenerator.GetBytes(16);
byte[] hash = Rfc2898DeriveBytes.Pbkdf2(password, salt, 100_000, HashAlgorithmName.SHA256, 32);
// 库里存 salt(hex) 与 hash(hex) 两列，或拼成一个字符串存一列
```

**比对必须用定长时间比较**（`CryptographicOperations.FixedTimeEquals`），避免逐字节短路比较带来的时序侧信道。

---

## 七、线程模型：同步查询跑在接收线程上

服务端是 **thread-per-client**，`ProtobufferReceiveModel` 的回调直接在 `ClientController` 的接收线程里同步调 MySQL：

```csharp
private static void OnReceiLoginAccount(byte[] msg, ClientController clientController)
{
    AccountData accountData = ProtobufferTool.DeserializeIMessage<AccountData>(msg);
    int result = MySQLConnectionMgr.Instance.LoginAccount(accountData);   // ← 阻塞当前接收线程
    ...
    ProtobufferSendModel.OnSendLoginAccount(tips, clientController);
}
```

**后果**：

- 这条查询期间该线程**不读 socket**，同一客户端的后续消息全部堵在内核接收缓冲区；
- 100 个在线客户端 = 100 个线程，慢查询期间全部阻塞在 `Open()`/`ExecuteReader()` 上，CPU 空转、线程数爆炸（每线程默认 1MB 栈）；
- `Max Pool Size=100` 一旦打满，第 101 个 `Open()` 会**阻塞 15 秒再抛超时**，此时线程已经全占死。

**正解**：`async/await` + `ExecuteReaderAsync` / `ExecuteNonQueryAsync`，让线程在等待 IO 时归还线程池；或者退一步用**独立工作队列 + 固定大小线程池**做数据库访问，接收线程只负责拆包入队。

> 这也解释了为什么 `SendToClient` 里那句 `Thread.Sleep(100)` 特别危险：它把「发送完成」这件事变成了「睡 100ms」，在 thread-per-client 模型下等于给每个连接加了一个 100ms 的吞吐上限。

---

## 八、错误处理：`catch { Console.WriteLine(e); throw; }`

```csharp
catch (Exception e)
{
    Console.WriteLine(e);
    throw;         // 在 thread-per-client 的接收线程里往上抛
}
```

- `throw;` 保留原始堆栈（这点是对的，`throw e;` 才会重置）；
- 但在**没有上层 catch 的线程入口**抛出去 = 未处理异常。.NET 的线程池线程会静默吞掉并写事件日志；**手工 `new Thread` 的未处理异常会终止进程**（.NET Framework 行为，.NET Core+ 改为终止进程也是默认）；
- 数据库层最好的策略是**返回结果码/异常对象**，让调用方决定「给客户端回错误提示」还是「重试」，而不是让异常穿透到协议层。

---

## 九、BLOB 列：`GetBytes` 分块读取的四个坑（2026-12-09 补）

`HeadData` 加进 `account` 表后，`GetAccountInfo` 需要把头像字节读回来。这一段的实现里连踩四坑：

```csharp
// ❌ 2026-12-09 实际写出的版本（省略外层）
byte[] buffer = new byte[1024 * 1024];                       // ① 预分配 1MB
int ordinal = reader.GetOrdinal("HeadData");
long dataSize = reader.GetBytes(ordinal, 0, buffer, 0, buffer.Length);   // ② 先读了一次
using (MemoryStream ms = new MemoryStream((int)dataSize))
{
    long bytesRead = reader.GetBytes(ordinal, 0, buffer, 0, buffer.Length);  // ③ 又从 0 读一次
    while (bytesRead > 0)
    {
        ms.Write(buffer, 0, (int)bytesRead);
        bytesRead = reader.GetBytes(ordinal, ms.Position, buffer, 0, buffer.Length);
    }
}                                                            // ④ ms 出了 using 就被 Dispose
accountData.HeadData = UnsafeByteOperations.UnsafeWrap(buffer);   // ⑤ 用的是 buffer，不是 ms
```

**坑 1：`GetBytes` 的五个参数是「列内偏移 / 目标数组 / 目标偏移 / 最多读多少」**

```csharp
public long GetBytes(int ordinal, long dataOffset, byte[]? buffer, int bufferOffset, int length);
```

- `dataOffset` = **列内部**的起始字节位置（不是目标数组的偏移）；
- `bufferOffset` = 目标数组写到哪里；
- 返回**实际读到的字节数**，读到头返回 0（这就是 `while (bytesRead > 0)` 能成立的原因）；
- 传 `buffer = null` 时**只返回列的总长度**、不读数据——这才是拿长度的正确姿势：

```csharp
long total = reader.GetBytes(ordinal, 0, null, 0, 0);   // 只问长度，零拷贝
```

**坑 2：第一块被读了两次**

`dataSize = GetBytes(..., 0, buffer, ...)` 已经把首块写进 `buffer`，紧接着 `bytesRead = GetBytes(..., 0, buffer, ...)` 又从偏移 0 读一遍 → 首块被处理两次。若目标容器用「按 position 追加」，数据直接翻倍；这里因为 `ms` 从空开始、`buffer` 被覆盖写，才侥幸没暴露——**能跑不等于对**。

**坑 3：读进了 `MemoryStream`，最后却 wrap 了原始 `buffer`**

`buffer` 是 1MB 预分配数组，只有前 N 字节是头像，剩下全是 0。`UnsafeWrap(buffer)` 于是把 **1MB（含 95% 垃圾）**当头像发出去：protobuf 序列化发 1MB、服务端回包 1MB、MySQL 再存 1MB。正确写法二选一：

```csharp
// 简单版：BLOB 上限 16MB，头像几十 KB，一次读完就够，根本不用分块
long len = reader.GetBytes(ordinal, 0, null, 0, 0);
byte[] data = new byte[len];
reader.GetBytes(ordinal, 0, data, 0, data.Length);

// 大对象版（> 单次 buffer 时）：正确累计源偏移
int offset = 0, read;
while ((read = (int)reader.GetBytes(ordinal, offset, buffer, 0, buffer.Length)) > 0)
{
    ms.Write(buffer, 0, read);
    offset += read;              // ← 源偏移按已读总数累加
}
byte[] data2 = ms.ToArray();     // ← 用 ms 的结果，不是 buffer
```

**坑 4：`reader` 没有 `using`**

`using (MySqlCommand)` 不负责关 reader。reader 未 `Dispose` 时连接处于「有活动结果集」状态，`Dispose` 连接会先强制关闭 reader（MySqlConnector 会兜底），但**连接在 reader 存活期间无法回池**——高并发下表现为池耗尽。同第五节「`using` 的三层」。

> 附加：`reader.GetInt32("ID")` 这类**按列名**取值的重载内部要查一次列名 → ordinal 的映射。循环里逐列按名取是热路径浪费，先 `GetOrdinal` 缓存成 int 再取。

**列类型上限**（选错类型就是运行期炸）：

| 类型 | 上限 | 头像（PNG 30~80KB） |
| --- | --- | --- |
| `TINYBLOB` | 255 B | ✗ |
| `BLOB` | 64 KB | ⚠️ 简单头像能进，复杂头像 `Data too long for column` |
| `MEDIUMBLOB` | 16 MB | ✓ 推荐 |
| `LONGBLOB` | 4 GB | 过度 |

### 9.5 零拷贝的两面：`UnsafeWrap` vs `ToByteArray`（2026-12-10 补）

同一个 `MySQLConnectionMgr.cs` 里，写库用 `ToByteArray()`、读库用 `UnsafeWrap`，两个方向两种语义：

```csharp
// 写：ByteString → byte[]，拷贝
mySqlCommand.Parameters.AddWithValue("@headData", accountData.HeadData.ToByteArray());

// 读：byte[] → ByteString，不拷贝（共享内存）
accountData.HeadData = UnsafeByteOperations.UnsafeWrap(buffer.AsMemory(0, (int)dataSize));
```

`UnsafeByteOperations.UnsafeWrap` 的语义是**让 `ByteString` 直接引用你给的那段内存**，零分配、零复制。代价是三条：

1. **切片必须精确**：`AsMemory(0, len)` 而不是 `AsMemory()`。wrap 整块 1MB 预分配数组 → `ByteString.Length` 就是 1MB，protobuf 序列化、网络包、`INSERT` 全按 1MB 走，而真正有效的头像只有几十 KB。
2. **数组之后不能改写/复用**：`ByteString` 本是 immutable 类型，`UnsafeWrap` 打破了这条契约。若这块 buffer 被 `ArrayPool` 归还、或被下一次 `GetBytes` 覆盖写，手里的 `ByteString` 内容会跟着变，且没有任何异常。
3. **生命周期被拉长**：wrap 一个 1MB 局部数组，等于让这 1MB 跟着 `ByteString` 活到它被回收——若是池化数组，池子直接被占死。

**选型口诀**：出站/短命数据用 `ByteString.CopyFrom(byte[])` 或 `ToByteArray()`（安全，小数组分配便宜）；入站大 BLOB（> 85KB，必然进 LOH）才用 `UnsafeWrap`，且必须精确切片 + 保证该数组专属于这条 `ByteString`。

```csharp
// 推荐：探长度 → 精确分配 → 精确 wrap，三处长度对齐
long len = reader.GetBytes(ordinal, 0, null, 0, 0);
byte[] data = new byte[len];
reader.GetBytes(ordinal, 0, data, 0, (int)len);
accountData.HeadData = UnsafeByteOperations.UnsafeWrap(data.AsMemory(0, (int)len));
```

---

## 十、一个典型的连接串安全清单

- [ ] 密码不进源码 / 不进 git（走环境变量、`appsettings.json` + User Secrets、或配置中心）
- [ ] 生产账号**不用 root**，按库授权（`GRANT SELECT,INSERT,UPDATE ON empty.* TO 'app'@'10.%'`）
- [ ] `SslMode` 显式设置（默认 `Preferred`，内网也建议 `Required`）
- [ ] `AllowUserVariables` / `AllowLoadLocalInfile` 等危险开关默认关闭
- [ ] 连接串里的 `Connection Timeout` 要小于业务可接受的最长等待

---

## 十一、面试延伸

1. **`Connection` 是线程安全的吗？** 不是。一条连接同一时刻只能被一个线程用（`DataReader` 未关时更是独占）。要并发就多借几条（池会给你），不要共享一条。
2. **连接池会不会「泄漏」？** 会。未 `Dispose` 的连接在 GC 前一直占着物理连接；`MySqlConnection` 有 finalizer 兜底，但 finalizer 线程是单线程、时机不确定 → 高并发下表现为「池耗尽」而不是「内存涨」。
3. **`Min Pool Size` 设大有什么坏处？** 启动抖动（一次建 N 条）+ 服务端 `max_connections` 被占；设 0 则冷启动首个请求慢。生产一般 5~20。
4. **为什么 `select *` 在索引题里是负面案例？** ① 回表（二级索引不带整行，`*` 必然回表）；② 覆盖索引失效（只查 `ID` 时能走索引不读行）；③ 表结构变更时客户端字段错位。
5. **`AUTO_INCREMENT` 与分布式 ID 的取舍？** 单库单表用自增；分库分表要全局唯一 → 号段模式（Leaf）/ 雪花（趋势递增但依赖时钟）/ UUID（无序，B+ 树插入页分裂严重）。

## 十二、自测五问

1. `using (MySqlCommand)` 里 `ExecuteReader()` 出来的 reader 不 `Dispose`，这条连接还能回池吗？
2. `Min Pool Size=5` 是「保活 5 条」还是「启动预建 5 条」？空闲时会补建吗？
3. `GetLastID()` + `INSERT` 在两条连接上，为什么加事务也救不了并发重复主键？
4. `AddWithValue("@p", someString)` 会带来哪两个隐性代价？
5. 密码为什么不能用「单次 SHA256 + 固定盐」？慢哈希的「慢」是在防什么？
6. `GetBytes(ordinal, 0, null, 0, 0)` 为什么能只取长度？`dataOffset` 与 `bufferOffset` 分别指什么？
7. 头像 PNG 50KB 存 `BLOB` 列什么时候炸？`MEDIUMBLOB` 是多少？

## 相关

- [[TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型]] —— 服务端 thread-per-client 的代价；本篇第七节是它在「数据库阻塞」上的延伸
- [[Texture2D 与字节互转 — EncodeToPNG、LoadImage 与图集区域拷贝]] —— 第九节 BLOB 里那 1MB 字节的上游：头像 PNG 怎么来的、为什么 1MB 里 95% 是垃圾
- [[Protobuf 序列化 — proto3 语法、线格式与 Unity 接入]] —— 登录/注册消息体的序列化层
- [[Unity线程模型 — 子线程为什么不能碰Transform]] —— 「IO 线程不能碰 Unity API」的同源问题：阻塞式 IO 会吃掉线程
- [[内存管理方案对比]] —— `Dispose` / finalizer / 资源确定性释放
