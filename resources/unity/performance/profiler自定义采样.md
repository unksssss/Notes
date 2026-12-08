---
title: "Profiler自定义采样"
type: resource
tags: [unity, 性能优化, Profiler]
created: "2026-04-28"
updated: "2026-12-08"
status: active
summary: "Unity Profiler 自定义采样标记定位性能瓶颈；分方向定位法：CPU/GPU 瓶颈区分（Main Thread / Render Thread / Gpu Time）、UI 卡看 Canvas.BuildBatch 与 Layout Rebuild、内存看 Memory Profiler 的 Managed/Native/Texture/Mesh"
source: ""
related: ["[[unity知识点-2026-04-28]]", "[[unity知识点-2026-04-29]]", "[[scriptableobject数据驱动设计]]", "[[unity-inputsystem详解]]", "[[unity网络同步方案-状态同步vs帧同步]]"]
---

# Profiler 自定义采样

## 为什么要自定义采样？

Unity Profiler 默认只显示引擎函数名（Update、FixedUpdate 等），你无法直接知道**你自己代码的哪一段最慢**。

## 基本用法

```csharp
using UnityEngine.Profiling;

public void ComplexUpdate()
{
    Profiler.BeginSample("AI_Pathfinding");
    // 寻路逻辑
    Profiler.EndSample();

    Profiler.BeginSample("UI_Refresh");
    // 刷新 UI
    Profiler.EndSample();
}
```

在 Profiler → CPU Usage 窗口中，你会看到 `AI_Pathfinding` 和 `UI_Refresh` 两个自定义区域，一眼找出最耗时代码段。

## 进阶用法：嵌套采样

```csharp
Profiler.BeginSample("Character");
{
    Profiler.BeginSample("Movement");
    // 移动逻辑
    Profiler.EndSample();

    Profiler.BeginSample("Animation");
    // 动画更新
    Profiler.EndSample();
}
Profiler.EndSample();
```

## 分方向定位：别只说「用 Profiler 看」（Day 79 面经补）

面试里「帧率掉了怎么查」只答「开 Profiler」是丢分回答。正确姿势是**先看现象定方向，再看具体计数器，最后用数据证明修好了**：

| 现象 | 先看哪里 | 关键计数器 |
|:----|:---------|:----------|
| 整体卡顿 | Timeline + 帧时间 | Main Thread / Render Thread 各自耗时 |
| GC 卡顿 | GC Alloc 柱状图 | `GC.Collect` 次数、每帧分配字节数 |
| UI 卡 | `Canvas.BuildBatch`、`Canvas.SendWillRenderCanvases` | `Layout Rebuild`、`Graphic Raycaster`、重建次数 |
| 渲染卡 | Render Thread / GPU Time | `Batches`、`SetPass Calls`、`Triangles`、`Overdraw` |
| 加载卡 | Loading 模块 | 资源加载耗时、`AsyncUpload`、主线程是否被同步加载阻塞 |
| 内存问题 | Memory Profiler | Managed / Native Memory、Texture / Mesh / AudioClip、对象数量 |

### 怎么区分 CPU 瓶颈还是 GPU 瓶颈

- **只说「DrawCall 多」不够**。DrawCall 主要增加 **CPU 提交渲染命令**的成本（Main Thread → Render Thread）；但真正慢的如果是 GPU（Shader 复杂、Overdraw 高、阴影/后处理重），降 DrawCall 没用。
- **判据**：Main Thread / Render Thread 时间高、GPU Time 低 → CPU 瓶颈；GPU Time 是长板 → GPU 瓶颈。
- 结合 Frame Debugger 看「具体是哪批 DrawCall」，不要凭猜。

**回答模板**：「我先按现象选模块——卡顿看 Timeline 和帧时间，GC 看 GC Alloc，UI 看 Canvas.BuildBatch 和 Layout，渲染看 SetPass / DrawCall 和 GPU Time，内存用 Memory Profiler 看 Texture / Mesh / Managed / Native——定位后再谈优化手段，最后拿优化前后的毫秒数或 GC Alloc 数据证明有效。」

## 常见误区

| 错误做法 | 正确做法 |
|---------|---------|
| 只靠感觉猜性能瓶颈 | 用 Profiler 标记精确测量 |
| 采样名重复 | 用唯一的字符串，避免混淆 |
| 忘记 EndSample | 编辑器会报错，运行时静默失败 |

## 相关笔记

- [[dots详解]] — 对比 MonoBehaviour 和 DOTS 的性能差异
- [[对象池实现]] — 测量有无对象池的 GC 差异
