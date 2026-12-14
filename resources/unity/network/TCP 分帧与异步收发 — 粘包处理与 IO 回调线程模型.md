---
title: "TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型"
type: resource
tags: [unity, 网络, unity面试, Socket, TCP, 粘包, 分帧, 线程模型, protobuf]
created: "2026-12-02"
updated: "2026-12-14"
status: active
summary: "TCP 是字节流，`Send` 的边界不等于 `Receive` 的边界——分帧是应用层的活。四种边界错位（半包 / 粘包 / 叠加 / 零长度即对端关闭）；三种划界方案与为什么游戏选长度前缀；长度前缀的完整实现（发包加头 + 收包累积缓冲区 `while` 拆包）；APM 异步回调跑在线程池，Unity 侧必须入队 + 主线程泵；服务端 thread-per-client 的真实代价；2026-12-02 Empty 项目里 4 个实证错误（`GetString` 漏 length、`TrimEnd` 丢返回值、`Thread.Sleep(50)` 当分帧、`catch { i-- }` 死循环）；2026-12-07 补 protobuf 信封（`BaseMessage{type,payload}`）、协议号全局唯一 vs 双端镜像、递归拆包的三处坑（上界 / 半包守卫 / `Array.Copy` 长度）与收包轮询反模式；2026-12-10 补 9.11「半包被 return 丢掉 → 整条流错位」与 `Receive` 第三参必须是剩余空间（两端不对称）；2026-12-14 补 9.12 同一会话里两套发送函数 `SendToClient`（封包）vs `SendClient`（不封包）导致回包缺 4 字节长度头。"
source: "2026-12-02 Empty 客户端 ClientSocket.cs + EmptyServer ClientController.cs 实战复盘"
related: ["[[TCP 与 UDP 的区别与游戏选型]]", "[[Socket 通讯与心跳重连机制]]", "[[Unity线程模型 — 子线程为什么不能碰Transform]]"]
---

# TCP 分帧与异步收发

## 一、一句话说清问题

**TCP 保证「字节按序到达」，不保证「一次 `Receive` 正好收到一条消息」。**

`Send(1000 字节)` 不代表对端 `Receive` 就返回 1000 字节：内核可以拆成 500 + 500，也可以把两次 `Send` 合并成一次交付（Nagle + 接收缓冲区）。

所以「一条消息到哪结束」这个信息，**协议里没有，必须应用层自己给**。

## 二、四种边界错位

| 现象 | 表现 | 后果 |
| --- | --- | --- |
| **半包** | 一条消息只到了一部分 | 反序列化抛「JSON 不完整」 |
| **粘包** | 两条消息并成一次 `Receive` | 反序列化报「JSON 后面还有多余内容」 |
| **叠加** | 一次收到「上一条的尾巴 + 下一条的头」 | 最容易把人看傻，日志里前后都不像 |
| **零长度** | `Receive` 返回 0 | **不是没数据，是对端已关闭（收到 FIN）** |

第四条是新手最常漏的：`length == 0` 必须当成断开处理，否则会在一个已关闭的连接上无限重挂接收。

> **粘包不是 bug，是字节流的必然结果。** 所以它也**不能靠 `TCP_NODELAY` 解决**——`NoDelay` 只关掉 Nagle 的「攒一攒再发」，减少延迟，不改变「流里没有边界」这个事实。

## 三、三种划界方案

| 方案 | 做法 | 优缺点 |
| --- | --- | --- |
| **长度前缀**（游戏主流） | 包头固定 4 字节写 body 长度，先读头再读体 | 通用、可嵌套、二进制友好；需要维护接收缓冲区 |
| 定长消息 | 每条固定 N 字节 | 实现最简单；长度一变就要改协议，浪费带宽 |
| 分隔符 | 用 `\n` / `\0` 分隔 | 文本协议友好（Redis 就是）；body 里出现分隔符要转义 |

