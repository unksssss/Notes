---
title: "Protobuf 序列化 — proto3 语法、线格式与 Unity 接入"
type: resource
tags: [csharp, network, protobuf, serialization]
created: "2026-12-04"
updated: "2026-12-08"
source: "灯皇 2026-12-04 在 Empty/EmptyServer 把 JSON 协议迁到 Protobuf（protoc 36.2 + Google.Protobuf）"
status: active
---

# Protobuf 序列化 — proto3 语法、线格式与 Unity 接入

## 核心认知：这篇笔记只回答一条问题

**为什么把登录/注册协议从 JSON 换成 Protobuf，换完之后要面对什么。**

全文按一条因果链展开，不是知识点清单：

1. 先看 JSON 在「高频小包」场景下具体哪里不够用（第一节）；
2. 针对每个痛点，Protobuf 做了一个设计选择（第二节）——**这一节是全文骨架，后面每一节都在展开其中一格**；
3. 由这些选择自然引出必须遵守的规则和坑（第三～五节）；
4. 最后才是「怎么真正接进项目」（第六～七节）。

读的时候抓住一句话：**Protobuf 省的不是「二进制」本身，而是「把字符串变回结构」这一步。**

---

## 一、起点：JSON 在游戏网络里到底哪里不够用

先不要想 Protobuf 是什么，只看 `ClientSocket` 每天在干什么：登录、注册、心跳，都是**几十字节的小包，每秒可能几十上百次**。

把 `{"account":"abc","password":"123"}` 这样的消息放进这个场景，三个问题会依次暴露：

**① 同样的 key 被反复传输。** key 占了消息的大部分字节，而且每条消息都要重传一遍。

**② 解析成本高。** `JsonConvert.DeserializeObject<T>` 要反射读属性名、为每个字符串 key 建 string 对象。单次看不出来，放在高频收发里就是一堆短命对象 → GC 尖峰 → 卡顿。

**③ 没有强制契约。** JSON 自己描述不了「account 是第几个字段、类型是什么」，两端靠字段名字符串对齐。改一处忘了改另一处，往往到运行时才炸，甚至静默解错。

> 但 JSON 不是差，是**用错了地方**。配置表要人读人改、要 git diff、要策划编辑，这些恰恰是文本格式的优势。所以结论应该是：**机器对机器、高频、体积敏感 → Protobuf；人要参与编辑 → JSON/文本。**

---

## 二、Protobuf 的三个设计选择（全文骨架）

上面三个痛点，各对应 Protobuf 的一个设计选择。这张表是后面所有内容的来源：

| JSON 的痛点 | Protobuf 的设计选择 | 由此带来的后果（后面展开） |
| --- | --- | --- |
| key 反复传输 | **schema 是契约**：`.proto` 定义字段号，线上只传 `tag + value`，key 根本不上线 | 不可读、必须有 `.proto` 才能解；字段号一旦上线不能改 → 第三节 |
| 反射解析慢且分配多 | **代码生成**：`protoc` 从 schema 直接生成 C# 类，解析是 `switch(tag)` 直接赋值 | 改协议必须重新生成、两端版本必须一致 → 第六节 |
| 数字也是字符串 | **varint 二进制编码**：小整数只占 1 字节 | 负数反而变 10 字节、字段号大小影响体积 → 第四节 |

收益可以量化：

- `{"account":"abc"}` = **17 字节**；protobuf = `0x12 0x03 'a' 'b' 'c'` = **5 字节**。
- 字段越多、嵌套越深，差距越大；**单字段小消息差距有限**——别指望换成 protobuf 就解决所有体积问题。

代价只有一个，但很实在：**抓包看到的是 `08 01 12 03 ...`，没有 `.proto` 谁也解不出来**。调试期比 JSON 痛苦，这是你为前两点付的账。

---

## 三、展开第一格：schema 怎么写，以及字段号为什么要小心

既然「字段号」取代了 key 成为寻址方式，字段号的规则就变成了协议本身的一部分——它比语法更容易踩。

```proto
syntax = "proto3";                            // 必须第一行（除注释/空行），不写默认 proto2
option csharp_namespace = "Empty.Protocol";   // 生成代码的命名空间，两端统一成中性名

message BaseMessage {
  int32 type = 1;        // = 1 是字段号，不是默认值
  bytes payload = 2;     // 具体消息序列化后的字节，按 type 再解
}
```

