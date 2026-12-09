---
title: Texture2D 与字节互转 — EncodeToPNG、LoadImage 与图集区域拷贝
type: resource
tags:
  - unity
  - 渲染
  - Texture2D
  - 网络
  - 图片编码
created: 2026-12-09
updated: 2026-12-09
status: active
summary: 头像上传链路的完整拆解：Sprite / Texture2D / byte[] 三个对象的边界与互转五步（GetPixels → SetPixels → EncodeToPNG → LoadImage → Sprite.Create），重点讲清 sprite.rect 与 textureRect 的区别、SetPixels 四参数的真实语义（今天写错的那处）、Read/Write Enabled 与 GetPixels 的硬依赖、Texture2D 必须 Destroy 的生命周期，以及 PNG / JPG / RawTextureData 三种序列化格式的取舍与带宽估算
source: "E:/unityproject/Empty/Empty/Assets/Scripts/Global/ResourcesMgr.cs + Scripts/UI/UIView/UIRegisterView.cs（2026-12-09 头像上传）"
related:
  - "[[Resources.Load 加载与 as 转型]]"
  - "[[Protobuf 序列化 — proto3 语法、线格式与 Unity 接入]]"
  - "[[MySQL 数据访问 — MySqlConnector 连接池与参数化查询]]"
---

# Texture2D 与字节互转 — EncodeToPNG、LoadImage 与图集区域拷贝

> 素材来源：`Empty` 项目 2026-12-09 的注册流程改造——注册时随机抽一张头像，转成 PNG 字节塞进 `AccountData.HeadData`（protobuf `bytes`），服务端存进 MySQL，登录后再取回来显示。

## 核心认知：这里其实有四个对象，不是两个

新手最容易把「图片」当一个东西，于是写出「把 Sprite 存进数据库」这种话。实际上链路里有**四个互不相通的表示**：

| 表示 | 归属 | 用途 | 内存位置 |
| --- | --- | --- | --- |
| `Sprite` | Unity 引擎 | UGUI `Image.sprite` 渲染、九宫格、图集子区域 | 托管壳 + 原生资源 |
| `Texture2D` | Unity 引擎 | GPU 纹理本体，像素数据的容器 | 原生（可 Read/Write 时才有 CPU 副本） |
| `byte[]` | .NET | 网络传输、数据库 BLOB、文件 | 托管堆 |
| `ByteString` | protobuf | `bytes` 字段的不可变包装 | 托管堆（可能零拷贝指向原数组） |

**因果链**：UI 只认 `Sprite` → 网络只认 `byte[]` → 所以要转两次，中间必须经过 `Texture2D`（因为编码 API 长在它身上）。

```
Sprite ──GetPixels──▶ Texture2D ──EncodeToPNG──▶ byte[]
   ▲                                                  │
   └────────── Sprite.Create ◀── LoadImage ◀──────────┘
```

---

## 一、Sprite → byte[]：三步，缺一不可

```csharp
// 1) 从图集里把这块区域的像素抠出来，铺到一张独立纹理上
Texture2D tex = new Texture2D(w, h, TextureFormat.RGBA32, false);
tex.SetPixels(0, 0, w, h,
    sprite.texture.GetPixels(
        (int)sprite.textureRect.x, (int)sprite.textureRect.y,
        (int)sprite.textureRect.width, (int)sprite.textureRect.height));
tex.Apply();

// 2) 编码
byte[] png = tex.EncodeToPNG();

// 3) 收拾现场（关键，见第五节）
Object.Destroy(tex);
```

### `sprite.rect` vs `sprite.textureRect`——最容易混的一对

| 属性 | 坐标系 | 什么时候不一样 |
| --- | --- | --- |
| `sprite.rect` | **Sprite 自身**的矩形，原点在 sprite 左下 | 单图模式（Single）下通常就是 `(0,0,w,h)` |
| `sprite.textureRect` | **源纹理（图集）**上的矩形，原点在图集左下 | 图集（Atlas）/ 多图（Multiple）模式下带偏移 |

**只对单图成立的习惯写法**：拿 `sprite.rect` 去 `GetPixels`。一旦素材打进 Sprite Atlas，`rect` 还是 `(0,0,w,h)`，而它在图集里的真实位置是 `textureRect` → 抠出来的是图集左下角那块，**不是这个 sprite**。

反过来，`textureRect` 在单图模式下也永远可用（等于整张图），所以**统一用 `textureRect` 才是安全写法**。