游戏里 99% 用**长度前缀**，因为要发二进制（protobuf / 自定义结构）且要可扩展。

## 四、长度前缀的完整实现

### 4.1 发包：先写长度再写体

```cs
// 4 字节大端长度 + body。BitConverter 默认小端，跨语言时务必统一
private static byte[] Pack(byte[] body)
{
    byte[] packet = new byte[4 + body.Length];
    int len = body.Length;
    packet[0] = (byte)(len >> 24);      // 手写大端，跨平台无歧义
    packet[1] = (byte)(len >> 16);
    packet[2] = (byte)(len >> 8);
    packet[3] = (byte)len;
    Buffer.BlockCopy(body, 0, packet, 4, body.Length);
    return packet;
}
```

> `BitConverter.GetBytes` 走本机字节序（x86 是小端），只在本机自娱自乐时够用；一旦服务端可能换架构、或和别的语言对接，**手写大端**最省心。

### 4.2 收包：累积缓冲区 + 循环拆包

核心思想：**接收缓冲区和消息边界解耦**。每次 `Receive` 只负责「往缓冲区尾部追加」，拆包是另一个独立循环。

```cs
private readonly List<byte> recvBuffer = new List<byte>(8192);
private readonly byte[] chunk = new byte[4096];

private void OnReceive(int bytesRead)
{
    if (bytesRead == 0) { OnDisconnected(); return; }        // 对端关闭

    for (int i = 0; i < bytesRead; i++) recvBuffer.Add(chunk[i]);

    // 能拆几条拆几条：剩余不足一条就留着等下一包
    while (recvBuffer.Count >= 4)
    {
        int bodyLen = (recvBuffer[0] << 24) | (recvBuffer[1] << 16)
                    | (recvBuffer[2] << 8)  |  recvBuffer[3];
        if (recvBuffer.Count < 4 + bodyLen) break;            // 半包：等

        byte[] body = new byte[bodyLen];
        recvBuffer.CopyTo(4, body, 0, bodyLen);
        recvBuffer.RemoveRange(0, 4 + bodyLen);               // 消费掉

        Dispatch(body);                                       // 交给业务层
    }
}
```

三个必须记住的点：

1. **`while` 不是 `if`**：一次 `Receive` 可能带来 3 条完整消息 + 半条。
2. **拆不完整就 `break` 保留**，绝不能丢弃——下一次 `Receive` 会补齐。
3. **`List<byte>` 只适合教学**。真项目用 `byte[]` 环形缓冲或 `MemoryStream` + 游标，`RemoveRange(0, n)` 每次搬移整个数组，高频下是 O(n²)。

### 4.3 顺带一个「不该做的优化」

不要「先 `Receive` 4 字节头，再 `Receive` body」——那是两次系统调用、两个回调，状态机复杂度翻倍，且网络抖动时更容易卡在半路。**一次读多少算多少，全丢进累积缓冲区**才是正解。

## 五、异步收发的线程模型（Unity 侧最容易炸的地方）

`BeginReceive` / `BeginSend` 的回调（APM 模式）跑在**线程池线程**，不是主线程。

```cs
clientSocket.BeginReceive(buffer, 0, buffer.Length, SocketFlags.None, ReceiveCallBack, clientSocket);
// ReceiveCallBack 里：EndReceive 之后，你已经在 IO 线程上了
```

Unity 的规则（详见 [[Unity线程模型 — 子线程为什么不能碰Transform]]）：

| 操作 | IO 线程里能不能做 |
| --- | --- |
| `Debug.Log` | 可以（内部加锁） |
| `Encoding.GetString` / JSON 反序列化 | 可以 |
| `transform` / `Instantiate` / UI / `GameObject.Find` | **不行**，直接抛或静默崩 |
| 修改 MonoBehaviour 字段 | 技术上能写，但没有内存屏障，主线程可能读到旧值 |

正确做法是**入队 + 主线程泵**：

