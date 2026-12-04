---
title: "Protobuf 序列化 — proto3 语法、线格式与 Unity 接入"
type: resource
tags: [csharp, network, protobuf, serialization]
created: "2026-12-04"
updated: "2026-12-04"
source: "灯皇 2026-12-04 在 Empty/EmptyServer 把 JSON 协议迁到 Protobuf（protoc 36.2 + Google.Protobuf）"
status: active
---

# Protobuf 序列化 — proto3 语法、线格式与 Unity 接入

## 核心认知

**Protobuf 不是「更小的 JSON」，而是「schema 驱动 + 字段号寻址」的二进制协议。**

三句话定性：

1. **schema 是契约**：`.proto` 是唯一真相，C#/Java/Go 的类都是 `protoc` 从它生成的。JSON 靠字符串 key 自描述，Protobuf 靠**字段号**定位——所以线上传输不带 key，只有 `tag + value`。
2. **省的是「重复的 key」和「字符串数字」**：`{"account":"abc"}` 传 17 字节，protobuf 是 `0x12 0x03 'a' 'b' 'c'` 共 5 字节。字段越多、嵌套越深，差距越大；单字段小消息差距有限。
3. **代价是「不可读 + 必须有 schema」**：抓包看到的是 `08 01 12 03 ...`，没有 `.proto` 谁也解不出来。调试期比 JSON 痛苦，这是它唯一的真实成本。

> 游戏项目选它的理由通常不是体积，而是：**解析零反射、无字符串分配、跨语言一致**。JSON 在 Unity 里每次 `JsonConvert.DeserializeObject` 都要走反射 + 建一堆 string，战斗帧里高频收发会直接变成 GC 尖峰。

---

## 一、proto3 语法要点

```proto
syntax = "proto3";                       // 必须第一行（除注释/空行），不写默认 proto2

option csharp_namespace = "Server.Protobuf";  // 生成代码的命名空间，强烈建议显式写

message BaseMessage {
  int32 type = 1;        // = 1 是字段号，不是默认值
  bytes payload = 2;     // 具体消息序列化后的字节，按 type 再解
}
```

**字段号规则（比语法更容易踩）**

- 范围 `1 ~ 536,870,911`，其中 `19000~19999` 保留给 protobuf 内部，不能用。
- **1~15 的 tag 只占 1 字节**（`field_number << 3 | wire_type` 结果 < 128 才能单字节 varint），16 以上占 2 字节 → **高频字段用小号，这是免费的优化**。
- 字段号一旦上线**不能改、不能复用**。删字段要写 `reserved 5;`，否则以后有人复用 5 号，老客户端会把它解成旧类型——这是 protobuf 最经典的线上事故。
- 字段号不要求连续，也不要求和声明顺序一致。

**proto3 的标量默认值**

| 类型 | 默认值 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `int32/int64` | `0` | `string` | `""` |
| `bool` | `false` | `bytes` | 空字节串 |
| `enum` | **第一个枚举值（必须是 0）** | `message` | `null` |

**关键差异：proto3 的标量字段「等于默认值时不序列化」**。`type = 0` 的字段根本不会出现在字节流里，对端解出来还是 0——**「没设置」和「设成了 0」在线上完全无法区分**。详见第四节。

---

## 二、线格式（wire format）—— 手算字节数的基础

每条字段的编码是：

```
tag(varint) = (field_number << 3) | wire_type
value       按 wire_type 编码
```

**wire_type 只有 5 种**

| wire_type | 含义 | 用于 |
| --- | --- | --- |
| 0 | Varint | `int32/int64/uint32/uint64/bool/enum/sint32/sint64` |
| 1 | 64-bit | `fixed64/sfixed64/double` |
| 2 | Length-delimited | `string/bytes/嵌套 message/packed repeated` |
| 5 | 32-bit | `fixed32/sfixed32/float` |
| 3/4 | Start/End group | 已废弃，proto3 不允许 |

**varint 规则**：每字节低 7 位是数据、最高位是「还有后续」标志。所以 `0~127` 占 1 字节，`128~16383` 占 2 字节。