**字段号规则（按「为什么」记）**

- `1~15` 的 tag 只占 1 字节（因为 `field_number << 3 | wire_type` 要 < 128 才能单字节 varint），16 以上占 2 字节 → **高频字段放小号，这是免费的优化**。
- 范围 `1 ~ 536,870,911`，其中 `19000~19999` 是 protobuf 内部保留，不能用。不要求连续，也不要求按声明顺序。
- **一旦上线不能改、不能复用**。删字段要写 `reserved 5;`：否则以后有人把 5 号用作新字段，老客户端会把它解成旧类型，而且不报错——这是 protobuf 最经典的线上事故。

**默认值与 presence：这一节最容易埋雷**

因为字段号取代了 key，「字段没出现」在线上就只能用「默认值」表示。proto3 的标量默认值是：

| 类型 | 默认值 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `int32/int64` | `0` | `string` | `""` |
| `bool` | `false` | `bytes` | 空字节串 |
| `enum` | **第一个枚举值（必须是 0）** | `message` | `null` |

于是 **`type = 0` 的字段根本不会被序列化**——线上只剩 payload，对端解出来还是 0，看起来「能跑」。但如果注释里写 `0 = Register, 1 = Login`，那「客户端漏设 type」和「客户端明确发 Register」就永远分不清了。

**硬约定：0 号枚举值必须是 `UNSPECIFIED`/`NONE`，业务值从 1 开始。** 真要区分「没设置」和「设成默认值」，有三种手段：

| 手段 | 写法 | 代价 |
| --- | --- | --- |
| `optional`（3.15+ 恢复） | `optional int32 type = 1;` | 生成 `HasType`，底层靠合成 oneof 实现，体积略增 |
| 包 `google.protobuf.Int32Value` | `Int32Value type = 1;` | 多一层 message 头（2 字节），要 import wrappers.proto |
| 用 0 表示「未设置」 | 约定俗成 | 零成本，但业务值必须从 1 开始 |

> 记忆锚点：**proto3 的「没设置」不是 `null`，是「等于默认值」。**

---

## 四、展开第二格：字段号怎么变成字节（线格式）

字段号既然要上线传输，就得规定它和值怎么排成字节。每条字段的编码固定是：

```
tag(varint) = (field_number << 3) | wire_type
value       按 wire_type 编码
```

`wire_type` 只有 5 种，常用的就 3 种：

| wire_type | 含义 | 用于 |
| --- | --- | --- |
| 0 | Varint | `int32/int64/uint32/uint64/bool/enum/sint32/sint64` |
| 1 | 64-bit | `fixed64/sfixed64/double` |
| 2 | Length-delimited | `string/bytes/嵌套 message/packed repeated` |
| 5 | 32-bit | `fixed32/sfixed32/float` |
| 3/4 | Start/End group | 已废弃，proto3 不允许 |

**varint 规则**：每字节低 7 位是数据、最高位是「还有后续」标志。所以 `0~127` 占 1 字节，`128~16383` 占 2 字节——这就是第二节说的「数字也是字符串」问题被解决的方式，也是字段号 1~15 更省的原因。

- `int32 = 300` → `0xAC 0x02`（300 的低 7 位 `0101100` 加续位 = `0xAC`，剩下 `10` = `0x02`）。
- **负数坑**：`int32 = -1` 按补码当无符号处理，要 **10 字节**。频繁传负数必须用 `sint32`（zigzag：`n>=0 → 2n`，`n<0 → -2n-1`），`-1` 变 `1`，1 字节搞定。

**手算示例**：`BaseMessage { type = 1, payload = <3 字节> }`

```
type=1     → tag = (1<<3)|0 = 0x08，value = 0x01          → 2 字节
payload    → tag = (2<<3)|2 = 0x12，len = 0x03，内容 3 字节 → 5 字节
合计 7 字节
```

（JSON 等价物 `{"type":1,"payload":"..."}` 光 key 就 17 字节。到这里第二节那张表的两格就闭环了。）

---

## 五、协议种类多了以后：外层包怎么组织

schema 和线格式解决的是「一条消息怎么编码」，但你的长连接上会跑登录、注册、心跳、战斗指令……这些消息怎么区分？

两种写法，语义完全不同：