```cs
// IO 线程：只做「解析成消息对象 + 入队」
private readonly ConcurrentQueue<MessageData> inbox = new ConcurrentQueue<MessageData>();

private void Dispatch(byte[] body)
{
    var msg = JsonConvert.DeserializeObject<MessageData>(Encoding.UTF8.GetString(body));
    inbox.Enqueue(msg);            // 线程安全队列，不碰任何 Unity API
}

// 主线程：每帧消费
private void Update()
{
    while (inbox.TryDequeue(out var msg))
        HandleOnMainThread(msg);   // 这里才可以碰 UI / 场景对象
}
```

`ConcurrentQueue<T>` 是 .NET 自带的无锁队列，IO 线程写、主线程读，不需要额外加锁。

## 六、服务端：thread-per-client 的真实代价

最常见的入门写法：

```cs
while (true)
{
    Socket client = listener.Accept();                  // 阻塞
    new ClientController(client);                       // 构造函数里 new Thread(...).Start()
}
```

- **每连接一个线程**：1000 连接 = 1000 个线程。每个线程默认 1MB 栈（可调小），光栈就 1GB 虚拟内存；上下文切换随连接数线性上升。
- `Accept()` 阻塞是**同步**的：没有新连接时这个线程纯睡觉——这没问题（一个线程睡觉很便宜），问题是每个**客户端**都各占一个线程。
- 进阶：`async/await` + `SocketAsyncEventArgs`（IOCP/epoll 底层），一个线程处理上万连接；或者直接换现成框架。

**面试可以这么答**：thread-per-client 在几十连接时完全够用、代码最好读；瓶颈出现在「连接数 ≫ 活跃数」的场景（大量挂机玩家），那时线程大部分时间在阻塞等待，应该换成异步 IO 或 IO 多路复用。

## 七、广播/群发的三个经典坑

```cs
// ✗ 反面教材
for (int i = 0; i < clientLst.Count; i++)
{
    try { clientLst[i].SendClient(data); }
    catch (Exception e) { i--; }        // 想「跳过这个」？实际是原地重试到死
}
```

| 坑 | 后果 |
| --- | --- |
| `catch { i--; }` | `i--` 后循环 `i++` 回到同一元素；socket 永久失效 → **无限重试**（且 `e` 未使用） |
| 从不 `Remove` | 已断开的 `ClientController` 永远留在列表里，僵尸越积越多 |
| `static List` 无锁 | Accept 线程 `Add` + 各客户端线程遍历，扩容瞬间可能读到半成品 |

正确姿势：**倒序遍历**，失败就 `RemoveAt(i)`；或先收集失效索引、循环外统一清理。共享列表换 `ConcurrentDictionary<int, ClientController>`。

## 八、2026-12-02 实战：自己的代码里踩到的 4 个

`Empty` 客户端 `ClientSocket.cs` + `EmptyServer/ClientController.cs` 首版注册链路，四处实证错误：

```cs
// ① 客户端收包没传 length → 1024 字节尾部的 '\0' 一起被解码
string msg = System.Text.Encoding.UTF8.GetString(buffer);
// ✓ GetString(buffer, 0, length) + length == 0 判断开

// ② TrimEnd 的返回值被丢弃，而且 '\0' 根本不是空白字符
msg.TrimEnd();   // ← 纯无效代码，string 不可变

// ③ 服务端用睡眠当分帧：靠 50ms 间隔赌对端已读完
public void SendClient(byte[] bytes)
{
    client.Send(bytes);
    Thread.Sleep(50);    // 单连接吞吐被钉死在 20 条/秒
}

// ④ catch 里 cts 从未 new，且末尾 throw 在线程入口 → 整个进程退出
catch (Exception e) { client.Close(); DoWork(cts.Token); throw; }
```

教训一句话：**「看起来处理了」比「明显没处理」危险**。`Thread.Sleep(50)` 让测试期「好像没问题」，`catch { i--; }` 让广播「好像没崩」，等到真机弱网 / 多客户端时一起爆。