- `int32 = 300` → `0xAC 0x02`（300 = 0b100101100 → 低 7 位 `0101100`=0x2C 加续位 `0xAC`，剩 `10`=2）
- **负数坑**：`int32 = -1` 按补码当无符号处理，要 **10 字节**。频繁传负数必须用 `sint32`（zigzag：`n>=0 → 2n`，`n<0 → -2n-1`），`-1` 变 `1`，1 字节搞定。

**手算示例**：`BaseMessage { type = 1, payload = <3 字节> }`

```
type=1     → tag = (1<<3)|0 = 0x08，value = 0x01          → 2 字节
payload    → tag = (2<<3)|2 = 0x12，len = 0x03，内容 3 字节 → 5 字节
合计 7 字节
```

（JSON 等价物 `{"type":1,"payload":"..."}` 光 key 就 17 字节。）

---

## 三、`bytes payload` 外层包 vs 嵌套 message

两种「消息套消息」写法，语义完全不同：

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
| 扩展 | **加协议只改 proto 一处**（新 message + 新 type 值） | 每加一种消息都要往外层 message 加字段、重新生成两端 |
| 缺点 | 二级解包要自己写分发、类型不安全（`type` 与 `payload` 内容靠约定） | 外层 message 会随协议膨胀；`Any` 需要 type_url + 注册表 |

**结论**：协议种类会持续增加的场景（登录/注册/心跳/战斗指令…）选 A，一条长连接上跑几十种消息时 A 的扩展成本几乎为零；只有固定几种消息的小系统用 B 更省事。

---

## 四、proto3 的 presence 问题（最容易埋雷的一节）

proto3 初版**取消了 `required/optional`**，标量字段一律「默认值即不存在」。后果：

```proto
message BaseMessage {
  int32 type = 1;   // 0 = Register, 1 = Login  ← 注释里这么写就埋雷了
}
```

- 客户端发 `type = 0`（Register）→ **该字段被整体省略**，线上只剩 payload。
- 服务端解出来 `type == 0` → 恰好也是 Register，**看起来能跑**。
- 但一旦出现「客户端漏设 type」或「服务端想区分『这条消息没带 type』」，就永远分不清了。**0 号枚举值应该是 `UNSPECIFIED`/`NONE`，业务值从 1 开始**——这是 protobuf 的硬约定。

**三种恢复 presence 的手段**

| 手段 | 写法 | 代价 |
| --- | --- | --- |
| `optional` 关键字（3.15+ 恢复） | `optional int32 type = 1;` | 生成 `HasType` + 私有 `_hasType`，多 1 字节 tag 语义（实际靠合成 oneof 实现），**序列化体积略增** |
| 包一层 `google.protobuf.Int32Value` | `Int32Value type = 1;` | 多一层 message 头（2 字节），且要 import wrappers.proto |
| 用 0 表示「未设置」 | 约定俗成 | 零成本，但业务值必须从 1 开始 |

> 记忆锚点：**proto3 的「没设置」不是 `null`，是「等于默认值」。** 想表达 null 就必须上 `optional` 或 wrapper。

---

## 五、protoc 生成流程

```bash
# 目录约定（本项目实际布局）
#   protoc-36.2-win64/bin/src/*.proto   ← 源
#   protoc-36.2-win64/bin/gen/*.cs      ← 生成物
#   protoc-36.2-win64/bin/message.bat   ← 批处理

protoc.exe --proto_path=src --csharp_out=gen AccountData.proto
```

- `--proto_path`（`-I`）：**import 的搜索根目录**，不是输出目录。`BaseMessage.proto` 里若写 `import "AccountData.proto";`，就靠它找到。
- `--csharp_out`：输出目录，会按 `option csharp_namespace` 生成命名空间。
- 其它语言：`--cpp_out` / `--java_out` / `--python_out`，可一次生成多语言（**这是「跨语言一致」的落地方式**）。
- ⚠️ **批处理只写一个文件名就只编一个文件**。三个 proto 要么写三行，要么 `--csharp_out=gen src/*.proto`（Windows 下 `*.proto` 由 protoc 自己展开，cmd 不会展开通配符，所以要确认 protoc 版本支持）。生成物还要**手工复制进项目目录**——这一步迟早会忘，正解是把 `--csharp_out` 直接指到项目里，或者用 `.csproj` 的 `Protobuf` Target 做编译期生成。

