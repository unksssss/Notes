---
title: "UI 框架搭建 — Manager-Ctrl-View 三层与页面栈"
type: resource
tags: [unity, UGUI, 架构, 设计模式]
created: "2026-11-29"
updated: "2026-11-29"
status: active
summary: "UI 框架三层分工（UIViewManager 管实例/层级/页面栈，UIBaseCtrl<T> 泛型单例发指令，UIBaseView 只管开关与查找）+ ViewLevel 三档对应 Canvas 三个子层 + Parameter 参数对象 + 页面栈 AddPage/HideLastView/BackPage 语义；★ 启动时机：RuntimeInitializeOnLoadMethod 五种 LoadType 与 GameObject.Find 的先后关系、首场景错位导致 Find 必空；六个实战坑（缓存 fake null、参数只写一次、viewLevel 默认 One、Awake 早于 parent、Instance 无重复保护、BackPage 取到 null）"
---

# UI 框架搭建 — Manager-Ctrl-View 三层与页面栈

> 来源：2026-11-28~29 `Empty` 项目 `Assets/Scripts/UI/` 手写 UI 框架（`UIViewManager` / `UIBaseCtrl<T>` / `UIBaseView` / `Parameter`），2026-11-29 13:2x 排查 `UIViewManager` 找不到 `UICanvasView` 时系统性复盘。

## 一、三层分工

| 层 | 类 | 职责 | 不该做的事 |
|---|---|---|---|
| **管理层** | `UIViewManager` | 加载预制体、缓存实例、挂到对应 Canvas 子层、维护页面栈 | 不写业务 |
| **控制层** | `UIBaseCtrl<T>` | 业务指令入口，调 `OpenView` 拿到 View 引用 | 不碰 UGUI 组件 |
| **视图层** | `UIBaseView` | 开关显隐、`OnFind` 里找子物体、接 UI 事件 | 不做业务判断 |

三层与 📎 [[UI-逻辑-数据分层与事件驱动]] 的 MVC 划分是同一套思路，区别只是这里把「逻辑层」再拆成 Ctrl（指令）与 Manager（装配），View 退化成纯表现。

```csharp
// 控制层：泛型单例，每个界面一个 Ctrl，只负责"要打开谁"
public abstract class UIBaseCtrl<T> where T : new()
{
    private static T instance;
    public static T Instance
    {
        get { if (instance == null) instance = new T(); return instance; }
    }

    public UIBaseView view;
    public abstract string ViewName { get; }     // 预制体名
    public abstract ViewLevel ViewLevel { get; } // 挂哪一层
    public abstract void Open(Parameter _parameter = null);
}

public class UIRegisterCtrl : UIBaseCtrl<UIRegisterCtrl>
{
    public override string ViewName => "UIRegisterView";
    public override ViewLevel ViewLevel => ViewLevel.Two;

    public override void Open(Parameter _parameter = null)
        => view = UIViewManager.Instance.OpenView<UIRegisterView>(ViewName, ViewLevel, _parameter);
}
```

**为什么用泛型静态单例而不是普通单例**：`static` 字段在泛型类里**按封闭类型各存一份**，`UIBaseCtrl<UILoginCtrl>.instance` 与 `UIBaseCtrl<UIRegisterCtrl>.instance` 是两个独立槽位 → 一个基类白送 N 个单例，不用写 N 遍 `Instance` 样板。代价是 Ctrl 生命周期跟着程序集走、不跟场景走（📎 [[单例模式与静态类选型]]）。

## 二、ViewLevel 三档 ↔ Canvas 三个子层

```text
UICanvasView            (根，DontDestroyOnLoad)
└─ Canvas               (Canvas + CanvasScaler + GraphicRaycaster)
   ├─ UILowerLayer      ← ViewLevel.One   全屏页（登录/主界面/战斗），互斥
   ├─ UIUpperLayer      ← ViewLevel.Two   弹窗、注册页，可叠在全屏页上
   └─ UITipsLayer       ← ViewLevel.Three 提示条、Toast
```