```proto
// A. bytes 二级解包（本项目采用）
message BaseMessage { int32 type = 1; bytes payload = 2; }

// B. 嵌套 message（或 google.protobuf.Any）
message BaseMessage { int32 type = 1; AccountData account = 2; TipsMessage tips = 3; }
```

| | A. `bytes payload` | B. 嵌套 message |
| --- | --- | --- |
| 线上字节 | `type + 长度前缀 + 原始字节` | 同（嵌套 message 也是 length-delimited） |
| 解包 | 先解外层，再按 `type` 手工 `ReadMessage<T>` / `Parser.ParseFrom` | 一次解完，多态字段全在 |
| 扩展 | **加协议只改 proto 一处**（新 message + 新 type 值） | 每加一种消息都要往外层加字段、重新生成两端 |
| 缺点 | 二级解包要自己写分发，`type` 与内容靠约定（类型不安全） | 外层随协议膨胀；`Any` 需要 type_url + 注册表 |

**结论**：协议种类会持续增加的场景选 A——一条长连接跑几十种消息时，A 的扩展成本几乎为零；只有固定几种消息的小系统用 B 更省事。

---

## 六、展开第三格：生成代码怎么真正接进项目

前面都在讲「协议长什么样」，从这里开始讲「怎么让它跑起来」。四步按依赖顺序排列：先生成代码 → 再搞定序列化 API → 再让 Unity 能编译 → 最后让服务端引用同一套协议。

### 1. 先用 protoc 生成 C# 类

```bash
# 本项目实际布局
#   protoc-36.2-win64/bin/src/*.proto   ← 源
#   protoc-36.2-win64/bin/gen/*.cs      ← 生成物
#   protoc-36.2-win64/bin/message.bat   ← 批处理

protoc.exe --proto_path=src --csharp_out=gen AccountData.proto
```

- `--proto_path`（`-I`）是 **import 的搜索根目录**，不是输出目录。`BaseMessage.proto` 里 `import "AccountData.proto";` 就靠它找到。
- `--csharp_out` 是输出目录，命名空间来自 `option csharp_namespace`。
- `--cpp_out` / `--java_out` / `--python_out` 可一次生成多语言——**这就是第二节「跨语言一致」的落地方式**。
- ⚠️ 批处理只写一个文件名就只编一个文件。三个 proto 要么写三行，要么 `--csharp_out=gen src/*.proto`（Windows 下 cmd 不展开通配符，要确认 protoc 版本支持）。生成物还要手工复制进项目——这一步迟早会忘，正解是把 `--csharp_out` 直接指到项目里，或用 `.csproj` 的 `Protobuf` Target 编译期生成。

**生成物结构（看懂就不用怕它）**

| 成员 | 作用 |
| --- | --- |
| `XxxReflection.Descriptor` | 静态构造里 `FileDescriptor.FromGeneratedCode(base64, ...)`，把 `.proto` 的 descriptor 以 base64 内嵌 → **运行时不需要 `.proto` 文件** |
| `MessageParser<T> Parser` | 无状态解析器，`Parser.ParseFrom(byte[])` / `MergeFrom` |
| `partial class T : IMessage<T>, IBufferMessage` | `IBufferMessage` 是高性能路径（`ref WriteContext`/`ref ParseContext`），可用 `GOOGLE_PROTOBUF_REFSTRUCT_COMPATIBILITY_MODE` 关掉 |
| `CalculateSize()` | 序列化前预计算字节数 → 可预分配 buffer，避免 MemoryStream 扩容 |
| `WriteTo / MergeFrom` | 底层编解码，`switch(tag)` 里就是 `case 8:` / `case 18:`（tag 常量）——第二节说的「无反射」就在这里 |

### 2. 用 Coded 流控制序列化（可选，但要懂）

生成类自带 `message.ToByteArray()`，最省事，但内部 `new byte[CalculateSize()]`——**每次分配一个数组**。要复用 buffer 或自己控制封包时，直接用 Coded 流：

```csharp
// 序列化：写进可复用的 MemoryStream
public static byte[] SerializeIMessage(IMessage message)
{
    using (MemoryStream ms = new MemoryStream())
    {
        CodedOutputStream codedOutput = new CodedOutputStream(ms);
        codedOutput.WriteMessage(message);   // 写「长度前缀 + 内容」，不带 tag
        codedOutput.Flush();                 // ← 必须 Flush，否则缓冲区里的字节没落到 ms
        return ms.ToArray();
    }
}

// 反序列化：必须与 WriteMessage 配对用 ReadMessage
public static T DeserializeIMessage<T>(byte[] bytes) where T : IMessage, new()
{
    CodedInputStream input = new CodedInputStream(bytes);
    T msg = new T();
    input.ReadMessage(msg);                  // 读长度前缀，再按长度解内容
    return msg;
}
```