**生成物结构（看懂就不用怕它）**

| 成员 | 作用 |
| --- | --- |
| `XxxReflection.Descriptor` | 静态构造里 `FileDescriptor.FromGeneratedCode(base64, ...)`，把 `.proto` 的 descriptor 以 base64 内嵌进代码 → **运行时不需要 `.proto` 文件** |
| `MessageParser<T> Parser` | 无状态解析器，`Parser.ParseFrom(byte[])` / `MergeFrom` |
| `partial class T : IMessage<T>, IBufferMessage` | `IBufferMessage` 是高性能路径（`ref WriteContext`/`ref ParseContext`），可用 `GOOGLE_PROTOBUF_REFSTRUCT_COMPATIBILITY_MODE` 关掉（老 Unity / 不支持 ref struct 的环境） |
| `CalculateSize()` | 序列化前预计算字节数 → 可预分配 buffer，避免 MemoryStream 扩容 |
| `WriteTo / MergeFrom` | 底层编解码，`switch(tag)` 里就是 `case 8:` / `case 18:`（即 tag 常量） |

---

## 六、C# 运行时 API（CodedOutputStream / CodedInputStream）

`IMessage.ToByteArray()` 是最省事的写法，但它内部 `new byte[CalculateSize()]` —— **每次分配一个数组**。要复用 buffer 或自己控制封包时，直接用 Coded 流：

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

**三条硬规则**

1. **`WriteMessage` ↔ `ReadMessage` 是配对的**（都是 length-delimited、无 tag）。写成 `WriteMessage` + `Parser.ParseFrom` 也能work（ParseFrom 解整段），但 `WriteMessage` + 裸 `ReadTag` 循环会错位。
2. **`Flush()` 不能省**。`CodedOutputStream` 有内部缓冲，不 Flush 直接 `ToArray()` 会拿到空数组或截断数据——这是「序列化出来是 0 字节」的头号原因。
3. **`ReadMessage` 遇到截断/脏数据抛 `InvalidProtocolBufferException`**，不在业务 try/catch 里就会带走整条接收线程。收包处必须 catch 并断开该连接。

**标量也有对应的 `WriteInt32` / `ReadInt32`**（无 tag、纯 varint），适合传长度头、协议号这类裸整数：

```csharp
codedOutput.WriteInt32(value);   // 只写 varint，不写 tag
int v = input.ReadInt32();       // 只读 varint
```

> 注意：`WriteInt32` 写的是**原始 varint 无符号值**，负数照样 10 字节。长度头永远不会是负数，所以这里无所谓；但业务字段该用 `sint32`。

---

## 七、Unity 侧接入

**1. 运行时 DLL 放进 `Assets/Plugins/`**

```
Assets/Plugins/Google.Protobuf.dll                        (560 KB)
Assets/Plugins/System.Runtime.CompilerServices.Unsafe.dll (23 KB)  ← 别漏
```

- `Google.Protobuf` 的 netstandard2.0 目标依赖 `System.Runtime.CompilerServices.Unsafe`（`Span`/`Unsafe.As` 那套）。**只放主 DLL，Unity 会在编译或运行时报找不到 `Unsafe` 类型**——这是接入期最常见的「明明放了 dll 还是报错」。
- 若项目还依赖 `System.Memory` / `System.Buffers`，同样要一起放（版本必须与 dll 的依赖声明一致，别混版本）。
- **API Compatibility Level** 建议 `.NET Standard 2.1`（或 `.NET Framework`）。设成 `.NET Standard 2.0` 时部分 `Span` 重载缺失，会编译不过。

**2. IL2CPP 下的额外要求**

- protobuf 的反射路径（`FileDescriptor`、`JsonFormatter`）大量用 `System.Reflection`，IL2CPP 会**裁剪掉没被静态引用的成员** → 需要 `link.xml` 保留整个 `Google.Protobuf` 程序集：

```xml
<linker>
  <assembly fullname="Google.Protobuf" preserve="all"/>
</linker>
```

- 只做「生成类 + ParseFrom/ToByteArray」的话，AOT 一般没问题（生成类里没有泛型虚方法调用）；一旦上 `Any` / `JsonFormatter` / 动态 `MessageDescriptor` 查表，就要重点验证 iOS。