## 九、2026-12-07 补：protobuf 信封 + 协议号 + 递归拆包

上面 4.2 是「教学版」的累积缓冲区。真实项目里 body 不是 JSON 而是 protobuf 时，会多出两层结构，落地形态长这样。

### 9.1 三层结构：长度头 → 信封 → 业务消息

```
┌────────────┬──────────────────────────────┐
│ 4B 长度头  │  BaseMessage (protobuf)      │
│ (varint)   │  ├ type    : 协议号 (int32)  │
│            │  └ payload : 业务消息 (bytes)│
└────────────┴──────────────────────────────┘
```

**为什么要信封？** 一条 TCP 连接上要跑注册、登录、战斗、聊天几十种消息。信封把「这条消息是干什么的」（`type`）和「消息内容」（`payload`）拆开，接收端先解信封拿到 `type`，再按 `type` 找对应的解析器 —— 这是「一个 socket 跑多种消息」的最小可行解，也是 gRPC / 各种自研协议的标准形态。

```protobuf
message BaseMessage {
  int32 type = 1;      // 协议号
  bytes payload = 2;   // 已序列化好的业务消息
}
```

### 9.2 序列化：`WriteMessage` 与 `ReadMessage` 必须成对

```cs
public static byte[] SerializeIMessage(IMessage message)
{
    using var ms = new MemoryStream();
    var output = new CodedOutputStream(ms);
    output.WriteMessage(message);   // 写「长度 + 内容」
    output.Flush();
    return ms.ToArray();
}

public static T DeserializeIMessage<T>(byte[] bytes) where T : IMessage, new()
{
    var input = new CodedInputStream(bytes);
    var msg = new T();
    input.ReadMessage(msg);         // 读「长度 + 内容」
    return msg;
}
```

**坑**：`WriteMessage` 写的是带外层长度的嵌套消息格式，`msg.WriteTo(stream)` 写的是裸 body。两者混用（写用 `WriteTo`、读用 `ReadMessage`）会把 body 的第一个字节当成长度字段，解出乱码或直接抛 `InvalidProtocolBufferException`。

### 9.3 协议号：全局唯一 ID 优于「双端镜像」

```cs
// 方案 A：双端镜像（2026-12-07 的实际写法）
// 客户端  Send=101/102  Receive=201/202
// 服务端  Send=201/202  Receive=101/102

// 方案 B：全局唯一（推荐）
// 两端共用一套：C2S_Register=101  S2C_Register=201
```

镜像写法的优点是两端代码读起来都是「Send / Receive」，缺点很实在：**101 的含义取决于谁在看** —— 客户端眼里是「我要注册」，服务端眼里是「有人要注册」。日志里出现 101 时得先确认是哪一端的日志。方案 B 把方向编进名字，一眼可辨，代价是枚举长一点。

### 9.4 递归拆包与它的两个代价

```cs
private void UnPackage(byte[] buf, int len)
{
    byte[] allbytes = new byte[len];
    for (int i = 0; i < allbytes.Length; i++) allbytes[i] = buf[i];  // ① 上界必须是 len，不是 buf.Length

    byte[] head = new byte[4];
    Array.Copy(allbytes, 0, head, 0, 4);
    int msgLength = ProtobufferTool.DeSerializeInt(head);

    if (allbytes.Length < msgLength + 4) return;                     // ② 半包守卫，位置就在这

    byte[] msgBytes = new byte[msgLength];
    Array.Copy(allbytes, 4, msgBytes, 0, msgLength);

    var bs = ProtobufferTool.DeSerialzieBaseMessage(msgBytes);
    ProtobufferReceiveModel.Run(bs.Type, bs.Payload.ToByteArray());

    int packageLen = 4 + msgLength;
    if (packageLen < allbytes.Length)                                // ③ 还有下一包 → 递归
    {
        int rest = allbytes.Length - packageLen;
        byte[] next = new byte[rest];
        Array.Copy(allbytes, packageLen, next, 0, rest);             // ④ 复制长度写 rest，不是 packageLen
        UnPackage(next, next.Length);
    }
}
```