> 还有个更隐蔽的坑：`textureRect` 在**图集打包后可能带 padding / 旋转**（Atlas 的 Tight Packing + Rotation）。开了旋转的图集，`GetPixels` 抠出来的像素是转过 90° 的。要稳妥就关掉该图集的 Rotation，或者改用 `Sprite.GetPixels`（Unity 2021+ 提供，直接按 sprite 语义取）。

---

## 二、`SetPixels` 的四个 int 到底是什么（今天写错的地方）

签名是：

```csharp
public void SetPixels(int x, int y, int blockWidth, int blockHeight, Color[] colors, int miplevel = 0);
```

四个 int **全部描述「目标纹理上的写入区域」**，跟源数据从哪来毫无关系：

- `x, y` = 目标纹理上的**起始像素坐标**（左下原点）
- `blockWidth, blockHeight` = 要写的**块尺寸**
- `colors` 长度必须 **≥ blockWidth × blockHeight**（多了会被忽略，少了直接 `ArgumentException`）

`GetPixels(x, y, w, h)` 的四个参数才是「从源纹理的哪里读」。

**❌ 错误写法**（2026-12-09 实际写出的版本）：

```csharp
int w = (int)sprite.rect.width, h = (int)sprite.rect.height;
int x = (int)sprite.rect.x,     y = (int)sprite.rect.y;
Texture2D tex = new Texture2D(w, h);              // 目标只有 w×h
tex.SetPixels(x, y, w, h, /* 源像素 */);           // ← 把「图集里的偏移」当成「目标纹理的起点」
```

目标纹理只有 `w×h`，起点却是 `(x,y)` → 只要 sprite 在图集里不在左下角，`x + w > tex.width`，Unity 直接抛：

```
ArgumentException: SetPixels: Rect is out of bounds of the texture
```

单图素材因为 `rect = (0,0,w,h)`，**这个 bug 永远不会暴露**——典型的「样例过了、换个素材就炸」。

**✅ 正确写法**：

```csharp
Rect tr = sprite.textureRect;                       // 源：图集里的真实区域
int w = (int)tr.width, h = (int)tr.height;
Texture2D tex = new Texture2D(w, h, TextureFormat.RGBA32, false);
tex.SetPixels(0, 0, w, h,                           // 目标：从 (0,0) 开始铺满
    sprite.texture.GetPixels((int)tr.x, (int)tr.y, w, h));   // 源：从图集偏移读
tex.Apply();                                        // ← 少了这句，EncodeToPNG 拿到全黑
```

`Apply()` 是把 CPU 侧像素**上传到 GPU**（`Apply(false)` 不重算 mipmap）。`EncodeToPNG` 读的是 CPU 侧数据，看似不 Apply 也能编码，但 `SetPixels` 之后没有 `Apply` 时行为依赖后端实现，**必须写**。

---

## 三、`GetPixels` 的硬依赖：Read/Write Enabled

`GetPixels` / `GetPixel` / `EncodeToPNG` 都需要纹理在 CPU 侧有副本。导入设置里 **Read/Write Enabled 未勾选**（默认不勾）的贴图，CPU 侧是空的，调用直接抛：

```
UnityException: Texture 'xxx' is not readable, the texture memory can not be accessed from scripts.
```

三个解法，按代价从低到高：

1. **导入设置勾 Read/Write Enabled**：代价是内存翻倍（CPU 副本 + GPU 纹理），整张图集都要翻倍。头像这种小图无所谓，几百张图集的角色贴图就别开。
2. **运行时走 RenderTexture + `ReadPixels`**：把 GPU 内容读到一张临时 RT 再 `ReadPixels`，不用改导入设置。适合「只有极少数情况要取像素」。
3. **美术侧直接提供独立小图**（本项目就是这条路：`Resources/Head/Head1~5` 五张独立 sprite，各自单图、勾了 Read/Write）。

> 顺带：`Resources.Load<Sprite>("Head/Head1")` 能拿到 `Sprite` 的前提是导入类型被设成 **Sprite (2D and UI)**，而不是 Default Texture。设错了 `Load<Sprite>` 返回 `null`，后面 `sprite.rect` 立刻 NRE——这条是 [[Resources.Load 加载与 as 转型]] 里「加载失败返回 null 不抛异常」的直接后果。

---

## 四、byte[] → Sprite：反方向两步

```csharp
Texture2D tex = new Texture2D(2, 2, TextureFormat.RGBA32, false);  // 尺寸随便给，LoadImage 会覆盖
tex.LoadImage(bytes);                                             // 自动识别 PNG / JPG，并重建尺寸
Sprite sp = Sprite.Create(
    tex,
    new Rect(0, 0, tex.width, tex.height),
    new Vector2(0.5f, 0.5f),      // pivot 归一化，(0.5,0.5) = 中心
    100f);                        // pixelsPerUnit，UI 用无所谓
```