**3. 包体**：560 KB 的 DLL 是纯托管代码，IL2CPP 转 C++ 后会膨胀 2~3 倍。只为一个登录协议引入它，包体账要算清楚。

**4. 命名冲突（本项目马上会撞）**

服务端生成的类在 `Server.Protobuf.AccountData`，而客户端 `Scripts/Global/AccountData.cs` 里已有一个**全局命名空间**的 `AccountData`。客户端一旦也生成同名协议类并 `using Server.Protobuf;`，所有 `new AccountData(...)` 都会 `CS0104 ambiguous reference`。

正解：**协议命名空间两端统一成中性名**（如 `Empty.Protocol`），业务模型与协议模型不同名（`AccountModel` vs `AccountData`）。顺手还能把 `.proto` 抽成共享目录/共享类库，避免「改协议要改两处」。

---

## 八、服务端接入（.NET）

两种引法：

| 方式 | 写法 | 适用 |
| --- | --- | --- |
| NuGet | `<PackageReference Include="Google.Protobuf" Version="3.36.2"/>` | 正常项目，首选 |
| 源码工程引用 | `<ProjectReference Include="..\Google.Protobuf\Google.Protobuf.csproj"/>` | 要改源码 / 离线 / 与客户端 dll 严格同版本 |

本项目用了第二种（把 `protobuf-36.2` 源码里的 `csharp/src/Google.Protobuf` 建成工程引用），好处是**能与 Unity 侧 dll 同源同版本**，坏处是解决方案变重、编译变慢。

`csproj` 里 `<ImplicitUsings>enable</ImplicitUsings>` 会自动 `using System.IO;` 等常用命名空间，所以 `ProtobufferTool.cs` 里没写 `using System.IO;` 也能用 `MemoryStream`——**换到 Unity（无隐式 using）就必须补上**，这是两端复制代码时的高频编译错误。

---

## 九、和「分帧」的关系（别把两层长度搞混）

一条 TCP 流上要区分**两层长度**：

```
[4 字节消息总长][BaseMessage: type + payload(长度前缀 + 内容)]
 └── 应用层分帧 ──┘└──── protobuf 自己的 length-delimited ────┘
```

- 外层 4 字节是**你定的**（解决粘包/半包），protobuf 完全不参与。
- 内层长度前缀是 `WriteMessage` 写的，**只描述这一条 message 多长**。
- 常见错误：把 `WriteMessage` 的输出当成「一整帧」直接 `Send`，然后对端 `Receive` 一次就当一条消息 → 粘包时 `ReadMessage` 会把后一条的字节也吞进去，报 `InvalidProtocolBufferException` 或解出脏字段。
- 正确顺序：**先 `CalculateSize()` / 序列化拿到 body，再拼 4 字节长度头，一次 `Send` 整个 buffer**（`Send` 也可能只发一部分，要循环发到发完）。

详见 📎 [[TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型]]。

---

## 易错点清单

1. **`Flush()` 忘了** → 序列化结果 0 字节 / 截断。
2. **`WriteMessage` 配 `ReadTag` 循环** → 字节错位，解出乱值。
3. **字段号复用已删字段** → 老客户端把新字段解成旧类型（必须 `reserved`）。
4. **0 号枚举值当业务值** → 与「未设置」不可区分。
5. **`int32` 传负数** → 10 字节；用 `sint32`。
6. **只放 `Google.Protobuf.dll` 不放 `Unsafe.dll`** → Unity 报类型找不到。
7. **IL2CPP 未保留程序集** → 真机 `JsonFormatter`/`Any` 抛 `NotSupportedException`。
8. **proto 改了没重新生成** → 两端字段号不一致，静默解出错误数据（最阴的一种，不报错）。
9. **生成物手工复制忘了** → 改了 `.proto` 但项目里还是旧代码。
10. **两端类名撞车** → `CS0104 ambiguous reference`。

---

## 面试延伸

- **Protobuf 为什么比 JSON 快？** ①无字符串 key（字段号寻址）②varint 变长整数 ③无反射/无字符串分配 ④schema 已知可直接生成解析代码。不是「二进制」本身快，而是省了「把字符串变回结构」这一步。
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