分层的真实收益不是「好看」，而是**页面互斥只发生在同层**：`AddPage` 只对 `ViewLevel.One` 做「藏上一个」，所以弹窗（Two）叠在全屏页（One）上时不会把底下的全屏页顶掉。分三层也天然对应 📎 [[UGUI多级UI性能优化与Canvas重建]] 里的动静分离——频繁开关的 Tips 层单独一个 Canvas，重建不会连累全屏页。

## 三、Parameter：跨层传参对象

```csharp
public class Parameter
{
    public object obj;
    public string Msg;
    public int ID;
    public Action action;
}
```

好处是 `Open(Parameter)` 签名永不改，加字段不动调用方（同 📎 [[伤害系统设计 — 接口驱动与职责分层]] 里 `DamageInfo` 加字段不动接口的思路）。代价是**类型全丢**：`obj` 里塞的是什么、`action` 何时回调，全靠调用方和接收方口头约定，编译期零保护。

## 四、页面栈语义

```csharp
private List<UIBaseView> viewLst = new List<UIBaseView>();
private UIBaseView lastView;

private void AddPage(UIBaseView _view)
{
    if (_view.viewLevel != ViewLevel.One) return; // 只有全屏页进栈
    viewLst.Add(_view);
    lastView?.Hide();   // 藏上一个
    lastView = _view;
}

public void BackPage(UIBaseView _view)
{
    if (_view.viewLevel != ViewLevel.One) return;
    viewLst.Remove(_view);
    UIBaseView preView = GetLastPage(); // 可能为 null
    preView.Open();                     // ← 空栈直接 NRE
    lastView = preView;
}
```

三个必须记住的点：

1. **只有 One 层进栈**，Two/Three 是「浮层」，不参与回退链
2. `Close` 与 `Back` 语义不同：`Close` 只是 `SetActive(false)` + 出栈（实例仍在 `AllUICache` 里复用），`Back` 是「回到上一个」
3. `lastView` 与 `viewLst` 是**两份状态**，容易不同步——`ClosePage` 只改 `viewLst`，`lastView` 还指着已关闭的界面

---

## 五、★ 启动时机：`RuntimeInitializeOnLoadMethod` 与 `GameObject.Find`

这是 2026-11-29 那次报错的核心。

### LoadType 执行顺序

```text
SubsystemRegistration
  → AfterAssembliesLoaded
  → BeforeSplashScreen
  → BeforeSceneLoad        ← 场景对象一个都还没创建
  → [首场景 Awake / OnEnable]
  → AfterSceneLoad         ← 场景对象已 Awake，Start 还没跑
  → [Start]
```

推论：**在 `BeforeSceneLoad` 里 `GameObject.Find` 永远返回 null**（只能找到 `DontDestroyOnLoad` 的残留物，或者上一场景卸载后还没清的壳）。要 `Find` 场景对象，最低也得 `AfterSceneLoad`。

### 但 `AfterSceneLoad` 只解决了一半

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
public static void Init()
{
    GameObject go = GameObject.Find("UICanvasView");
    Instance = go.AddComponent<UIViewManager>(); // go 为 null → NRE
}
```

时机对了，**场景还是错的**：

- `UICanvasView` 只存在于 `Assets/Scenes/Init.unity`
- `ProjectSettings/EditorBuildSettings.asset` 里 `m_Scenes` 只有一条，第一个（也是唯一一个）是 `Assets/Scenes/Fighting.unity`
- `Fighting.unity` 里 grep `UICanvasView` = **0 次**

结果：**在 Editor 里手动打开 `Init.unity` 按 Play 能跑通，打包运行必 NRE**。这是最阴的一类 bug——「我这儿是好的」。

### 三条修法

| 方案 | 改动 | 评价 |
|---|---|---|
| A. 保 `AfterSceneLoad` + 把 `Init.unity` 排到 Build Settings 第 0 位 | 改设置 + 判空 | 最小改动，但把「UI 根节点在哪个场景」这个事实藏进了构建设置里，谁调换场景顺序就崩 |
| B. 删掉 `RuntimeInitializeOnLoadMethod`，`UIViewManager` 直接挂在 `UICanvasView` 上，`Awake` 里做单例 | 改场景 + 改脚本 | **推荐**。生命周期跟着对象走，`Find` 整条链路消失 |
| C. 代码里 `new GameObject("UICanvasView")` 自建 | 改脚本 | 不依赖场景，但 Canvas/EventSystem 也要一起建，等于把美术摆好的东西用代码重摆一遍 |

方案 B 的写法：

```csharp
public class UIViewManager : MonoBehaviour
{
    public static UIViewManager Instance { get; private set; }

