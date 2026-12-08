---
title: "Nagle 算法与 IO 模型 — 40ms 陷阱、epoll 与并发连接"
type: resource
tags: [unity, network, socket, 面试]
created: "2026-12-08"
updated: "2026-12-08"
status: active
summary: "小包请求/响应偶发 40ms 延迟 = Nagle（发送方攒包等 ACK）+ Delayed ACK（接收方等捎带）互等，抓包特征与 TCP_NODELAY 修法；五大 IO 模型两个维度（阻塞/非阻塞 × 同步/异步）、select/poll/epoll 差异、thread-per-client 的 C10K 代价，对照 EmptyServer 一连接一线程 + Thread.Sleep(100)"
source: "lpqz《网络编程核心技术面》（作者面字节 IO 模型聊 40 分钟）；alishangtian《Socket 选项：SO_REUSEADDR、TCP_NODELAY 与陷阱清单》"
related: ["[[TCP 与 UDP 的区别与游戏选型]]", "[[TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型]]", "[[Socket 通讯与心跳重连机制]]", "[[可靠 UDP 与 KCP 原理]]"]
---

# Nagle 算法与 IO 模型 — 40ms 陷阱、epoll 与并发连接

> 2026-12-08 Day 79 的 Q2（选择全对）与 S2（简答空白）讲透后归档。这两题属于资源库此前的**纯盲区**：`TCP 与 UDP 的区别与游戏选型` 只提了一句「Nagle 坑」，没有延迟模型与并发模型。

## 一、Nagle 算法：它在攒什么

**规则**：一条 TCP 连接上，如果有「已发出但还没被 ACK 的小段」，后续的小写入先攒在发送缓冲里，直到

1. 收到前一个段的 ACK，或
2. 攒够一个 MSS（通常 1460 字节）

才发出去。

**目的**：RFC 896 时代的补丁。每个 TCP 段无论payload 多小都要占 40 字节首部（20 IP + 20 TCP），早期网络里海量 1 字节写入会把带宽吃光。Nagle 用**延迟换吞吐**。

**默认状态**：RFC 9293（现行 TCP 标准）下，多数操作系统默认开启 Nagle。C# 的 `Socket` / `TcpClient` 也默认开。Go 的 net 包和 Node.js 的 HTTP server 默认关——不同客户端库的默认值不同，这一点在压测复现时尤其容易踩。

## 二、40ms 陷阱：两个各自正确的优化互相等

### 2.1 对手方：Delayed ACK

接收方收到数据后**不立即回 ACK**，最多等约 40 ms（RFC 1122 规定上限 0.5s，实际系统常见 40ms），盼着ACK 能捎带在响应数据里一起发回去。这本身也是省包优化。

### 2.2 死锁式互等

经典 write-write-read 模式：

```
客户端 write(请求头)  → 小段发出，未确认
客户端 write(请求体)  → Nagle 扣住，等头部的 ACK
服务端 recv(头)        → 数据收齐了吗？还在等body
服务端                  → Delayed ACK 计时器开始跑，最多 40ms 才发裸 ACK
客户端                  → 收到 ACK 才把 body 发出去
                          ↑ 这 40ms 就是凭空多出来的延迟
```

**抓包特征**（判断是不是 Nagle 的证据链）：

1. 一个小数据段发出；
2. 一段 ~40.0 ms 的静默；
3. 对端发来一个**不带数据的裸 ACK**；
4. 发送方紧接着才发下一个小段。

配套现象：**服务端 CPU 很低**、延迟直方图里**聚集在一个固定值**（40ms 附近）、提高负载后延迟地板反而消失（大 body 填满 MSS，Nagle 不再扣包）。

### 2.3 修法

| 做法 | 说明 |
|:----|:-----|
| `socket.NoDelay = true` / `tcpClient.NoDelay = true` | 关掉 Nagle，小段立刻发。**游戏/实时 RPC 的标准做法** |
| 把头 + 正文合并成**一次 Write** | 从源头消除 write-write-read，比关 Nagle 更根本 |
| 接收方 `TCP_QUICKACK`（Linux） | 关延迟确认，但通常只改发送方就够了 |

⚠️ **代价要说清**：关掉 Nagle 后 1 字节 write 又变成 41 字节包，RFC 896 要治的病回来了。所以只对「延迟敏感的小消息」关；流式大块传输留着更省带宽。

⚠️ **别搞混**：`NoDelay` **不能**解决粘包/拆包。它只是不让发送方攒包，TCP 依然是字节流，没有消息边界——分帧照旧要在应用层做，见 [[TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型]]。

## 三、五大 IO 模型