三个要点：

- **`new Texture2D(2,2)` 的尺寸是占位**，`LoadImage` 会按图片头重设纹理尺寸（这也是它比 `SetPixels` 省事的地方）。写成 `new Texture2D(64,64)` 只是看着像有语义，实际没作用。
- **`LoadImage` 失败返回 `bool`**，不抛异常。字节不是合法图片时返回 `false` 并留下一张灰色纹理 → 必须判返回值。
- **`Sprite.Create` 产生的 Sprite 与 Texture2D 是引用关系**，销毁 Texture2D 会让 Sprite 变白/丢失。两个都要管（见下节）。

---

## 五、生命周期：`new Texture2D` 不在托管堆，GC 管不到

`Texture2D` 是 `UnityEngine.Object`，**托管侧只是个壳，真实像素在原生内存**。C# GC 只回收那个壳，原生纹理要等 `Resources.UnloadUnusedAssets()` 或显式 `Destroy`。头像上传一次泄漏一张 256×256 RGBA（256KB），玩家点十次注册就 2.5MB 白扔。

```csharp
byte[] png;
Texture2D tex = BuildTextureFromSprite(sprite);
try
{
    png = tex.EncodeToPNG();
}
finally
{
    Object.Destroy(tex);     // 运行时用 Destroy；编辑器工具里用 DestroyImmediate
}
```

⚠️ `Destroy` 是**延迟到帧末**执行的（不是立即），所以「Destroy 之后立刻再用这个引用」在同一帧里仍然能读到数据——这既是缓冲，也是 bug 温床（表现为「有时好有时坏」）。

⚠️ `Sprite.Create` 出来的 Sprite 同样要 `Destroy`，而且**必须在 Texture2D 之前**销毁（否则 Sprite 持有的纹理引用悬空）。

---

## 六、三种序列化格式的取舍

| 格式 | API | 体积（256×256 头像） | 有无损 | 适用 |
| --- | --- | --- | --- | --- |
| PNG | `EncodeToPNG()` | 30~80 KB | 无损 + Alpha | 头像、UI 图标、需要透明 |
| JPG | `EncodeToJPG(quality)` | 8~20 KB | 有损、无 Alpha | 照片类、背景大图 |
| 原始像素 | `GetRawTextureData<byte>()` | 固定 `w×h×4` = 256 KB | 无损 | 同机同架构、追求零编码耗时 |

选 PNG 的理由很实际：**头像要圆角/透明，JPG 不支持 Alpha**；且 PNG 体积随内容变化（纯色头像能压到几 KB），比固定 256KB 的裸数据省 5~10 倍带宽。

**带宽账**（这也解释了为什么 `ClientSocket` 的接收缓冲区要从 2KB 改成 2MB）：

```
一张 PNG 头像 ≈ 50 KB
旧 ReceiveBufferSize = 2KB  → 单次 Receive 最多拿 2KB → 一帧头像要 ~25 次 Receive 才拼得完
新 ReceiveBufferSize = 2MB  → 一次拿完
```

⚠️ **数据库侧还有一道上限**：MySQL 的 `BLOB` 只有 **64 KB**，`MEDIUMBLOB` 是 16 MB，`LONGBLOB` 是 4 GB。头像列若建成 `BLOB`，50KB 的 PNG 平时能进，玩家换个复杂头像就 `Data too long for column 'HeadData'`。**要么建 `MEDIUMBLOB`，要么在客户端先压到 64KB 以下并判长度**（现在代码里没有这个校验）。

---

## 七、零拷贝：`UnsafeByteOperations.UnsafeWrap` 的代价

protobuf 的 `bytes` 字段类型是 `ByteString`，从 `byte[]` 转过去有两个入口：

```csharp
ByteString.CopyFrom(png);                            // 拷贝一份，安全
UnsafeByteOperations.UnsafeWrap(png);                // 不拷贝，ByteString 直接指向 png
```

- `ByteString.AttachBytes(byte[])` 是 **`internal`**，外部程序集用不了（这就是代码注释里那句「是 internal 无法操作」的由来）。
- `UnsafeWrap` 的契约是：**调用后原数组不得再被修改**。因为 `ByteString` 声称不可变，但它底下指向的还是你那个 `byte[]`；你改了数组，已序列化/已入队的消息内容会跟着变（这类 bug 表现为「收到的头像偶尔是上一张」）。
- 本项目安全：`ResourcesMgr.GetHeadData()` 每次都 `new` 一个数组，没有复用池，所以零拷贝没有副作用。**一旦引入 `byte[]` 复用池，这里必须换成 `CopyFrom`。**