三条硬规则：

1. **`WriteMessage` ↔ `ReadMessage` 是配对的**（都是 length-delimited、无 tag）。写成 `WriteMessage` + `Parser.ParseFrom` 也能 work（`ParseFrom` 解整段），但 `WriteMessage` + 裸 `ReadTag` 循环会错位。
2. **`Flush()` 不能省**。`CodedOutputStream` 有内部缓冲，不 Flush 直接 `ToArray()` 会拿到空数组或截断数据——这是「序列化出来是 0 字节」的头号原因。
3. **`ReadMessage` 遇到截断/脏数据抛 `InvalidProtocolBufferException`**，不在业务 try/catch 里就会带走整条接收线程。收包处必须 catch 并断开该连接。

`WriteInt32` / `ReadInt32` 只写裸 varint、不带 tag，适合传长度头、协议号这类整数；负数照样 10 字节，业务字段该用 `sint32`。

### 3. Unity 侧：让 dll 和 IL2CPP 都能过

代码生成好了，还要让 Unity 能编译、真机能跑。这里四个坑按出现顺序排列：

- **DLL**：`Assets/Plugins/` 放 `Google.Protobuf.dll`（560 KB）**和** `System.Runtime.CompilerServices.Unsafe.dll`（23 KB）。后者是 netstandard2.0 目标的依赖，**只放主 DLL 会报找不到 `Unsafe` 类型**；若还依赖 `System.Memory` / `System.Buffers` 同样要一起放，版本别混。API Compatibility Level 建议 `.NET Standard 2.1`——设成 2.0 时部分 `Span` 重载缺失。
- **IL2CPP**：protobuf 的反射路径（`FileDescriptor`、`JsonFormatter`）大量用 `System.Reflection`，IL2CPP 会裁掉没被静态引用的成员 → 用 `link.xml` 保留整个程序集：

```xml
<linker>
  <assembly fullname="Google.Protobuf" preserve="all"/>
</linker>
```

只生成类 + `ParseFrom/ToByteArray` 一般没问题；一旦上 `Any` / `JsonFormatter` / 动态 `MessageDescriptor` 查表，要重点验证 iOS。

- **包体**：560 KB 的纯托管 DLL，IL2CPP 转 C++ 后会膨胀 2~3 倍。只为一个登录协议引入它，包体账要算清楚。
- **命名冲突**：服务端生成类在 `Server.Protobuf.AccountData`，而客户端 `Scripts/Global/AccountData.cs` 里已有一个全局命名空间的 `AccountData`。客户端一旦生成同名协议类并 `using Server.Protobuf;`，所有 `new AccountData(...)` 都会 `CS0104 ambiguous reference`。**正解：两端协议命名空间统一成中性名（如 `Empty.Protocol`），业务模型与协议模型不同名（`AccountModel` vs `AccountData`），最好把 `.proto` 抽成共享目录/类库，避免「改协议要改两处」。**

### 4. 服务端侧：引用同一套协议

| 方式 | 写法 | 适用 |
| --- | --- | --- |
| NuGet | `<PackageReference Include="Google.Protobuf" Version="3.36.2"/>` | 正常项目，首选 |
| 源码工程引用 | `<ProjectReference Include="..\Google.Protobuf\Google.Protobuf.csproj"/>` | 要改源码 / 离线 / 与客户端 dll 严格同版本 |

本项目用了第二种（把 `protobuf-36.2` 源码里的 `csharp/src/Google.Protobuf` 建成工程引用），好处是**能与 Unity 侧 dll 同源同版本**，坏处是解决方案变重、编译变慢。

另一个两端复制代码时的高频错误：`csproj` 里 `<ImplicitUsings>enable</ImplicitUsings>` 会自动 `using System.IO;`，所以 `ProtobufferTool.cs` 里没写也能用 `MemoryStream`——**换到 Unity（无隐式 using）就必须补上**。

---

## 七、最后一层：Protobuf 不管粘包，分帧还得自己做