三个必须记的点：

1. **半包守卫的位置**在「读长度头之后、`new byte[msgLength]` 之前」。少这一句，分包到达时 `Array.Copy` 会抛「源数组不够长」。
2. **`Array.Copy` 第 4 个参数是「复制多少个」**，目标数组多长就写多长。写成 `packageLen` 是「目标不够长」的 `ArgumentException`，而且**单包永远走不到，两条粘一起才炸**。
3. **递归版每拆一包分配两次**（`next` + `msgBytes`）。1000 条/秒 = 2000 次 Gen0 分配。`while` + `offset` 游标版只用一个 `int` 推进，零额外分配 —— 这也是 4.2 里推荐 `while` 的原因。

### 9.5 收包轮询 vs 异步回调

12-07 的客户端为了「省事」把 `BeginReceive` 改成了 `while (true) { while (Available > 0) Receive(...); Thread.Sleep(100); }`。代价三条：

- 这段代码跑在 `ConnectCallBack` 里（线程池线程），`while(true)` **永久占用一个线程池线程**；
- `Sleep(100)` 让延迟下限变成 100ms，突发消息还会攒成一批；
- `Receive(buffer, index, clientSocket.ReceiveBufferSize, ...)` 里 `size` 传的是「缓冲区大小」而不是「剩余空间」，`index` 累加后没有任何上界检查 —— 只有把 `buffer` 开到 1MB 才勉强不越界。

正确姿势仍是 `BeginReceive` + 回调里「追加到累积缓冲区 + 拆包 + 重新挂 `BeginReceive`」，永不阻塞线程。

### 9.6 2026-12-08 补：双端同构代码，只改了一边

12-07 服务端 `ClientController.UnPackage` 修了三处（半包守卫 / `Array.Copy` 复制长度 / 异常后 `break`），客户端 `ClientSocket.UnPackage` 是**同一份逻辑抄过去的**，只跟着改了复制长度那一处，**半包守卫没补**：

```csharp
// 服务端（12-07 已修）
int msgLength = ProtobufferTool.DeSerializeInt(head);
if (allbytes.Length < msgLength + headLen) return;   // ← 包不全，等下次补
byte[] msgBytes = new byte[msgLength];
Array.Copy(allbytes, headLen, msgBytes, 0, msgLength);

// 客户端（12-08 仍是原样）
int msgLength = ProtobufferTool.DeSerializeInt(head);
byte[] msgBytes = new byte[msgLength];
Array.Copy(allbytes, headLen, msgBytes, 0, msgLength);   // ← 分包到达必抛 ArgumentException
```

三条结论：

1. **「双端同构的拆包代码」是 bug 的温床**。同一段逻辑抄两遍，修的时候必然漏一边 —— 这也是「协议层抽成共享类库」最朴素的理由（比「少写代码」重要得多）。
2. **半包在客户端更容易发生**，因为它面对的是真实网络：`ReceiveBufferSize = 2KB`、登录消息正文才几十字节，但**长度头 4 字节和正文分属两个 TCP 段**完全合法（关掉 Nagle 后更常见）。
3. **`buffer` 从 `1024` 改到 `1024 * 1024`** 只是把越界推迟到「单次突发 > 1MB」，不是修复。真正该改的是 `size` 参数传剩余空间 `buffer.Length - index`，并给 `index` 加上界判断。

另外 12-08 的客户端协议分发还漏了一个分支：`OnReceiveRegisterAccount` 只在 `tips.Success == true` 时入队回调，**失败时 UI 没有任何反馈**（服务端明明回了 `tips.Tips = "注册失败"`）。「收到包但没处理」比「没收到包」难查得多 —— 协议分发表里每个协议都该有成功/失败两条路径。