---

## 八、完整正确版本（可直接对照）

```csharp
// Sprite → PNG 字节
public static byte[] SpriteToPng(Sprite sprite)
{
    if (sprite == null) return null;

    Rect tr = sprite.textureRect;                       // 源区域（图集安全）
    int w = (int)tr.width, h = (int)tr.height;

    Texture2D tex = new Texture2D(w, h, TextureFormat.RGBA32, false);
    try
    {
        tex.SetPixels(0, 0, w, h,
            sprite.texture.GetPixels((int)tr.x, (int)tr.y, w, h));
        tex.Apply();
        return tex.EncodeToPNG();
    }
    finally
    {
        Object.Destroy(tex);                            // 原生内存必须手动还
    }
}

// PNG 字节 → Sprite
public static Sprite PngToSprite(byte[] png)
{
    if (png == null || png.Length == 0) return null;

    Texture2D tex = new Texture2D(2, 2, TextureFormat.RGBA32, false);
    if (!tex.LoadImage(png))                            // 失败返回 false，不抛异常
    {
        Object.Destroy(tex);
        return null;
    }
    return Sprite.Create(tex, new Rect(0, 0, tex.width, tex.height), new Vector2(0.5f, 0.5f), 100f);
}
```

---

## 九、面试延伸

1. **`Texture2D` 的 `new` 会分配在哪？** 托管堆只有一个壳（几十字节），像素在原生内存。所以 `GC.Collect()` 不会释放纹理，必须 `Destroy` 或 `UnloadUnusedAssets`。
2. **`EncodeToPNG` 为什么慢？** 它是纯 CPU 的 zlib deflate + PNG 滤波，256×256 大约 1~3ms；在主线程里给 100 个头像连续编码会直接掉帧。批量场景应该丢线程池（`Texture2D` 的 CPU 数据可以在子线程读，但 Unity API 调用本身要主线程——所以要先 `GetRawTextureData` 拷出字节再丢线程编码）。
3. **`sprite.rect` 和 `sprite.textureRect` 什么时候相等？** 仅当 sprite 是「Single 模式且没进图集」时。
4. **为什么 `LoadImage` 用 `new Texture2D(2,2)` 占位就行？** 因为 `LoadImage` 走的是「解码 → 重建纹理」，尺寸由文件头决定，构造时给的值会被丢弃；而 `SetPixels` 是原地写，尺寸必须提前对。
5. **图集里的图能不能直接 `EncodeToPNG`？** 不能。`EncodeToPNG` 编的是**整张纹理**，对图集来说就是整张图集（几 MB），不是那块 sprite。必须先抠到独立纹理。
6. **PNG 的 Alpha 预乘问题？** `Texture2D.LoadImage` 得到的是**直通 Alpha（straight alpha）**，而 Unity 导入设置默认可能勾 `Alpha Is Transparency` + sRGB。运行时创建的纹理默认 `linear: false`（即 sRGB），与 UI 期望一致；如果颜色发灰/发白，先查这里而不是查 shader。

---

## 十、自测五问

1. `sprite.rect` 在图集模式下等于什么？为什么用它去 `GetPixels` 会抠错？
2. `SetPixels(x, y, w, h, colors)` 的 `x, y` 描述的是源还是目标？`colors.Length` 少于 `w*h` 会怎样？
3. 未勾 Read/Write Enabled 的贴图调 `GetPixels` 抛什么异常？不勾导入设置还有别的办法取像素吗？
4. `new Texture2D(...)` 之后忘了 `Destroy`，泄漏的是托管内存还是原生内存？`GC.Collect()` 能救吗？
5. 头像 50KB 存 MySQL `BLOB` 列，什么时候会炸？该改成什么类型？

## 相关

- [[Resources.Load 加载与 as 转型]] —— `Load<Sprite>` 返回 null 的静默失败，是本篇第三节 NRE 的上游
- [[Protobuf 序列化 — proto3 语法、线格式与 Unity 接入]] —— `bytes` 字段、`ByteString` 与 `UnsafeWrap` 零拷贝的契约
- [[MySQL 数据访问 — MySqlConnector 连接池与参数化查询]] —— BLOB 分块读取（`GetBytes`）与 `BLOB / MEDIUMBLOB` 上限
- [[TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型]] —— 为什么 2KB 的接收缓冲区撑不住一张 50KB 头像
