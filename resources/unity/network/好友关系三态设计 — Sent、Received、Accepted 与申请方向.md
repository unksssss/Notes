---
title: "好友关系三态设计 — Sent、Received、Accepted 与申请方向"
type: resource
tags: [unity, 网络, 数据库, 状态机, C#]
created: "2026-12-17"
updated: "2026-12-17"
status: active
summary: "每账号一张好友表 `{account}(friendAccount, state)` 时，单个 state 字段必须同时表达「申请方向」与「是否已同意」：`Sent=-1` 我发出的待处理 / `Received=0` 我收到的待处理 / `Accepted=1` 已同意（`Default` 隐式=2）。核心是同一段关系在双方表里存两份镜像行，方向相反；AddFriend 写自己的行为 Sent、对方表为 Received，且只在 Received/Sent 之间翻转、绝不把 Accepted 降级；AgreeAddFriend 只有「我这边=Received 且对方那边=Sent」才双方一起改 Accepted，返回 2 才算成功。旧数据 `state=0` 在新枚举下语义翻转成「收到的申请」，老行需要迁移或重定义。"
source: "EmptyServer MySQLConnectionMgr.cs + 客户端 UIChatView.cs 2026-12-17 好友申请三态改造（git diff 核对）"
related: ["[[逐条拉取与列表复用 — N+1 请求瀑布、模板节点与路由注册]]", "[[MySQL 索引与事务 — B+树、回表与隔离级别]]", "[[MySQL 数据访问 — MySqlConnector 连接池与参数化查询]]", "[[有限状态机FSM — 手写实现与状态切换边界]]"]
---

# 好友关系三态设计 — Sent、Received、Accepted 与申请方向

## 核心认知

**A 加 B 和 B 加 A 是两件事，但表里只存了一个 `state`。**

每账号一张表 `{account}(id, friendAccount, state, creatTime)`，同一段好友关系在双方表里各有一行镜像记录。原设计两边都写 `state=0`，于是「我发出的申请」和「我收到的申请」在数据层完全无法区分：A 打开「添加我的」能同时看到 B 的申请和自己发给 B 的申请，点同意也分不清谁该同意谁。

解法不是加字段，而是**让一个字段同时表达方向与阶段**：

| 值 | 枚举 | 含义（站在行所属账号的视角） |
| --- | --- | --- |
| `-1` | `Sent` | 我发给对方、对方还没处理 |
| `0` | `Received` | 对方发给我、等我处理 |
| `1` | `Accepted` | 已是好友 |
| `2` | `Default` | 没写初始值的占位（隐式 = 上一个 +1），不是业务状态 |

```csharp
public enum FriendState
{
    Sent = -1,      // 我发出的申请
    Received = 0,   // 我收到的申请
    Accepted = 1,   // 已同意
    Default         // 隐式 = 2，仅作查询兜底，切勿入库
}
```

一句话：**方向由「值」而不是「谁在查」表达，查询就退化成一条 `where state = ?`。**

---

## 一、两条镜像行，方向相反

```
A 点「添加好友」B：
  A 的表  (A -> B, state = Sent = -1)      我发出的
  B 的表  (B -> A, state = Received = 0)   我收到的
```

```csharp
public int AddFriend(FindFriend friend)
{
    // 自己的表：写 Sent
    if (IsFriendExist(friend.SelfAccount, friend.TargetAccount))
    {
        FriendState s = GetFriendState(friend.SelfAccount, friend.TargetAccount);
        if (s == FriendState.Received || s == FriendState.Sent)   // 已 Accepted 绝不降级
            result += UpdateFriendTabel(connection, friend.SelfAccount, friend.TargetAccount, FriendState.Sent);
    }
    else
    {
        result += InsertFriend(connection, friend.SelfAccount, friend.TargetAccount, FriendState.Sent);
    }

    // 对方的表：写 Received
    if (IsFriendExist(friend.TargetAccount, friend.SelfAccount))
    {
        FriendState s = GetFriendState(friend.TargetAccount, friend.SelfAccount);
        if (s == FriendState.Received || s == FriendState.Sent)
            result += UpdateFriendTabel(connection, friend.TargetAccount, friend.SelfAccount, FriendState.Received);
    }
    else
    {
        result += InsertFriend(connection, friend.TargetAccount, friend.SelfAccount, FriendState.Received);
    }
    return result;
}
```

三个设计决定：

1. **`InsertFriend` / `UpdateFriendTabel` 必须收 `FriendState` 参数**，不能再硬编码 `0`——原代码就是两处都写死 0，三态字段形同虚设。
2. **重复添加只在待处理态之间翻转**：B 在 A 已申请的前提下又点了添加 → B 表里原本是 `Received(0)`，改写成 `Sent(-1)`；A 表里原本 `Sent(-1)`，改写成 `Received(0)`。方向整体反转，**不自动变成好友**（必须有人显式点同意）。
3. **已同意的不动**：`s == Accepted` 时既不 Update 也不 Insert，避免「好友互加一次变回待处理」。

---

## 二、同意只能由接收方发起，且要两边都校验

```csharp
public int AgreeAddFriend(FindFriend findFriend)
{
    // 我这边必须是「收到的申请」
    if (IsFriendExist(findFriend.SelfAccount, findFriend.TargetAccount)
        && GetFriendState(findFriend.SelfAccount, findFriend.TargetAccount) == FriendState.Received)
        result += UpdateFriendTabel(connection, findFriend.SelfAccount, findFriend.TargetAccount, FriendState.Accepted);

    // 对方那边必须是「他发出的申请」
    if (IsFriendExist(findFriend.TargetAccount, findFriend.SelfAccount)
        && GetFriendState(findFriend.TargetAccount, findFriend.SelfAccount) == FriendState.Sent)
        result += UpdateFriendTabel(connection, findFriend.TargetAccount, findFriend.SelfAccount, FriendState.Accepted);

    return result;   // 两条都成功才 == 2
}
```

- **只查 `IsFriendExist` 不校验状态** → 任何客户端发一个 `AgreeAddFriend(Self=B, Target=A)` 就能把任意关系直接写成 1，也能对「自己发出的申请」自问自答地同意。加上 `Received` / `Sent` 的方向校验，把「谁能同意」写进了数据层。
- 返回值 `result == 2` 是「双方行都更新成功」的契约，上层 `OnAgreeAddFriend` 只有 `result == 2` 才回包。
- 查询入口：`GetFriends(account, state)` 只传 0（收到的申请）和 1（已好友），**`Sent(-1)` 目前没有任何查询入口**——发起方想看到「我申请过谁」暂时查不到，是这套三态的已知缺口。

---

## 三、旧数据语义翻转（迁移坑）

把 `0` 从「待处理（不分方向）」重定义为「我收到的申请」后，**库里所有历史 `state = 0` 的行含义都变了**：

| 旧语义 | 新语义 |
| --- | --- |
| 0 = 待处理（谁发的不知道） | 0 = 我收到的待处理 |
| — | -1 = 我发出的待处理 |

后果：原本 A、B 互相各有一行 0，现在两行都成了「收到的申请」→ **双方都能看到对方的申请**。如果库里已有数据，必须写一次性迁移（比如把旧 `0` 行按 `creatTime` 谁早谁为 Sent 拆开，或干脆清空好友表），否则测试时表现为「没发过申请的人也出现在添加列表」。新建库 / 测试库可忽略，但要意识到这是**枚举值语义重定义，不是纯新增**。

---

## 四、实现层仍存在的隐患

1. **无事务**：`AddFriend` 两条 SQL、`AgreeAddFriend` 两条 UPDATE 都不在同一事务里，第一条成功第二条失败就留下单向关系（A 表 Accepted、B 表 Sent）。
2. **先查后改**：`GetFriendState` 与 `UpdateFriendTabel` 之间无锁，条件也没写进 `WHERE`（`update ... where friendAccount=@f` 不带 `and state in (-1,0)`）→ 并发下仍可能覆盖。正确做法是把状态条件塞进 `WHERE`，看 `ExecuteNonQuery` 影响行数。
3. **`GetFriendState` 在外层连接已打开的情况下另开新连接**：外层 `using connection` 占着一个池连接，内层再 `new MySqlConnection` 又借一个，调用两次就同时占 3 个连接；连接池被占满时自锁。应把外层 `connection` 传进去复用。
4. **表名直接插值** `$"select * from {selfAccount} ..."`：账号来自客户端，拼表名有注入面，账号字符集需在注册处白名单校验。
5. **`GetFriends` 没有 `ORDER BY`**：列表顺序随存储引擎变化，客户端按下标复用 item 时顺序跳变会闪。
6. **`Default` 隐式 = 2**：枚举未显式赋值时自动接在上一个值后，`Default` 能被误写入库；查询兜底返回 `Default` 也分不清「不存在」和「state=2」。建议 `GetFriendState` 返回 `FriendState?`。
7. **「查不到账号不回包」**：服务端 `OnGetFriendInfo` 里 `if (friendInfo == null) return;`，而客户端是「收到上一条详情才发下一条」的串行瀑布 → 有一个账号查不到，整列后面全部不显示。服务端至少回一个空壳或错误码打破断链。

---

## 五、客户端侧的三态消费（UIChatView，2026-12-17 改造）

- 两个页签各自一套状态：`FriendLst / FriendLstIndex`（我的好友，发 109）与 `addFriendLst / addFriendLstIndex`（添加我的，发 107），彻底拆开避免切页串数据。
- `SetFriendItem(AccountData)` 不再依赖「当前在哪个页签」，而是**按账号在两个列表里 `IndexOf` 自识别**：命中 `FriendLst` → 填 `FriendsContent`；命中 `addFriendLst` → 填 `OfflineContent` 并挂同意按钮闭包。
- 同意按钮的闭包捕获 `accountdata.Account`（不是循环变量），`RemoveAllListeners()` 后再 `AddListener`，避免复用 item 时监听叠加。
- 回包 `OnAgreeAddFriendCB` 按 `addFriendLst` 找到对应行把 `BtnAgree` 隐藏——**只隐藏按钮不改 state**，数据以重新拉取为准。
- 遗留：`isMyFriends` 字段赋值后无人读取（死字段）；`ApplyItem` 末尾才 `item.SetActive(true)`，`GetFriends` 新建克隆时先 `SetActive(false)`、`GetAddFriends` 也是先隐藏，少了 `SetActive(true)` 就整列不可见。

---

## 必须记住的点

- 单字段表达方向 + 阶段的前提：**同一关系存两份镜像行**，各自视角独立；否则 -1/0/1 无从定义。
- 重复申请的正确语义是**方向翻转**，不是插入新行、也不是自动成为好友。
- 「谁能同意」要写进条件（`Received` + 对侧 `Sent`），不能只信客户端传的 Self/Target。
- 枚举值重定义是破坏性变更：旧数据同值不同义，必须迁移或清库。
- 先查后改 + 无事务 + 无唯一索引，三件事凑齐就是并发下的状态错乱。

## 易错点

| 写法 | 问题 |
| --- | --- |
| `InsertFriend(..., 0)` 硬编码 | 三态字段白加，两边都成 0 |
| `if (IsFriendExist) Update(state=Sent)` 不判原状态 | 已 Accepted 的好友被降级回申请中 |
| `AgreeAddFriend` 只判存在 | 任何一方都能单方面把关系改成已同意 |
| 枚举 `Default` 不赋值 | 隐式 = 2，能被当合法状态写入 |
| `GetFriendState` 另开连接 | 连接池双倍占用，池满自锁 |

## 面试延伸

- 更好的表结构：单表 `friend(owner, friend, state)` + `UNIQUE(owner, friend)`，用 Upsert（`INSERT ... ON DUPLICATE KEY UPDATE`）替代「先查后插」，配合事务保证两条镜像行原子更新。
- 如果关系还需要「拉黑 / 备注 / 分组」，单字段三态就不够了，应拆成 `relation(owner, friend, state, remark, groupId)` 或引入独立的 `request(from, to, status)` 表。
- 同类问题：群成员邀请（邀请方/被邀请方两份记录）、交易/订单的双边状态机，都是「同一事实两个视角各存一行」的模型。

## 相关

- [[逐条拉取与列表复用 — N+1 请求瀑布、模板节点与路由注册]]（同一条好友链路的协议 107/108/109 与列表复用）
- [[MySQL 索引与事务 — B+树、回表与隔离级别]]（两条 UPDATE 为什么需要事务）
- [[MySQL 数据访问 — MySqlConnector 连接池与参数化查询]]（连接池占用与参数化）
- [[有限状态机FSM — 手写实现与状态切换边界]]（状态迁移合法性校验）