### 9.7 2026-12-08 补：从「每包新建数组」到环形缓冲区（Day 79 拔高题）

当前拆包是「递归 + `Array.Copy` 到新数组」，每拆一包至少两次分配（`new byte[msgLength]` + 剩余部分 `new byte[]`）。高频小包下这是持续的 GC 压力。工程上的进阶写法是**环形缓冲区（ring buffer / circular buffer）**：

```
buffer: [   |   |msgB尾|msgA头|   |   |   ]
              ↑read          ↑write
已读区 ←———— ————→ 未读区 ————→ 可写区（绕回）
```

**三要素**：

1. **两指针 + 取模**：`readIndex` / `writeIndex` 都按 `index = (index + 1) % capacity` 前进，写到尾部就绕回头部；
2. **容量留一格空位**：`writeIndex + 1 == readIndex` 表示**满**，`readIndex == writeIndex` 表示**空**。否则「满」和「空」的指针状态一样，无法区分 → 有效容量是 `capacity - 1`；
3. **扩容搬移**：写入后未读数据超过阈值（或一次包大于剩余连续空间），分配 2 倍新数组，把未读区**按逻辑顺序** `Array.Copy` 两次（尾部一段 + 头部一段），重置 `read=0, write=count`。

**拆包流程**（零分配版）：

```csharp
int readable = (writeIndex - readIndex + capacity) % capacity;
if (readable < headLen) return;                  // 头都不够
int msgLen = ReadInt32BigEndianAt(readIndex);    // 直接从环形缓冲读，不 copy
if (readable < headLen + msgLen) return;         // 半包，保留等下次
HandleMessage(buffer, readIndex + headLen, msgLen); // 业务直接消费这段
readIndex = (readIndex + headLen + msgLen) % capacity; // 推进读指针，无需搬移
```

**收益 vs 代价**：

| | 每包 `Array.Copy` 到新数组 | 环形缓冲区 |
|:--|:--------------------------|:----------|
| 分配 | 每包 2 次 `new byte[]` | 只在**扩容**时分配，稳态零分配 |
| CPU | 每次全量复制剩余字节 | 只读指针推进；扩容才搬移 |
| 复杂度 | 简单，递归几行 | 指针取模 / 满空判定 / 扩容搬移，写错就是静默数据损坏 |
| 适用 | 低频消息、原型期 | 高频小包、长连接、GC 敏感 |

⚠️ **易错点**：① 满空判定必须留一格，或者额外维护 `count` 字段；② 扩容搬移要按**逻辑顺序**而不是物理下标顺序，绕回的那段别漏；③ `ReadInt32BigEndianAt` 遇到「长度头跨环尾」要分两次读、拼起来，不能一次 `BitConverter`；④ 消费者的 `HandleMessage` 若把这段字节**存起来异步用**，仍然要 copy——零分配只在「同步消费完就丢」时成立。

### 9.11 半包被 `return` 丢掉，以及 `Receive` 第三参（2026-12-10 补）

**症状**：客户端 `UnPackage` 加了"半包保护"，日志显示收到 1200 字节，然后什么都没发生，之后的每条消息都解析失败。

```csharp
private void UnPackage(byte[] _buffers, int len)
{
    byte[] allbytes = new byte[len];
    Array.Copy(_buffers, allbytes, len);          // 只搬这一轮收到的 len 字节
    int msgLength = ProtobufferTool.DeSerializeInt(head);

    if (allbytes.Length < msgLength + headLen)
    {
        return;      // ⚠️ 这 len 字节已经不在内核缓冲里了
    }
    ...
}
```

**根因**：`Socket.Receive` 是**消费式**的——它把字节从内核接收缓冲搬进你的数组，返回多少就消费多少，**再也不会给你第二次**。"长度不够就先返回，等下次"这个判断本身没错，错在**没有把那半包留在自己手里**：`allbytes` 是局部数组，`return` 之后连引用都没了。

