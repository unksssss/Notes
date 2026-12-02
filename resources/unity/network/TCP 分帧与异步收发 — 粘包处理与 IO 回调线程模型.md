---
title: "TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型"
type: resource
tags: [unity, 网络, unity面试, Socket, TCP, 粘包, 分帧, 线程模型]
created: "2026-12-02"
updated: "2026-12-02"
status: active
summary: "TCP 是字节流，`Send` 的边界不等于 `Receive` 的边界——分帧是应用层的活。四种边界错位（半包 / 粘包 / 叠加 / 零长度即对端关闭）；三种划界方案与为什么游戏选长度前缀；长度前缀的完整实现（发包加头 + 收包累积缓冲区 `while` 拆包）；APM 异步回调跑在线程池，Unity 侧必须入队 + 主线程泵；服务端 thread-per-client 的真实代价；以及 2026-12-02 Empty 项目里 4 个实证错误（`GetString` 漏 length、`TrimEnd` 丢返回值、`Thread.Sleep(50)` 当分帧、`catch { i-- }` 死循环）。"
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

## 九、面试延伸

1. **`Listen(backlog)` 是什么？** 等待 `Accept` 的**连接队列长度**，不是并发数、不是线程数。队列满了新连接会被拒（或按系统策略重传 SYN）。
2. **`Accept` 返回新 socket，为什么？** 监听 socket 只负责「门口接待」，返回的新 socket 代表这一个客户端，后续收发全用它。详见 [[Socket 通讯与心跳重连机制]]。
3. **粘包能靠 `TCP_NODELAY` 解决吗？** 不能。`NoDelay` 只是关掉 Nagle 的攒包，减少延迟；边界问题依然存在。
4. **为什么游戏用 UDP 还要自己做可靠？** 因为 TCP 的队头阻塞会让过期数据拖住后续数据；但 UDP 上做可靠传输，**分帧同样要自己做**（KCP 帮你做了，见 [[可靠 UDP 与 KCP 原理]]）。
5. **`Receive` 返回 0 意味着什么？** 对端正常关闭（FIN）。这是**唯一**可靠的「优雅断开」信号，异常断开（拔网线）它不会给你。

## 十、自测五问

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