    private void Awake()
    {
        if (Instance != null && Instance != this) { Destroy(gameObject); return; }
        Instance = this;
        DontDestroyOnLoad(gameObject);

        canvas       = transform.Find("Canvas").GetComponent<RectTransform>();
        UILowerLayer = transform.Find("Canvas/UILowerLayer");
        UIUpperLayer = transform.Find("Canvas/UIUpperLayer");
        UITipsLayer  = transform.Find("Canvas/UITipsLayer");
    }
}
```

注意 `DontDestroyOnLoad` 要放进 `Awake`：放进 `Start` 也能活，但如果同一帧内又加载了别的场景，`Start` 之前的对象仍归首场景管。

---

## 六、六个实战坑

### 坑 1：缓存里躺着"假 null"（最致命）

```csharp
private Dictionary<string, UIBaseView> AllUICache = new();
// 场景重载 / ReGame 之后：
if (AllUICache.TryGetValue(_viewName, out var value))
{
    T instance = value as T;  // 非 null！托管壳还活着
    return instance;          // 但原生对象已 Destroy
}
```

`as T` 判不出「Unity 对象已销毁」，因为 C# 侧 wrapper 还在，只有重载的 `==` 才返回 true。后续 `instance.transform.parent = ...` 直接 `MissingReferenceException`。这正是 2026-11-25 ReGame 那次异常的同族根因，详见 📎 [[UnityEngine.Object 判空与销毁机制]]。

**判据**：凡是跨场景存活的 `Dictionary<string, MonoBehaviour>`，取出后必须 `if (value == null) { Remove; 重建; }`。

### 坑 2：`Open` 的参数只写一次

```csharp
public virtual void Open(Parameter _parameter = null)
{
    if (parameter == null) parameter = _parameter; // 第一次之后 parameter 永远非 null
    gameObject.SetActive(true);
}
```

第二次 `Open(new Parameter(999))` 时 `parameter` 已非 null → 新参数被丢弃，界面还显示上一次的数据。这是「只写不读」的镜像版：**只读不写**。想复用实例又换数据，必须每次 `parameter = _parameter`，或者干脆不缓存参数、由 Ctrl 直接塞给 View。

### 坑 3：`viewLevel` 默认值就是 `ViewLevel.One`

`enum` 第一个成员值为 0，字段没被赋值时天然是 `One`。于是任何「漏了赋值」的 View 都会被当成全屏页进栈、并且会 `Hide()` 掉上一个全屏页。想避开就把枚举写成 `None = 0, One, Two, Three`，让「未设置」变成一个可检测的非法值。

### 坑 4：`Awake`/`OnFind` 早于 `parent` 赋值

`GetView<T>` 的顺序是：

```csharp
GameObject go = ResourcesMgr.Instance.LoadUIView(_viewName); // Instantiate，对象 active
T t = go.AddComponent<T>();  // ← Awake / OnFind 在这里就跑了
...
instance.transform.parent = UILowerLayer; // 之后才挂进 Canvas
```

`AddComponent` 对 active 对象**同步触发 `Awake`**（📎 [[MonoBehaviour生命周期与SetActive的坑]]）。所以 `OnFind` 执行时这个 View 还挂在场景根下、不在 Canvas 里：`GetComponentInParent<Canvas>()` 拿到 null、任何依赖 Canvas 缩放的坐标换算全错。

解法二选一：① `Instantiate` 时先 `SetActive(false)`，挂完 parent 再 `Open`；② 把 `OnFind` 挪到 `Open` 之后由 Manager 显式调用。

### 坑 5：`Instance` 没有重复保护

```csharp
Instance = go.AddComponent<UIViewManager>(); // 无条件覆盖
```

从 Init 场景再进一次（场景重载、或者切回 Init）→ 挂出第二个 `UIViewManager`，`Instance` 被覆盖，第一个还因为 `DontDestroyOnLoad` 活着，两份各自持有一份 Canvas 引用 → 谁在响应完全看执行顺序。必须有 `if (Instance != null) { Destroy(this); return; }`。

### 坑 6：`BackPage` 空栈 + `rect.sizeDelta = Vector2.zero`

```csharp
RectTransform rect = instance.GetComponent<RectTransform>();
rect.sizeDelta = Vector2.zero; // 只在 anchors 为全拉伸时才等价于"铺满"
```

当前 `UIRegisterView.prefab` 根节点 `m_AnchorMin (0,0) / m_AnchorMax (1,1)`，所以这句是**空操作**；一旦哪天改成居中固定尺寸的弹窗，这句会把它压成 0×0，子物体（`bg` 是全拉伸）跟着一起归零，界面直接看不见。正确写法是同时钉锚点：

```csharp
rect.anchorMin = Vector2.zero;
rect.anchorMax = Vector2.one;
rect.offsetMin = Vector2.zero;
rect.offsetMax = Vector2.zero;
```

`BackPage` 同理：`GetLastPage()` 在栈空时返回 null，`preView.Open()` 直接 NRE，要先判空。

---

## 七、检查清单（搭 UI 框架时逐条过）

1. UI 根节点在**哪个场景**？Build Settings 第 0 位是哪个场景？两者一致吗？
2. 启动靠 `RuntimeInitializeOnLoadMethod` 还是挂脚本？前者必须 `AfterSceneLoad` 起步，且不能依赖场景对象
3. `Instance` 有重复保护吗？`DontDestroyOnLoad` 放在 `Awake` 了吗？
4. 缓存字典取出后判「假 null」了吗？
5. `Open(Parameter)` 每次都覆盖参数吗？
6. `enum` 的 0 值是不是一个「非法 / 未设置」哨兵？
7. `AddComponent` 触发的 `Awake` 里，用到的外部引用（parent / Canvas / 层级）**当时**已经有了吗？
8. `sizeDelta = 0` 的前提（全拉伸锚点）成立吗？

## 相关

- 📎 [[UI-逻辑-数据分层与事件驱动]] — 三层职责与事件驱动，本笔记是它的落地实现版
- 📎 [[单例模式与静态类选型]] — 为什么 Ctrl 用泛型静态单例、它的生命周期代价
- 📎 [[MonoBehaviour生命周期与SetActive的坑]] — `AddComponent` 同步触发 `Awake` 的证据链
- 📎 [[UnityEngine.Object 判空与销毁机制]] — 坑 1 的「假 null」原理
- 📎 [[UGUI多级UI性能优化与Canvas重建]] — 三个 Canvas 子层的性能理由
- 📎 [[Resources.Load 加载与 as 转型]] — `LoadUIView` 用 Resources + `Instantiate` 的代价
- 📎 [[Unity 工程骨架搭建 — 四场景流程、Resources 预制体组织与素材包管线适配]] — Init/Login/Main/Fighting 四场景流程与 Build Settings 硬约束
- 📎 [[Unity 消息方法的虚方法隐藏 — override 与 new]] — `UIBaseView` 一堆 `protected virtual` 消息方法，子类漏写 `override` 就静默失效