后果不是"这条消息丢了"，而是**整条流从此错位**：下一次 `Receive` 拿到的是这条消息的**中段**，把这几个字节当前 4 字节长度头去解析，读出一个随机长度，再按这个长度切——切出来的每一包都是垃圾。

**正解**：半包必须进入**累积缓冲**，而不是丢弃。最小实现：

```csharp
private readonly List<byte> _pending = new();   // 或 MemoryStream / 环形缓冲

private void OnReceive(byte[] chunk, int len)
{
    _pending.AddRange(new ArraySegment<byte>(chunk, 0, len));   // ① 先攒着，不解析
    while (true)
    {
        if (_pending.Count < headLen) return;                    // 头都不全，等
        int msgLen = ReadInt32BigEndian(_pending, 0);
        if (_pending.Count < headLen + msgLen) return;            // 体不全，等
        HandleMessage(_pending, headLen, msgLen);                 // ② 够一包就消费一包
        _pending.RemoveRange(0, headLen + msgLen);                // ③ 从头部消费，尾部保留
    }
}
```

三条不变量：① **收到就先攒，解析永远在攒之后**；② `while` 而不是 `if`——一次 `Receive` 可能带来多包（粘包）；③ **只从头部消费**，剩余字节原样留到下一轮（这是"尾部追加 + 头部消费"的全部含义）。`List<byte>.RemoveRange(0, n)` 每次都搬移剩余字节，量大就换环形缓冲（9.7）。

**另一半：`Receive` 的第三参不是缓冲大小**

```csharp
// ❌ 服务端 2026-12-09 的写法：第三参传内核缓冲大小，跟目标数组毫无关系
recieveLength = client.Receive(buffer, index, client.ReceiveBufferSize, SocketFlags.None);
index += recieveLength;

// ✅ 2026-12-10 修法：第三参 = 目标数组还能写多少
recieveLength = client.Receive(buffer, index, buffer.Length - index, SocketFlags.None);
index += recieveLength;
```

签名是 `Receive(byte[] buffer, int offset, int size, SocketFlags)`：`offset` 是**往哪写**，`size` 是**这次最多写多少**，返回值才是实际读到多少。语义上必须满足 `offset + size <= buffer.Length`，否则直接抛 `ArgumentOutOfRangeException`。

配合 `while (client.Available > 0)` 使用时还有第二个坑：**`Available` 只是"当前已到达的字节数"，不是消息总长**。用它在同一个 buffer 上连续 `Receive`，一旦对端发来的总量超过 `buffer.Length`，`index` 就会顶到边界——此时要么扩容 buffer，要么把 `index` 换成累积缓冲（推荐后者，`buffer` 固定大小 + 外部累积，边界永远可控）。

⚠️ **两端不对称是最隐蔽的 bug 源**：2026-12-10 服务端改对了第三参，客户端 `ClientSocket` 仍是 `clientSocket.ReceiveBufferSize`，同一条协议在两端跑的是两套边界假设。改这类底层收发，必须两端同时改 + 同时测。

### 9.12 同一个类里两套发送函数：`SendToClient` 封包，`SendClient` 不封包（2026-12-14 补）

**症状**：`GetAddFriends`（207/107，拉取待同意的好友申请）这条协议客户端永远收不到正常回包——服务端日志显示「发送成功」，客户端要么卡在半包判断里，要么解出随机长度。

**根因**：`ClientController` 里同时存在两个发送入口，名字只差一个 `To`，语义完全不同：

```csharp
// ① Protobuf 协议用：先加 4 字节长度头，再 Send —— 正确
public void SendToClient(byte[] bytes)
{
    byte[] package = Package(bytes);   // 头(4) + 正文
    client.Send(package);
    Thread.Sleep(100);
}

// ② JSON 时代遗留：裸 Send，什么都不加 —— 走它 = 丢长度头
public void SendClient(byte[] bytes)
{
    int msgLength = client.Send(bytes);
    Console.WriteLine("服务端发送给客户端,发送成功,长度:" + msgLength);
    Thread.Sleep(50);
}
```