| 模型 | 数据未就绪时 | 数据拷贝阶段 | 典型 |
|:----|:------------|:------------|:-----|
| 阻塞 IO | 挂起等待 | 阻塞 | 默认 `Socket.Receive` |
| 非阻塞 IO | 立即返回 `WouldBlock` | 阻塞（要自己轮询） | `Blocking = false` + 轮询 |
| IO 多路复用 | 一个线程等多个 fd | 阻塞（在 select/epoll 处） | select / poll / epoll / IOCP |
| 信号驱动 IO | 内核发 SIGIO 通知 | 阻塞 | 少用 |
| 异步 IO | 立即返回 | **内核完成后回调**，不阻塞 | Windows IOCP、`ReceiveAsync` |

### 3.1 两个维度别混

- **阻塞 / 非阻塞**：发起 IO 时数据没准备好，是**挂起**还是**立即返回错误**。
- **同步 / 异步**：数据从内核空间拷贝到用户空间这一步，是**自己等**还是**内核完成后通知你**。

前四种（阻塞、非阻塞、多路复用、信号驱动）**全是同步 IO**，只有第五种是异步 IO。这是面试区分度最高的点。

### 3.2 select / poll / epoll

| | select | poll | epoll |
|:--|:-------|:-----|:------|
| fd 数量 | 通常 1024 上限 | 无硬上限，但线性扫描 | 无硬上限 |
| 每次调用 | 把 fd_set **全量拷贝**进内核 | 全量拷贝 pollfd 数组 | 注册一次，后续 `epoll_wait` 只取就绪 |
| 复杂度 | O(n) 轮询 | O(n) 轮询 | O(就绪数) 事件回调 |
| 触发方式 | 水平触发 | 水平触发 | 水平 / 边缘触发（LT / ET） |

**为什么 epoll 强**：连接数大但**活跃连接少**的场景（长连接网关），select/poll 每次都要把上千个 fd 扫一遍，epoll 只处理真正就绪的那些。连接少且都活跃时，epoll 未必更快。

Windows 对应的是 **IOCP**（完成端口），C# 的 `BeginReceive` / `ReceiveAsync` 底层就是它——回调跑在线程池线程上，不是你的主线程。

## 四、对照 EmptyServer：一连接一线程 + `Thread.Sleep(100)`

当前 `SocketServer` 的写法：

```csharp
// 每个 Accept 到一个客户端就 new Thread(ClientController)...
// 广播时 Thread.Sleep(100) 顶班
// clientLst 是无锁 List，catch { i--; } 原地兜底
```

**问题链**：

1. **线程数 = 连接数**。默认线程栈约 1 MB，1000 连接 ≈ 1 GB 虚拟地址空间；线程上下文切换成本随数量暴涨 → 经典 **C10K 问题**。
2. **绝大多数线程在阻塞空等**（等 `Receive`），CPU 却要为它们付调度费。
3. `Thread.Sleep(100)` 把延迟下限钉死在 100 ms，突发消息还攒成一批。
4. 无锁 `List` + `catch { i--; }`：并发 Add/Remove 会破坏内部结构，`i--` 在异常时把索引退回去重试，可能原地死循环。

**正确方向**：

- 用 `SocketAsyncEventArgs`（对象池化，避免每次分配）或 `await socket.ReceiveAsync`（底层 IOCP），一个线程服务大量连接；
- 需要跨线程共享的集合用 `ConcurrentDictionary` / `ConcurrentQueue`，别靠 Sleep 让路；
-  broadcast 失败时 **Remove 并 break**，不要 `i--`。

## 五、面试延伸

1. **Nagle 和 Delayed ACK 谁的问题？** 两个都对，合起来才出错。定位看抓包：裸 ACK 之后立刻有数据是特征。
2. **`TCP_NODELAY` 会让连接更快吗？** 对小的请求/响应会（消除 40ms 地板），对大块传输没帮助，还会增加包数。
3. **什么时候不该关 Nagle？** 大量微小写入且吞吐优先（日志流、遥测上报）。
4. **一连接一线程什么时候够用？** 内网、几十个连接的工具型服务；超过几百就要换 IO 多路复用。
5. **`SO_REUSEADDR` 呢？** 让 TIME_WAIT 的端口能被重新 bind；Windows 上的语义接近 Linux 的 `SO_REUSEPORT`，能引发端口劫持，跨平台要小心。

## 六、自测三问

1. 抓包看到请求间隔稳定 40.0ms、服务端 CPU 很低，你怎么确认是 Nagle 而不是业务慢？
2. 同步 IO 和异步 IO 的分界到底在哪一步？
3. 你的服务端现在 500 个长连接，每个线程 `Sleep(100)` 广播一次——说清它会怎么死，以及 IoCP 版本怎么写。