到这里协议能编能解了，但直接拿去 `Send` 会踩坑：**protobuf 只负责「一条消息怎么编码」，不负责「TCP 流上哪段是一条消息」**。

一条 TCP 流上要区分**两层长度**：

```
[4 字节消息总长][BaseMessage: type + payload(长度前缀 + 内容)]
 └── 应用层分帧 ──┘└──── protobuf 自己的 length-delimited ────┘
```

- 外层 4 字节是**你定的**（解决粘包/半包），protobuf 完全不参与。
- 内层长度前缀是 `WriteMessage` 写的，**只描述这一条 message 多长**。
- 常见错误：把 `WriteMessage` 的输出当成「一整帧」直接 `Send`，然后对端 `Receive` 一次就当一条消息 → 粘包时 `ReadMessage` 会把后一条的字节也吞进去，报 `InvalidProtocolBufferException` 或解出脏字段。
- 正确顺序：**先序列化拿到 body，再拼 4 字节长度头，一次 `Send` 整个 buffer**（`Send` 也可能只发一部分，要循环发到发完）。

详见 📎 [[TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型]]。

---

## 易错点清单（按上面的链路顺序排）

1. **字段号复用已删字段** → 老客户端把新字段解成旧类型，而且不报错（必须 `reserved`）。
2. **0 号枚举值当业务值** → 与「未设置」不可区分。
3. **`int32` 传负数** → 10 字节；用 `sint32`。
4. **`Flush()` 忘了** → 序列化结果 0 字节 / 截断。
5. **`WriteMessage` 配 `ReadTag` 循环** → 字节错位，解出乱值。
6. **proto 改了没重新生成** → 两端字段号不一致，静默解出错误数据（最阴的一种）。
7. **生成物手工复制忘了** → 改了 `.proto` 但项目里还是旧代码。
8. **只放 `Google.Protobuf.dll` 不放 `Unsafe.dll`** → Unity 报类型找不到。
9. **IL2CPP 未保留程序集** → 真机 `JsonFormatter` / `Any` 抛 `NotSupportedException`。
10. **两端类名撞车** → `CS0104 ambiguous reference`。
11. **把内层长度头当外层分帧** → 粘包时 `ReadMessage` 吞掉下一条。

## 面试延伸

- **Protobuf 为什么比 JSON 快？** 回到第二节那张表：①无字符串 key（字段号寻址）②varint 变长整数 ③无反射/无字符串分配 ④schema 已知可直接生成解析代码。不是「二进制」本身快，而是省了「把字符串变回结构」这一步。
- **Protobuf 能替代 JSON 做配置表吗？** 可以但通常不划算：配置要人读人改、要 diff、要策划编辑 → 文本格式更合适。Protobuf 适合「机器对机器、高频、体积敏感」。
- **Protobuf 支持继承吗？** 不支持。多态用 `oneof` 或 `Any`（`Any` = type_url + bytes，需要注册表）。
- **`repeated` 默认怎么编码？** proto3 标量 `repeated` 默认 **packed**（长度前缀 + 连续 varint），比 proto2 的「每元素一个 tag」省一半。可用 `[packed = false]` 关掉。
- **和 MessagePack / FlatBuffers 怎么选？** MessagePack 无 schema（自描述、更灵活）；FlatBuffers 零拷贝（可直接读 buffer 不反序列化，适合大表/内存映射）；Protobuf 生态最全、跨语言最稳。游戏里「协议」多用 Protobuf，「大配置/大网格」用 FlatBuffers。

## 复杂度 / 性能

- 序列化 O(字段数)，无反射（生成代码里是 `switch(tag)` 直接赋值）。
- 反序列化 O(字节数)，未知字段进 `UnknownFieldSet` 保留（**这保证了「旧客户端收到新字段不炸」的前向兼容**）。
- 单条小消息的分配：`ToByteArray()` 一次 `byte[]`；`Parser.ParseFrom` 一次对象 + 内部 `ByteString` 可能复制。要零分配得用 `IBufferMessage` 的 `ref ParseContext` + 复用 buffer。

## 相关

- 📎 [[TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型]] — 外层 4 字节长度头那半层
- 📎 [[Socket 通讯与心跳重连机制]] — 长连接生命周期
- 📎 [[C# IL 中间语言与编译执行模型]] — 生成代码为什么「没有反射」
- 📎 [[struct 装箱陷阱与值类型原理]] — 序列化里的装箱与分配