`OnSendAddGetFriends` 里写的是 `clientController.SendClient(msg)`，其余 4 个 `OnSend*` 全是 `SendToClient`。客户端 `UnPackage` 把回包的前 4 个字节当长度头读——那 4 字节其实是 protobuf 正文（`BaseMessage` 的 tag/type），解出一个离谱的 `msgLength` → `allbytes.Length < msgLength + headLen` 直接 `return`，整条流从此错位（叠加 9.11 的半包丢弃问题）。

**防御**：

1. **同一语义只留一个入口**。JSON 版函数在迁移到 protobuf 后应该删掉，或改名为 `SendRawJson` 并加 `[Obsolete]`；留两个名字只差一个 `To` 的 `Send*` 迟早调错。
2. **封包放在 `Socket.Send` 的必经之路上**（例如只暴露 `SendMessage(IMessage)`，内部统一 `Package`），调用方拿不到裸 `byte[]` 的发送权。
3. **回包出口打日志校验**：打印 `msg.Length`（正文）与 `package.Length`（含头），至少能一眼看出「发的是没头的」。
4. 客户端 `UnPackage` 对 `msgLength` 做上界校验（例如 `> 10 * 1024 * 1024` 直接判流损坏并重连），不要拿一个随机数去 `new byte[msgLength]`。

**后续（同日 20:46）**：`OnSendAddGetFriends` 已改回 `SendToClient(msg)`，`ClientController` 里 JSON 时代的 5 个方法（含两个 `SendClient` 重载）统一挂了 `[Obsolete]`。⚠️ 只标特性没删代码，误用只是 CS0618 警告；要让它真拦住，得删掉或 `#pragma warning error`。

---

## 十、面试延伸

1. **`Listen(backlog)` 是什么？** 等待 `Accept` 的**连接队列长度**，不是并发数、不是线程数。队列满了新连接会被拒（或按系统策略重传 SYN）。
2. **`Accept` 返回新 socket，为什么？** 监听 socket 只负责「门口接待」，返回的新 socket 代表这一个客户端，后续收发全用它。详见 [[Socket 通讯与心跳重连机制]]。
3. **粘包能靠 `TCP_NODELAY` 解决吗？** 不能。`NoDelay` 只是关掉 Nagle 的攒包，减少延迟；边界问题依然存在。
4. **为什么游戏用 UDP 还要自己做可靠？** 因为 TCP 的队头阻塞会让过期数据拖住后续数据；但 UDP 上做可靠传输，**分帧同样要自己做**（KCP 帮你做了，见 [[可靠 UDP 与 KCP 原理]]）。
5. **`Receive` 返回 0 意味着什么？** 对端正常关闭（FIN）。这是**唯一**可靠的「优雅断开」信号，异常断开（拔网线）它不会给你。

## 十一、自测五问

1. 一次 `Receive` 收到 3000 字节，缓冲区里是 2 条完整消息 + 半条，你的循环怎么写？
2. 为什么累积缓冲区要用「尾部追加 + 头部消费」，而不是每次都新建一个 `byte[]`？
3. `BeginReceive` 回调里 `Instantiate` 一个特效，会发生什么？
4. `catch { i--; }` 为什么会死循环？
5. 长度前缀为什么建议手写大端而不是 `BitConverter`？

## 相关

- [[TCP 与 UDP 的区别与游戏选型]] —— 字节流 vs 数据报、队头阻塞、Nagle；本篇是它的「动手实现」篇
- [[Socket 通讯与心跳重连机制]] —— 连接建立、心跳、重连、幂等重发；本篇补上「消息边界」这一环
- [[Unity线程模型 — 子线程为什么不能碰Transform]] —— 为什么 IO 回调必须入队转主线程
- [[可靠 UDP 与 KCP 原理]] —— UDP 上做可靠传输时，分帧同样是自己要解决的第一件事
