---
title: Tags Index
type: index
updated: "2026-12-17"
---

# Tags Index

### DOTS
- [[dots详解]] — Unity DOTS (ECS + Jobs + Burst) 完整讲解

### ECS
- [[dots详解]] — Unity DOTS (ECS + Jobs + Burst) 完整讲解

### InputSystem
- [[unity-inputsystem详解]] — 从面试题出发，由浅入深讲解 Unity Input System 的原理与应用

### Profiler
- [[profiler自定义采样]] — Unity Profiler 自定义采样标记定位性能瓶颈；分方向定位（CPU/GPU 瓶颈、UI 卡看 Canvas.BuildBatch、内存看 Memory Profiler）

### ScriptableObject
- [[scriptableobject数据驱动设计]] — 从面试题出发，由浅入深讲解 ScriptableObject 的原理与应用

### URP
- [[urp移动优化]] — URP 渲染管线在移动端的优化配置与技巧

### daily
- [[2026-04-28]] — (no summary)

### unity
- [[dots详解]] — Unity DOTS (ECS + Jobs + Burst) 完整讲解
- [[平面反射 — 镜像相机、斜投影裁剪与反射贴图采样]] — Built-in 平面反射五步链路与十坑
- [[Unity 序列化机制]] — Unity 序列化器范围/限制、6.6 原生 Dictionary 序列化
- [[单例模式与静态类选型]] — 要对象用单例、只要函数用静态类；静态类做不到的四件事
- [[UI-逻辑-数据分层与事件驱动]] — UI/逻辑/数据三层 + 事件驱动（TaskStateManager 范式）
- [[profiler自定义采样]] — Unity Profiler 自定义采样标记定位性能瓶颈
- [[scriptableobject数据驱动设计]] — 从面试题出发，由浅入深讲解 ScriptableObject 的原理与应用
- [[unity-inputsystem详解]] — 从面试题出发，由浅入深讲解 Unity Input System 的原理与应用
- [[unity知识点-2026-04-28]] — 今日学习：DOTS + 协程/UniTask + 对象池 + URP优化 + Profiler采样
- [[unity知识点-2026-04-29]] — 今日知识点：工业仿真网络同步方案 — 状态同步 vs 帧同步
- [[unity网络同步方案-状态同步vs帧同步]] — 工业数字孪生场景中两种网络同步方案的对比与选型
- [[urp移动优化]] — URP 渲染管线在移动端的优化配置与技巧
- [[协程原理与unitask]] — Unity 协程工作原理、局限性与 UniTask 替代方案
- [[对象池实现]] — Unity 对象池原理与 IObjectPool<T> 实现（踩坑修正版）
- [[ToggleGroup底层机制]] — ToggleGroup allowSwitchOff 行为与底层调用链
- [[Addressables资源生命周期]] — Addressables 引用计数机制与资源生命周期
- [[Obi Rope粒子约束体系]] — Obi Rope 粒子约束架构、Blueprint 局部坐标系与整体平移
- [[MonoBehaviour生命周期与SetActive的坑]] — 执行顺序分阶段；active 与 enabled 两个开关的分界；三种激活情况实测
- [[IL2CPP 编译原理与陷阱]] — IL2CPP 编译流水线、泛型处理、代码裁剪、反射限制
- [[Unity 渲染批处理体系]] — 静态批处理 vs GPU Instancing vs SRP Batcher
- [[struct 装箱陷阱与值类型原理]] — 值类型装箱拆箱机制与 GC 压力
- [[Boehm GC 保守式垃圾回收原理]] — 保守式 GC 标记-清除、增量 GC
- [[对象池 OnEnable OnDisable 最佳实践]] — 对象池激活/回收钩子最佳实践
- [[Animator参数与性能优化]] — 参数四类型、Trigger vs Bool、StringToHash；参数名与 Controller 逐字核对、互斥布尔 ! 取反的非法状态、动画 Float 量纲
- [[XR射线交互与World Space Canvas]] — 三件套配置与射线命中 UGUI
- [[UGUI事件接口与EventTrigger]] — IPointerMoveHandler 不生效四大原因
- [[Update-FixedUpdate-LateUpdate执行时机]] — 三 Update 分工与两套时钟解耦
- [[UGUI布局系统与强制刷新]] — LayoutGroup 动态加子项不刷新的解法
- [[DOTween与协程选型]] — 协程管流程、DOTween 管补间、可中断可控
- [[TMP Text 零分配更新]] — TMP SetText 零分配更新文本
- [[Physics Raycast 与 NonAlloc]] — LayerMask 过滤、NonAlloc 零分配射线检测
- [[Unity线程模型 — 子线程为什么不能碰Transform]] — 渲染帧首快照与数据竞争、帧内数据静止
- [[Unity 类继承体系 Object-Component-Behaviour-MonoBehaviour]] — System.Object → UnityEngine.Object 四大分支；Component 两条腿（Behaviour vs 直接继承）；12 道面试追问
- [[TCP 与 UDP 的区别与游戏选型]] — TCP vs UDP 十维度对比、队头阻塞、粘包归属、自研可靠 UDP
- [[可靠 UDP 与 KCP 原理]] — 四个机制用户态详解 + RTT/RTO 术语速查与 RTO 自适应计算；KCP 取舍；选择性可靠
- [[有限状态机FSM — 手写实现与状态切换边界]] — 手写 FSM 三层骨架、切换边界五要素、FSM vs 行为树 vs GOAP
- [[第三人称相机控制 — LateUpdate 跟随与世界空间旋转相乘]] — 父 yaw / 子 pitch 双节点骨架；世界空间相乘致 roll；LateUpdate 跟随 + SmoothDamp + SphereCast 收线

### 相机
- [[第三人称相机控制 — LateUpdate 跟随与世界空间旋转相乘]] — `rotation *=` 乘的是世界轴、pitch 必须 clamp、枢轴要抬到头部、跟随放 LateUpdate 且要阻尼

### 小地图
- [[小地图实现 — 图标投影与坐标映射]] — RenderTexture 相机 vs UI 图标投影；`enemy-player` 符号、`z→y`、yaw 抵消、圆形按模长 clamp；Start 顺序竞争致 `Instantiate(null)`、模板 `anchoredPosition` 未归零

### 线程安全
- [[Unity线程模型 — 子线程为什么不能碰Transform]] — 渲染帧首快照与数据竞争、帧内数据静止

### unity面试
- [[YooAssets 热更新流程 — HybridCLR 实战]] — 热更实战链路：资源差异 + 代码差异两条线
- [[委托与事件]] — 委托/事件机制高频题：event 是 delegate 字段的封装，外部只能 +=/-=
- [[字体与文本合批]] — 「字体能合批吗」高频题：字体不决定合批
- [[两个链表的第一个公共结点]] — 剑指 Offer 52，双指针路程相等
- [[链表中环的入口结点]] — 剑指 Offer 23，快慢指针 + 数学推导
- [[unity知识点-2026-04-28]] — 今日学习：DOTS + 协程/UniTask + 对象池 + URP优化 + Profiler采样
- [[unity知识点-2026-04-29]] — 今日知识点：工业仿真网络同步方案 — 状态同步 vs 帧同步
- [[Update-FixedUpdate-LateUpdate执行时机]] — 三 Update 分工与两套时钟解耦
- [[UGUI Canvas 渲染模式与屏幕适配]] — Canvas 三模式 + Canvas Scaler + 刘海屏 SafeArea（面试八问 Q1/Q4/Q5）
- [[UGUI 事件系统与射线检测链路]] — 事件触发链路 + GraphicRaycaster 源码流程 + Raycast Target 代价（面试八问 Q2/Q3）
- [[UGUI 拖拽实现与拖放检测]] — 背包拖拽骨架 + 拖拽中碰撞检测失效八条根因（面试八问 Q6/Q7）
- [[UGUI DrawCall 与性能优化]] — 合批五条件 + 破批十大元凶 + Overdraw + 诊断工具链（面试八问 Q8）
- [[TCP 与 UDP 的区别与游戏选型]] — 队头阻塞为何让游戏弃用 TCP；粘包是 TCP 独有问题
- [[可靠 UDP 与 KCP 原理]] — 「UDP 怎么保证可靠」高频题：四个机制逐个拆解 + RTO 怎么算（Karn / Jacobson 公式 / 退避）+ KCP 快在哪 + 选择性可靠
- [[Nagle 算法与 IO 模型 — 40ms 陷阱、epoll 与并发连接]] — 「小包偶发 40ms 延迟」面经：Nagle × Delayed ACK 互等、抓包特征、`NoDelay` 修法；五大 IO 模型与 epoll/IOCP 深水区

### 协程
- [[协程原理与unitask]] — Unity 协程工作原理、局限性与 UniTask 替代方案

### 对象池
- [[对象池实现]] — Unity 对象池原理与 IObjectPool<T> 实现（踩坑修正版）

### 工业仿真
- [[unity网络同步方案-状态同步vs帧同步]] — 工业数字孪生场景中两种网络同步方案的对比与选型

### 异步
- [[协程原理与unitask]] — Unity 协程工作原理、局限性与 UniTask 替代方案

### 性能优化
- [[profiler自定义采样]] — Unity Profiler 自定义采样标记定位性能瓶颈
- [[对象池实现]] — Unity 对象池原理与 IObjectPool<T> 实现（踩坑修正版）
- [[Addressables资源生命周期]] — Addressables 引用计数机制与资源生命周期
- [[TMP Text 零分配更新]] — TMP SetText 零分配更新文本
- [[Physics Raycast 与 NonAlloc]] — LayerMask 过滤、NonAlloc 零分配射线检测
- [[UGUI 图集原理与合批]] — 图集共享纹理免切换、Mask vs RectMask2D、动静分离
- [[UGUI多级UI性能优化与Canvas重建]] — Canvas Rebuild 根因、动静分离、浅平化、面试框架
- [[UGUI 事件系统与射线检测链路]] — Raycast Target 过多的真实代价与七条优化
- [[UGUI DrawCall 与性能优化]] — 合批五条件、破批十大元凶、DrawCall vs Overdraw、诊断工具链
- [[字体与文本合批]] — 字体不决定合批；Legacy Text vs TMP 差异、fallback 拆 submesh、文本与 Image 交错破批

### 算法
- [[哈希表冲突解决与Dictionary底层]] — 链地址法/开放地址法、C# Dictionary 扩容机制
- [[DFS与BFS遍历算法]] — DFS/BFS 对比：最短路径、环检测，均 O(V+E)
- [[链表反转]] — 三指针迭代与递归两种写法
- [[排序算法-快排归并堆排]] — 快排/归并/堆排对比 + 快排四写法（Hoare 中间 pivot 天然抗退化、不必随机化；递归边界用 `j` 不用 `i`；Lomuto 有序 16k 77ms vs Hoare 1ms；三路处理全相同 0ms；迭代版栈深恒 O(log n)） ★ 2026-12-12 补**插入排序**：已升序只需 n−1 次比较（n=1e6 实测 470µs，比 std::sort 7376µs 快 16 倍），几乎有序 580µs vs 7598µs；随机/逆序是 O(n²)。`std::sort` 对 <16 区间就是用插入排序收尾。
- [[KMP字符串匹配]] — 主串指针不回退、next 前缀表、O(n+m)
- [[递归与迭代转换]] — 尾递归转循环、一般递归用栈/队列显式保存状态
- [[动态规划入门]] — 最优子结构/重叠子问题、三板斧套路、爬楼梯变体
- [[滑动窗口的最大值]] — 双端单调队列存下标；队尾弹掉 <= 新元素的、队首弹掉过期的；O(n)/O(k)（剑指 59-I）
- [[数位加减凑倍数]] — 第 i 位 ±1 等价于整体 ±10ⁱ，进位借位不用特判；2^k 枚举 n+Σδᵢ·10ⁱ 找 p 的正倍数
- [[ACM模式输入输出]] — 三层结构（IO 壳/算法/输出）；五种输入形态；cin>> 后接 getline 会读空串导致整组错位
- [[字符串变形]] — 单词反序 + 大小写反转；★ 初版 `i > 0` 漏 s[0]；最优是整体反转 + 逐词反转 O(1) 空间（BM83）
- [[最长公共前缀]] — 纵向扫描一列一列比；★ `j >= size() ||` 越界判断必须放 `||` 左边（短路保护）；排序比首尾 O(n·m·log n)（LC 14）
- [[验证IP地址]] — IPv4 四关 / IPv6 三关；★ 并联验证（isIPv4 不行试 isIPv6）而非先猜类型；split 必须补最后一段（BM85）
- [[二分查找]] — 原理、比较次数推导、O(log n)、C# BinarySearch
- [[贪心算法入门]] — 局部最优、找零钱翻车案例、贪心 vs DP 分界
- [[A星寻路算法]] — A* = Dijkstra + 启发式 f=g+h、可采纳性保证最优
- [[两个链表的第一个公共结点]] — 单链表相交必 Y 形；长度差对齐 / 双指针走完自己走对方 / 哈希表（剑指 52）
- [[链表中环的入口结点]] — 快慢指针找相遇点 + 推导 a=(n-1)L+c，fast 回 head 同速再遇即入口（剑指 23）
- [[二叉搜索树BST]] — 中序=升序；插入/删除三情况（双子用中序后继）；递归每层 return 且调用处接返回值
- [[二叉平衡树AVL]] — 严格平衡 |bf| ≤ 1；四型旋转 LL/RR/LR/RL；插入至多 1 次旋 vs 删除最坏 O(log n) 次；树高 ≤ 1.44·log₂n
- [[红黑树]] — 五性质 + 黑高推导；插入三 case（看叔节点）；2-3-4 树同构；AVL vs RBT 取舍
- [[二叉搜索树转双向链表]] — 中序 = 升序 → 遍历顺便接指针；`prev` 必须 `TreeNode*&` 引用传参（剑指 36）
- [[对称的二叉树]] — 镜像递归：交叉比较 `a->left` vs `b->right`；中序回文 ≠ 对称（剑指 28）
- [[合并二叉树]] — 同侧配对 + 重叠相加 + 不重叠整棵接管；base case 要 return 对方节点（LC 617）
- [[二叉树的镜像]] — 每个节点 swap(left, right) 换指针；单参骨架、交换 val 是错的（剑指 27）
- [[验证二叉搜索树]] — 上下界区间递归 / 中序严格升序；父子比较会误判（剑指 98）
- [[完全二叉树]] — 层序靠左连续 + 数组连续存储；堆是完全二叉树但不是 BST
- [[用vector实现栈]] — 尾部三件套 push_back/back/pop_back；**pop_back 返回 void**，必须 back() 再 pop_back()；摊还 O(1)
- [[判断完全二叉树]] — BFS 空节点标记（nullptr 必须入队）/ 层序编号 maxIdx==n（LC 958）
- [[平衡二叉树]] — 家族概念：给 BST 加高度约束；谱系 AVL→红黑树→Treap→Splay；维持靠旋转
- [[判断平衡二叉树]] — 后序 + -1 哨兵 + 双短路 O(n)；两坑：只判根 / 用 ==（剑指 55-2）
- [[二叉搜索树的最近公共祖先]] — 分叉即停 O(h)/O(1)；路径法取最深公共节点可泛化到 LC236（剑指 68-I）
- [[二叉树的最近公共祖先]] — 后序自底向上，左右都非空即 LCA；O(n)/O(h)（剑指 68-II）
- [[二叉树的序列化与反序列化]] — 文本+逗号+`'\0'`；节点必须 new；BFS 版 / 递归前序版（剑指 37）
- [[重建二叉树]] — 前序第一个是根 + 中序切分；`leftSize = k - il`；前序+后序不行（剑指 7）
- [[二叉树的右视图]] — 每层最右；BFS 取每层末个（先存 sz）/ DFS 根-右-左 + 深度首现 O(h) / 不建树版（BM41）
- [[栈的输出序列种数]] — 卡特兰数 C(2n,n)/(n+1)；n=3 时唯一不可能的排列是 312；公式法 long long 只到 n=30（中间量先溢出）
- [[最长公共子串]] — **子串必须连续**：不等时填 0，不是 max；答案是边填边记 maxLen + 结束位置，不能从 dp 表反推（LC 718 / BM66）
- [[二十四点游戏]] — **枚举结构对、数值类型错**：`int` 整除截断等于多出一种假运算，实测 14.5% 误判；换 `double` + `fabs(x-24)<1e-6`（LC 679 / BM64）
- [[三角形的最大相邻连通块]] — "最大相邻组"是**图的最大连通块**，不是顺序扫描能求的；`== 2` 应为 `>= 2`，且不能用顶点并集判连通
- [[正则表达式匹配]] — 表开 `(m+1)×(n+1)`；`*` 转移 = 0 次 `dp[i][j-2]` 或 ≥1 次 `dp[i-1][j]`；`j>=2` 不是 `j>2`（LC 10 / 剑指 19）
- [[大数加法]] — 竖式加法三件事；★ 四处独立错：`i > 0` 死循环 / `sum > 10` 漏等号 / 进位与本位写反 / 末次进位丢失（BM86 / LC 415）
- [[合并两个有序数组]] — 空位在尾部就从尾部填；★ 从前合并会静默覆盖（`1 2 2 2 4 6`）；收尾只补 B；`&&` 不是 `\|\|`（BM87 / LC 88）
- [[判断是否为回文字符串]] — 对撞双指针；★ `i == j` 只认「相遇」，漏掉偶数长度的「交错」→ 偶数回文全挂（BM88）
- [[最小覆盖子串]] — 变长滑窗：右边膨胀、左边收缩；★ `right - left` 少 1 / 无解返回整串 / `start` 与 `length` 错配（LC 76 / BM90）
- [[接雨水]] — 水位 = `min(左全局最高, 右全局最高) − h[i]`；★ 循环里下标写成 `n` 越界读（结果随机）；双指针 O(1) / 单调栈按层（LC 42）
- [[螺旋矩阵]] — 转向模拟（visited）vs 四边界剥边（O(1)）；★ `map<int,int>` 存不下访问状态导致死循环；剥边后两条边必须判空（LC 54 / BM98）
- [[旋转矩阵]] — 四路轮换 `temp` + 每层转 `right-left` 格（不是 `n-1`）；n≥4 才暴露，n≥6 越界崩（BM99 / LC 48）
- [[序列维护八操作]] — ACM 模式 8 操作模拟；★ 空序列输出空行 / 行末无空格 / 插入下标 `i+1`；vector 全够用
- [[栈的操作命令分发]] — ★ C++ 的 switch 不能用于 string（编译期报错），改 if/else 链或先映射 enum；空栈输出 EMPTY
- [[集合操作与前驱后继]] — 前驱 = `lower_bound(x)` 再 `--`（判 begin），后继 = `upper_bound(x)`（判 end）；★ 线性扫描 O(nq) 会 TLE
- [[多重集合操作]] — ★ `multiset::erase(x)` 删全部、删一个要 `erase(find(x))`；op4 漏读 x 会让后续输入整体错位
- [[整数优先队列]] — ★ `priority_queue` 默认大根堆，要最小得传 `greater<int>`；`endl` 逐行 flush 会 TLE
- [[字符串哈希]] — 字符串 → 整数 → 桶下标三步；`return` 是退出码不是输出；单模数 1e9+7 在 n=1e4 约 5% 碰撞（实测 3/100 轮），双模数 0 碰撞
- [[大整数哈希]] — `mod 2⁶⁴` = 无符号自然溢出；`2 ^ 64` 是异或 = 66；`long long` 读 2⁶⁴−1 会 failbit
- [[元素方碑能量均衡]] — 操作只动 `i-1`/`i+1`（同奇偶）→ 奇偶两组和各自守恒；BFS 2512 组验证「两组均分且商相等」充要
- [[一年中的第几天]] — 月份天数前缀和表 + 闰年特判；结果超 366 即报警
- [[多项式输出]] — `char` 与 `int` 比较陷阱（`'1'` 是 49）；`continue` 跳过收尾语句；格式化输出六条规则表
- [[最大FST距离]] — 曼哈顿转切比雪夫（坐标系旋转 45°）：最远点对 = u/v 两个极差取大；`i*i` 的 int 溢出阈值 46341 源于 √(2³¹−1)
- [[构造数独]] — 循环矩阵保证行列和相等（每列恰好遍历第一行一遍）；均分用 `base + (i < rem)`，别用递增 + 兜底
- [[构造非质数和排列]] — 牛客「小红构造排列」。构造 1~n 的排列使所有 a_i+i 非质数。★ 灯皇让 a_i+i 恒等于 (i+1)²（平方数族，洞察正确），但 a_i = i²+i+1 全部越过 [1,n]、还少一个 —— **不是排列**。正解三行：**a = 3 2 1 4 5 … n**，i≥4 时 a_i+i = 2i（偶数且 ≥8，合数）。反转法需判 n+1 是否为质数，为质数时切 3 + (n−3) 两段，和值 4 与 n+4。
- [[快速幂]] — 求 a^b mod m 的 O(log e) 算法：二进制拆指数 + 平方链 a→a²→a⁴→…；模板 `if (e & 1) r = r * a % mod;` / `a = a * a % mod;` / `e >>= 1;`。★ 实测坑：`a *= a % mod` 只对右侧取模（= 裸平方，exp ≤ 10 全对、首个出错 exp=30）；`exp <<= 1` 死循环；负数底数 `(a % mod + mod) % mod`；乘完立刻取模 + long long；e=0 返回 1 % mod

### 寻路
- [[A星寻路算法]] — A* = Dijkstra + 启发式 f=g+h、可采纳性保证最优
- [[NavMeshAgent 移动控制 — SetDestination 与 transform 直写的冲突]] — agent 是位置的唯一所有者；只 SetDestination 不写 transform；pathPending 与到达判定；LookAt 与 updateRotation 只能活一个；Warp 合法瞬移；从手写巡逻迁移的判断链（四类卡住只有一类需要寻路）+ 方案 A/B + Bake 参数对齐 CC

### 设计模式
- [[单例模式与静态类选型]] — 要对象用单例、只要函数用静态类；静态类做不到的四件事
- [[UI-逻辑-数据分层与事件驱动]] — UI/逻辑/数据三层 + 事件驱动（TaskStateManager 范式）
- [[有限状态机FSM — 手写实现与状态切换边界]] — 手写 FSM 三层骨架、切换边界五要素、FSM vs 行为树 vs GOAP
- [[伤害系统设计 — 接口驱动与职责分层]] — 接口优于继承（C# 单继承 / is-a 不自然）、struct 消息优于参数列表与 SendMessage、数值与表现分家

### 事件总线
- [[事件总线实现 — 订阅令牌与发布期快照]] — 发布前锁定 count 让新增订阅下次生效；取消只标记不 RemoveAt；墓碑在非发布期压缩；订阅者异常隔离

### 状态机
- [[有限状态机FSM — 手写实现与状态切换边界]] — 手写 FSM 三层骨架、切换边界五要素、FSM vs 行为树 vs GOAP

### AI
- [[有限状态机FSM — 手写实现与状态切换边界]] — 手写 FSM 三层骨架、切换边界五要素、FSM vs 行为树 vs GOAP
- [[巡逻保安AI — FSM与行为树的机制差异与选型]] — **FSM 与行为树六维差异**；Running 是记忆不是状态、打断来自 Reactive Selector、FSM 病根是状态两两耦合；巡逻保安选 FSM 的完整实现；换 BT 的四个信号 + 混用实践
- [[行为树工程实现 — 黑板、RUNNING 中断与节点生命周期]] — 手写 BT 工程三件套：黑板查找链与三态陷阱（含字符串 key 零保护）、Sequence 遇 RUNNING 必须立刻 return、持续型动作的让位条件、节点依赖注入与 OnEnter/OnExit；实战 16 个 bug 根因与修复

### 行为树
- [[巡逻保安AI — FSM与行为树的机制差异与选型]] — Selector / Sequence / Condition 的语义与打断能力；BT 与 FSM 的选型判断（状态数 / 组合需求 / 谁维护 / 框架成本）
- [[行为树工程实现 — 黑板、RUNNING 中断与节点生命周期]] — 黑板（GetData 沿父链 / SetData 用索引器 / 三态问题 / 常量类收口）、Sequence 与 Selector 对 RUNNING 的不对称处理、顺序即优先级、恒 RUNNING 饿死兄弟分支、Attach 可见性与 params 构造、节点生命周期与依赖注入

### 架构
- [[有限状态机FSM — 手写实现与状态切换边界]] — 手写 FSM 三层骨架、切换边界五要素、FSM vs 行为树 vs GOAP
- [[巡逻保安AI — FSM与行为树的机制差异与选型]] — 「按规模选范式」：4 状态用 FSM（零框架代码），行为涨到 8~10 个且有组合需求才换 BT
- [[行为树工程实现 — 黑板、RUNNING 中断与节点生命周期]] — 框架基类设计：消息方法必须 virtual（子类重声明会静默隐藏）、运行时程序集不得引用 UnityEditor
- [[伤害系统设计 — 接口驱动与职责分层]] — 投递层/协议层/受体层三层切分：子弹只认 `IDamageable`；`Health` 纯数值 + 事件外抛；死亡幂等（`OnDied` 至多一次）与阵营归属
- [[UI 框架搭建 — Manager-Ctrl-View 三层与页面栈]] — Manager 管实例/层级/页面栈、Ctrl 泛型单例发指令、View 只管开关；`ViewLevel` 三档 ↔ Canvas 三子层

### 序列化
- [[Unity 序列化机制]] — Unity 序列化器范围/限制、6.6 原生 Dictionary 序列化
- [[Protobuf 序列化 — proto3 语法、线格式与 Unity 接入]] — 字段号寻址与线格式、proto3 无 presence、protoc 生成、Unity 引 DLL 与分帧两层长度

### 集合
- [[List Capacity 与 Count — 环形索引的经典误用]] — Capacity≠Count；环形索引模数必须是 Count；RemoveAt(0) 是 O(n)

### 数据结构
- [[两个链表的第一个公共结点]] — 单链表相交必 Y 形；双指针走完自己走对方（剑指 52）
- [[链表中环的入口结点]] — 快慢指针 + a=(n-1)L+c 推导（剑指 23）
- [[哈希表冲突解决与Dictionary底层]] — 链地址法/开放地址法、C# Dictionary 扩容机制
- [[链表反转]] — 三指针迭代与递归两种写法
- [[排序算法-快排归并堆排]] — 快排/归并/堆排复杂度对比
- [[递归与迭代转换]] — 尾递归转循环、一般递归用栈/队列显式保存状态
- [[动态规划入门]] — 最优子结构/重叠子问题、三板斧套路
- [[滑动窗口的最大值]] — 单调队列是 deque 的两端玩法（pop_front + pop_back 同时用）；存下标才能按位置淘汰
- [[数位加减凑倍数]] — 比特位枚举（mask 的 bit i 对应 10ⁱ），天然无回溯副作用
- [[二分查找]] — 原理、比较次数推导、O(log n)
- [[贪心算法入门]] — 局部最优、找零钱翻车案例
- [[二叉搜索树BST]] — 中序=升序；递归插入/查找/删除；顺序插入退化为链 → 需平衡树
- [[二叉平衡树AVL]] — 自平衡 BST：平衡因子 + 旋转维持平衡（BST → AVL → 红黑树 主线中段）
- [[红黑树]] — 自平衡 BST；C++ map/set 底层；Java HashMap 链表 ≥8 树化
- [[二叉搜索树转双向链表]] — BST 中序串联成双向链表；left 指前驱 / right 指后继（剑指 36）
- [[对称的二叉树]] — 递归判左右子树互为镜像；交叉配对 + 三类终止条件（剑指 28）
- [[合并二叉树]] — 两树递归合并：同侧配对、值相加、空侧整棵接管（LC 617）
- [[二叉树的镜像]] — 逐节点交换左右孩子指针；结构与遍历顺序无关（剑指 27）
- [[验证二叉搜索树]] — BST 约束是子树级；区间收紧 + 中序升序两种判法（剑指 98）
- [[完全二叉树]] — 形状约束（靠左连续）；1-based 左 2i / 右 2i+1 / 父 i/2
- [[用vector实现栈]] — size 与 capacity 是两个账本；扩容整体搬家 → 旧引用失效；std::stack 默认 deque 因为不搬家
- [[判断完全二叉树]] — 层序 BFS 找「断层」；空之后不能再有非空（LC 958）
- [[平衡二叉树]] — `bf = 左高 − 右高`（非节点数差）；严格/弱/随机/均摊四档
- [[判断平衡二叉树]] — `abs(hl−hr) <= 1`，差 1 也合法；必须递归到每个节点
- [[二叉搜索树的最近公共祖先]] — BST 有序性预判方向，无需存路径；都小走左 / 都大走右 / 否则即答案
- [[二叉树的最近公共祖先]] — 无有序性 → 只能后序汇合；返回值是「命中节点或 LCA」混合语义
- [[二叉树的序列化与反序列化]] — char 装不下 int 须 to_string；空节点用 # 占位才能唯一还原
- [[重建二叉树]] — 序列反推结构；哈希表「值→中序下标」把 O(n²) 降到 O(n)
- [[二叉树的右视图]] — DFS「根-右-左」时同深度首现即最右；`depth == res.size()` 的语义是「该深度尚未记录」
- [[栈的输出序列种数]] — LIFO 的直接推论：能由栈产生的排列不含 312 模式；种数 = 卡特兰数
- [[最长公共子串]] — 二维 DP `dp[i][j]` = 以 `s1[i-1]`、`s2[j-1]` 结尾的最长公共子串；滚动数组降到 O(m) 空间（换行后要 fill 清空）
- [[二十四点游戏]] — 每次合并两个数把规模 n 降到 n-1；六种运算里 `-` 和 `/` 两个方向都要枚举
- [[三角形的最大相邻连通块]] — 三角形当节点、共享边当边，**并查集**求最大连通分量 O(n²)；DFS 求连通块等价
- [[正则表达式匹配]] — 二维 DP，`dp[0][j]` 只对 `X*X*X*...` 这类整体可空的模式为真；滚动到 O(n) 要保留本行数据
- [[大数加法]] — 字符串模拟竖式加法；`carry` 必须进循环条件，否则最高位进位无输入位负责
- [[合并两个有序数组]] — 有序数组原地合并的三指针写法；A 剩的不用动（`k` 恒等于 `i`），只需补 B
- [[判断是否为回文字符串]] — 双指针往中间收的收尾差异：奇数停在 `i == j`、偶数停在 `i == j + 1`
- [[最小覆盖子串]] — `need` + `window` 两张频率表 + `matched` 计数，同类滑窗题的标准骨架
- [[接雨水]] — 前后缀最大值数组 vs 双指针 vs 单调栈三种视角；`vector::operator[]` 越界不检查
- [[螺旋矩阵]] — 二维矩阵按圈访问；`vector<vector<bool>> visited` 与四边界收缩两种状态表示
- [[旋转矩阵]] — n×n 原地旋转；转置（`j=i+1` 上三角）+ 逐行 reverse 是更稳的等价写法
- [[序列维护八操作]] — 一题覆盖 `push_back` / `pop_back` / `a[i]` / `insert` / `sort` / `size` 六个接口的映射
- [[栈的操作命令分发]] — stack 的 push/pop/top/size/empty 四件套；`pop` 只删不返，取栈顶前必须判空
- [[集合操作与前驱后继]] — `set` 是红黑树，增删查 O(log n)、迭代器只能 ++/--；要重复元素用 multiset
- [[多重集合操作]] — `multiset` 接口同 set，差异只在重复语义（erase/count）；每个重复元素是独立的树节点
- [[整数优先队列]] — 堆 = 完全二叉树 + 数组存储；push 上浮 / pop 末尾搬根再下沉，均 `O(log n)`
- [[字符串哈希]] — `unordered_set` 自带去重、`reserve(n*2)` 免 14 次 rehash；`std::hash<string>` 是 MurmurHash
- [[大整数哈希]] — 5e6 次操作：开放地址法 152 ms vs `unordered_map` 801 ms；`x & MASK` 需 splitmix64 防退化
- [[元素方碑能量均衡]] — 只需 `O(1)` 空间：边读边把 x 累加到 sOdd / sEven，连数组都不用存
- [[一年中的第几天]] — `pre[]` 是月份天数数组的前缀和，下标与月份对齐（`pre[1]=0`）
- [[多项式输出]] — 系数存 `int` 而非 `string`，输出时 `to_string`，省掉一堆字符比较
- [[最大FST距离]] — 边读边维护四个极值，`O(1)` 空间，不必存整个数组
- [[构造数独]] — 循环矩阵 `B[i][j] = row[(j+i) % n]`，只需存第一行，`O(n)` 空间

### 物理
- [[Physics Raycast 与 NonAlloc]] — LayerMask 过滤、NonAlloc 零分配射线检测；2D 版（Physics2D）与 3D 的 API 差异、射线的成本判断
- [[Rigidbody 睡眠与 Trigger Collider]] — 睡眠机制省模拟、传送不唤醒坑、Trigger vs Collider
- [[CharacterController移动 — Move vs SimpleMove]] — Move（位移/帧）vs SimpleMove（速度/秒）；手写巡逻六坑：三维 Distance 拍平、重力未乘 dt、LookRotation 未去 y、位移用原始 Dir 侧滑、**速度变量没 clamp（负 runSpeed → 面朝前方倒着走）**、**Apply Root Motion 与 CC 双驱动位移**
- [[NavMeshAgent 移动控制 — SetDestination 与 transform 直写的冲突]] — updatePosition/updateRotation 双写冲突、pathPending 与 remainingDistance、stoppingDistance 到达判定、enabled=false vs isStopped、Warp 瞬移、十坑清单
- [[配置表读取 — Excel 导表、三行表头与反射映射]] — 三行表头跳过、SpreadsheetML 结构、XmlDocument 五坑、JsonUtility 五限制、反射逐字匹配

### 数据驱动
- [[scriptableobject数据驱动设计]] — 从面试题出发，由浅入深讲解 ScriptableObject 的原理与应用
- [[配置表读取 — Excel 导表、三行表头与反射映射]] — Excel → 中间格式 → 运行时反射映射的完整链路与九项校验清单

### 每日学习
- [[unity知识点-2026-04-28]] — 今日学习：DOTS + 协程/UniTask + 对象池 + URP优化 + Profiler采样
- [[unity知识点-2026-04-29]] — 今日知识点：工业仿真网络同步方案 — 状态同步 vs 帧同步

### 渲染
- [[urp移动优化]] — URP 渲染管线在移动端的优化配置与技巧
- [[UGUI 图集原理与合批]] — 图集共享纹理免切换、Mask vs RectMask2D、动静分离
- [[UGUI DrawCall 与性能优化]] — UGUI 合批五条件、破批十大元凶、Overdraw 与诊断
- [[Unity 渲染批处理体系]] — SRP Batcher / GPU Instancing / 静态动态合批
- [[URP 卡通描边 — 法线外扩与 ZOffset]] — 两 Pass 描边：法线外扩 + Cull Front、屏幕恒定线宽补偿、ZOffset 治脸部脏描边
- [[平面反射 — 镜像相机、斜投影裁剪与反射贴图采样]] — 镜像相机 + 斜投影裁剪 + GL.invertCulling + 屏幕空间采样；三方案边界与十坑
- [[Texture2D 与字节互转 — EncodeToPNG、LoadImage 与图集区域拷贝]] — Sprite/Texture2D/byte[] 互转五步、rect vs textureRect、SetPixels 参数语义、Read/Write Enabled、原生内存必须 Destroy

### 贴图与图片编码
- [[Texture2D 与字节互转 — EncodeToPNG、LoadImage 与图集区域拷贝]] — 头像上传：图集抠图 → PNG 编码 → protobuf bytes → MySQL BLOB；PNG/JPG/RawTextureData 取舍、UnsafeWrap 零拷贝契约

### 描边
- [[URP 卡通描边 — 法线外扩与 ZOffset]] — 背面外扩法做描边：沿顶点法线推 + 反转剔除只渲染背面；ZOffset / 深度偏移解决描边被自身表面穿插截断

### 平面反射
- [[平面反射 — 镜像相机、斜投影裁剪与反射贴图采样]] — 镜像矩阵、`CalculateObliqueMatrix`、绕序翻转、RT/镜像相机生命周期

### 网络
- [[Nagle 算法与 IO 模型 — 40ms 陷阱、epoll 与并发连接]] — Nagle × Delayed ACK 的 40ms 地板与抓包特征、NoDelay；五大 IO 模型与 select/poll/epoll、一连接一线程的 C10K 代价
- [[TCP 与 UDP 的区别与游戏选型]] — 面向连接/可靠/字节流 vs 无连接/不可靠/数据报；游戏选型与自研可靠 UDP
- [[可靠 UDP 与 KCP 原理]] — 可靠 UDP 的四个机制、KCP 与 TCP 差异、可靠与不可靠双通道分流
- [[Socket 通讯与心跳重连机制]] — `Accept` 返回新 socket、半开连接与 KeepAlive 不够用的理由、心跳参数与 NAT 约束、重连退避与抖动
- [[TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型]] — 字节流边界、长度前缀拆包、IO 回调线程与主线程泵、thread-per-client 代价
- [[Protobuf 序列化 — proto3 语法、线格式与 Unity 接入]] — 协议层序列化：字段号寻址、varint、外层 4 字节分帧与内层长度前缀的两层关系
- [[逐条拉取与列表复用 — N+1 请求瀑布、模板节点与路由注册]] — N+1 请求与串行瀑布、列表项复用四件套、`Dictionary.Add` 重复 key 抛异常与路由表覆盖
- [[好友关系三态设计 — Sent、Received、Accepted 与申请方向]] — 单字段表达申请方向与阶段（Sent=-1/Received=0/Accepted=1）、镜像行方向相反、同意需双向校验、旧数据语义翻转

### 分帧
- [[TCP 分帧与异步收发 — 粘包处理与 IO 回调线程模型]] — 半包/粘包/零长度即断开；长度前缀发包与累积缓冲区 `while` 拆包；`NoDelay` 治不了粘包

### 心跳与重连
- [[Socket 通讯与心跳重连机制]] — 为什么需要应用层心跳、Ping-Pong 设计、间隔与超时的取值依据、重连 ≠ 重新 Connect

### 网络同步
- [[unity网络同步方案-状态同步vs帧同步]] — 工业数字孪生场景中两种网络同步方案的对比与选型

### 数据库
- [[MySQL 数据访问 — MySqlConnector 连接池与参数化查询]] — 连接池借还语义（Min/Max Pool Size 真实含义）、三层 using 与 Reader 未关的连接归还、参数化防注入原理、手算主键的并发竞态、密码存储、同步查库阻塞接收线程
- [[MySQL 索引与事务 — B+树、回表与隔离级别]] — B+树为何矮胖且利于范围查询、聚簇/二级索引与回表、最左前缀与失效场景、ACID 靠什么日志、四隔离级别与三问题、MVCC + Next-Key Lock 压幻读、对照手算主键竞态

### 操作系统
- [[进程与线程 — 基本概念与关系]] — 进程=资源分配单位、线程=调度单位；共享代码段/数据段/堆、独享栈/寄存器/TID；线程崩溃带走整个进程；切换开销与 TLB

### 进程与线程
- [[进程与线程 — 基本概念与关系]] — 「栈是私有的，堆是大家的」；`count++` 非原子与三种修法；进程/线程/协程三层对比；Unity 主线程-子线程映射
- [[Nagle 算法与 IO 模型 — 40ms 陷阱、epoll 与并发连接]] — 五大 IO 模型两个维度、同步/异步分界在数据拷贝阶段、select/poll/epoll 与 IOCP、thread-per-client 的 C10K 代价

### 输入系统
- [[unity-inputsystem详解]] — 从面试题出发，由浅入深讲解 Unity Input System 的原理与应用；第 8 节补重开局泄漏（`InputSystem_Actions` 非 UnityEngine.Object，`LoadScene` 不销毁 → MissingReferenceException）

### 动画
- [[DOTween与协程选型]] — 协程管流程、DOTween 管补间，可中断可控是核心差异

### 生命周期
- [[MonoBehaviour生命周期与SetActive的坑]] — 执行顺序分阶段（Start 的依赖保证）；active 与 enabled 两开关分界；首次 vs 再次激活；Instantiate 同步跑 Awake
- [[Update-FixedUpdate-LateUpdate执行时机]] — 三 Update 分工与两套时钟解耦
- [[Unity 类继承体系 Object-Component-Behaviour-MonoBehaviour]] — Object→Component→Behaviour/MonoBehaviour 全景；BehaviourManager 派发与 enabled/isActiveAndEnabled 区别
- [[Unity 消息方法的虚方法隐藏 — override 与 new]] — 消息按名字派发到最派生实现；`private void Awake()` 隐藏基类 virtual → 基类逻辑静默不执行（只有 CS0114 警告）

### 继承与重写
- [[Unity 消息方法的虚方法隐藏 — override 与 new]] — 隐藏 vs 覆盖的派发差异、三个真实现场（Player.Awake / Player.Update）、`protected override` + `base.` 与「非虚消息 + 虚钩子」两种正解

### UGUI
- [[UGUI Canvas 渲染模式与屏幕适配]] — Canvas 三渲染模式 + Canvas Scaler 三模式 + 刘海屏 SafeArea
- [[UGUI 事件系统与射线检测链路]] — 事件触发链路、GraphicRaycaster 射线流程、Raycast Target 代价
- [[UGUI 拖拽实现与拖放检测]] — 拖拽四接口骨架、落点判定三方案、碰撞检测失效八条根因
- [[UGUI DrawCall 与性能优化]] — 合批五条件、破批十大元凶、Overdraw、诊断工具链
- [[UGUI多级UI性能优化与Canvas重建]] — Canvas Rebuild 根因与四层优化
- [[UGUI事件接口与EventTrigger]] — IPointerMoveHandler 不生效四大原因
- [[UGUI布局系统与强制刷新]] — LayoutGroup 动态加子项不刷新的解法
- [[TMP Text 零分配更新]] — TMP SetText 零分配更新文本
- [[UGUI 图集原理与合批]] — 图集共享纹理免切换、Mask vs RectMask2D、动静分离

### UI 框架
- [[UI 框架搭建 — Manager-Ctrl-View 三层与页面栈]] — 三层分工 + ViewLevel 三档 ↔ Canvas 三子层 + 页面栈语义；`RuntimeInitializeOnLoadMethod` 时机与首场景错位（Editor 能跑、打包 NRE）+ 六个实战坑

### Canvas
- [[UGUI Canvas 渲染模式与屏幕适配]] — Overlay / Screen Space-Camera / World Space 渲染时机与 Event Camera 坑
- [[UGUI多级UI性能优化与Canvas重建]] — Canvas Rebuild 机制与动静分离拆 Canvas

### 屏幕适配
- [[UGUI Canvas 渲染模式与屏幕适配]] — Canvas Scaler 三模式、Match 公式、刘海屏 SafeArea 适配

### 事件系统
- [[UGUI 事件系统与射线检测链路]] — EventSystem / InputModule / Raycaster 三角色与 ExecuteEvents 冒泡
- [[UGUI 拖拽实现与拖放检测]] — 拖拽四接口与释放帧 OnDrop→OnEndDrag 时序
- [[委托与事件]] — C# event 的订阅/退订机制与 UnityEvent 取舍

### 射线检测
- [[UGUI 事件系统与射线检测链路]] — GraphicRaycaster 源码级过滤流程与排序规则
- [[Physics Raycast 与 NonAlloc]] — LayerMask 过滤、NonAlloc 零分配射线检测

### 拖拽
- [[UGUI 拖拽实现与拖放检测]] — 背包拖拽四接口骨架与拖放探测三方案

### 物理检测
- [[UGUI 拖拽实现与拖放检测]] — UI 拖拽无 Collider、Kinematic vs Static 不触发、手动 Query 兜底
- [[Rigidbody 睡眠与 Trigger Collider]] — 睡眠机制省模拟、传送不唤醒坑、Trigger vs Collider

### 命中判定
- [[魂类命中判定 — 动画窗口与多段去重]] — 动画驱动的判定窗口、HashSet 去重与连段重置、部位倍率与削韧、i-frame 曲线驱动、顿帧必须 Realtime

### DrawCall
- [[UGUI DrawCall 与性能优化]] — UGUI 合批五条件与破批十大元凶
- [[字体与文本合批]] — 字体/文本侧的合批条件与 fallback 拆 submesh
- [[Unity 渲染批处理体系]] — SRP Batcher / GPU Instancing / 静态动态合批（3D 侧）

### 资源管理
- [[AssetBundle 生命周期与卸载语义]] — Unload(false/true)、依赖顺序、粉红材质排查

### 热更新
- [[热更新 HybridCLR — AOT 泛型元数据补全]] — 程序集剥离、清单 MD5 下发、AOT 泛型元数据补全
- [[YooAssets 热更新流程 — HybridCLR 实战]] — YooAssets 三档运行模式 + 八步热更链路 + Assembly.Load 动态加载 + YooAsset 3.0.6 官方示例首次打包实证（打包配置项语义 / 补丁 FSM 八节点及各节点实现细节 / HostPlayMode 两个独立坑：BundledCopyOption 与 CDN 版本错位）

### 闭包
- [[C# 闭包与委托 — 隐藏类与 GC 陷阱]] — 隐藏类搬变量、存活期=委托引用、闭包泄漏
- [[委托与事件]] — delegate 是函数指针+target；event 是 delegate 字段的封装（外部只能 +=/-=）

### 架构
- [[UI-逻辑-数据分层与事件驱动]] — UI/逻辑/数据三层 + 事件驱动（TaskStateManager 范式）
- [[Unity 类继承体系 Object-Component-Behaviour-MonoBehaviour]] — Object→Component→Behaviour/MonoBehaviour 体系全景；Component 两条腿（Behaviour vs 直接继承）；3D 与 2D 物理设计不对称

### 类层级
- [[Unity 类继承体系 Object-Component-Behaviour-MonoBehaviour]] — UnityEngine.Object 四大分支 + Component 两条腿（走 Behaviour 与直接继承）完整体系；12 道面试追问

### scripting
- [[IL2CPP 编译原理与陷阱]] — IL2CPP 编译流水线、泛型处理、代码裁剪、反射限制、Mono 对比
- [[协程原理与unitask]] — Unity 协程工作原理、IL 层状态机、yield 指令恢复时机、UniTask 替代
- [[Unity 序列化机制]] — 序列化器范围与限制、Dictionary 三绕路、6.6 原生 Dictionary
- [[Unity 类继承体系 Object-Component-Behaviour-MonoBehaviour]] — 类继承体系全景、BehaviourManager 派发、Component 两条腿

### 二叉树
- [[二叉搜索树BST]] — 中序=升序；插入/删除三情况；递归每层 return
- [[二叉平衡树AVL]] — 平衡因子 / 最小失衡子树 / 四型旋转；插入 1 次 vs 删除 O(log n) 次
- [[红黑树]] — 五性质、插入三 case、2-3-4 树同构、AVL 对比
- [[二叉搜索树转双向链表]] — 中序遍历顺便接左右指针；prev 引用传参 + 后序位置改 left
- [[对称的二叉树]] — 结构镜像递归（交叉比较）；终止条件顺序 都空/一空/值不等
- [[合并二叉树]] — 同侧配对（`a->left` 配 `b->left`）；与对称二叉树互为对照
- [[二叉树的右视图]] — BFS 取每层最后（先存 sz）/ DFS 根-右-左 + `depth==size` 首现；顺序反了是左视图
- [[二叉树的镜像]] — 单参逐节点 swap；与对称二叉树的「双参成对」骨架正好相反
- [[验证二叉搜索树]] — 上下界 `(low, high)` 下传；或中序 `prev` 引用校验递增
- [[完全二叉树]] — 与 BST 正交：管形状不管值；判定用 BFS（空节点也入队）
- [[判断完全二叉树]] — 唯一故意让 nullptr 入队的 BFS；判空再入队会恒返回 true
- [[平衡二叉树]] — 第三个正交维度（高度）；与完全二叉树（形状）、BST（值序）互相独立
- [[判断平衡二叉树]] — 全树性质题；与《验证二叉搜索树》同构（都易只看根）
- [[二叉搜索树的最近公共祖先]] — 自顶向下单向下降；对比 LC236 普通二叉树需后序自底向上
- [[二叉树的最近公共祖先]] — 后序 DFS 的典型应用；与 BST 版构成「自顶向下 vs 自底向上」对照
- [[二叉树的序列化与反序列化]] — BFS 层序版 + DFS 前序版；两种遍历范式的应用对照
- [[重建二叉树]] — 分治递归：前序给根、中序给切分；右子树起点 `+1` 跳过根

### cpp
- [[二叉搜索树BST]] — 递归 insert/search/remove，中序升序验证
- [[二叉平衡树AVL]] — AVL.cpp 手搓（rotateLeft/Right + 四型判定；remove 待重建）
- [[红黑树]] — RBT.cpp 手搓（rotateLeft/Right + fixInsert 待完成）
- [[二叉搜索树转双向链表]] — 手搓中序递归串联；`TreeNode*&` 引用传参的核心坑
- [[对称的二叉树]] — 手搓镜像递归 `isMirror(a,b)`；交叉比较写反就变成判「两树相同」
- [[合并二叉树]] — 手搓双参递归 `mergeTrees(a,b)`；返回值必须接住、原地改入参的副作用
- [[二叉树的右视图]] — 手搓不建树版：四参区间递归 + `leftSize` 先算再递归右子树
- [[二叉树的镜像]] — 手搓单参递归 `swap(left,right)`；不要把 `val` 当成交换对象
- [[验证二叉搜索树]] — 手搓 `check(node, low, high)`；边界用 `LLONG_MIN/LLONG_MAX`（Windows `long` 是 32 位）
- [[完全二叉树]] — 手搓 `isComplete` BFS；注意故意把 `nullptr` 入队标记断层
- [[用vector实现栈]] — 手搓模板 `template<typename T> class MyStack`；`T& top()` 返回引用 + 异常安全版 `T pop()`
- [[判断完全二叉树]] — 手搓 `seenEmpty` 状态机 + `queue<pair<TreeNode*,long long>>` 编号法
- [[平衡二叉树]] — 旋转只改结构不改中序；四型旋转细节见 AVL 篇
- [[判断平衡二叉树]] — 手搓 `getHeight` 返回 -1 当双职责哨兵；短路不能省
- [[二叉搜索树的最近公共祖先]] — 手搓三支判断；`else return cur` 兜底「分叉」与「自身是祖先」
- [[二叉树的最近公共祖先]] — 手搓 8 行后序；`if (left && right) return root;` 是核心一句
- [[二叉树的序列化与反序列化]] — 手搓 string 缓冲 + `new char[]` + strcpy；栈上对象返回必悬空
- [[重建二叉树]] — 手搓四参区间递归 `build(pre,pl,pr,vin,il,ir)`；`pl > pr` 判空
- [[滑动窗口的最大值]] — 手搓 `deque<int>` 存下标；三行核心：弹尾 / push_back / 弹头；下标比较代替值比较
- [[数位加减凑倍数]] — 位运算枚举 `mask`，`1 << k` 组合；注意 `val > 0` 与 `LLONG_MAX` 哨兵
- [[ACM模式输入输出]] — 手写 main：ios 提速 / 多组 T / while(cin>>n) 读到 EOF / getline + istringstream 解析；endl 会 flush 致 TLE
- [[字符串变形]] — 原地 `reverse(begin, begin+n)` + 逐词 `reverse`；`toupper((unsigned char)c)` 防 UTF-8 负值 UB
- [[最长公共前缀]] — 手写纵向扫描；`strs[0].substr(0, j)` 的第二参是长度；`size()` 与 `int` 比较要强转
- [[验证IP地址]] — 手写 split + 逐段校验；`v = v*10 + (c-'0')` 不是 `+=`；`isdigit((unsigned char)c)`
- [[进制转换]] — `v = v*base + digit(c)`；`0x` 前缀先剥掉不要循环跳过；`stoi(…,16)` 认前缀但 FFFFFFFF 会 out_of_range；`cout << hex` 粘性要 `dec` 关
- [[栈的输出序列种数]] — 卡特兰三实现（公式/递推/DP）+ `__int128` 输出；`res*(n+i)/i` 每步精确整除
- [[最长公共子串]] — 1-based DP 配 0-based 字符串必须写 `s1[i-1]`；`str1[str1.size()]` 返回 `\0` 不崩但读到假数据
- [[二十四点游戏]] — `int / int` 向零截断（12/8=1）；`num.size()-1` 在 size()==0 时下溢致死循环
- [[三角形的最大相邻连通块]] — `vector<int>` 并集判断连通会丢"顶点来源"信息，拼出假共享；判连通必须两两比原始三角形
- [[C++ 调用 C 语言 DLL — extern C 与符号名]] — name mangling 导致符号名不一致、extern "C" 只管名字不管调用约定、dllimport 对全局变量必需
- [[C++ 虚函数机制与空指针调用 — vptr与成员偏移]] — 虚函数 vptr→vtable、非虚静态绑定；null this 三类崩点；未初始化 POD 成员的野指针不确定崩溃
- [[正则表达式匹配]] — `vector<bool>(n)` 少一列是越界 UB 且不崩（时对时错）；判 `X*` 时别漏点号通配
- [[大数加法]] — `sum % 10 + '0'` 写本位、`sum / 10` 给进位；`if (i > 0) i--` 是死循环源头，统一写 `>= 0`；`insert(begin())` 是 O(n²)
- [[合并两个有序数组]] — `int k = m + n - 1` 从末尾倒着写；`A[k--] = A[i--]` 一步到位；数组传参退化不能 `sizeof`
- [[判断是否为回文字符串]] — `(int)str.size() - 1` 防空串下溢；安全判断放 `&&` 左边；`return i >= j;` 一次盖住奇偶
- [[最小覆盖子串]] — `substr(pos, n)` 的 `n` 越界是**截断**不是报错；`map::operator[]` 读不到会插入 0；`INT_MAX` 兜底要单独判
- [[接雨水]] — `vector<int> v; v[n]` 越界读不崩不报错，读到垃圾；返回 `long long` 时累加变量也要 `long long`
- [[螺旋矩阵]] — `matrix[0]` 空矩阵越界；四方向数组 `d[4][2]` 取模是 `%4`；循环次数固定 `m*n` 才不会失控
- [[旋转矩阵]] — 四路轮换必须「先存再覆盖」；`vector` 越界不检查，小规模用例掩盖大 bug
- [[序列维护八操作]] — `insert(begin()+i+1, x)` 的插入位置；`sort(..., greater<int>())` 降序；`size_t` 与 `int` 比较警告
- [[栈的操作命令分发]] — `switch (string)` 是非法的（条件须整型、case 须整型常量）；Java/C# 能 switch 字符串，C++ 不行
- [[集合操作与前驱后继]] — `lower_bound` 是「第一个 >=」不是「第一个 >」；`--s.begin()` 是 UB；`it + 1` 编译不过
- [[多重集合操作]] — `erase(key)` vs `erase(iterator)` 两个重载语义完全不同；`count` 复杂度 `O(log n + k)`
- [[整数优先队列]] — `priority_queue<T, vector<T>, greater<T>>` 三参数写法；比较器表示「什么算小」，堆顶是「最不小」；空堆 top/pop 是 UB
- [[小红闯关]] — 牛客「小红闯关」。n 关按顺序通过，每通过 k 关（**跳过也算**）得一个跳关道具，求最少耗时。★ 模型：第 t 个跳过位置（1-indexed）≥ t·k+1，等价于**每个前缀内跳过数 ≤ (i−1)/k** —— 前缀容量约束下的最大权选取，用小根堆后悔贪心 O(n log n)：先假设跳过，超容量就弹掉最小的。灯皇按「每 k 个位置取最大」，四层问题：窗口写成 k+1 个、`i += k` 致段重叠白扔名额、名额数由循环次数决定、**「每段一个」本身不是最优**（名额可后移；a=[1,1,1,1,100,100]、k=2 时段法 103 而正解 4）。官方样例 3 就挂（输出 7、正确 2）。2400 组对拍（暴力/DP/堆三方 0 差异）他错 32.6%，只修分段仍错 12.3%。
- [[矩形重叠判定]] — 两个轴对齐矩形是否重叠。★ 灯皇的想法：B 左上角指向 A 右上 / A 左下两向量的点乘 < 0（夹角 > 90°）就判重叠 —— **不成立，两个方向都错**：① 结构上只能抓「B 的左上角落进 A」这一类（20 万组实测里真重叠中仅 25.2% 属于此类），漏判率 63.5%；② 「B 左上角不在 A 内」照样可能点乘 < 0，实测 9612 组误判（B 在 A 正上方时 u·v = −1）。正解是**逐维判区间相交**（分离的反面）：x 区间有交且 y 区间有交，4 个比较、O(1)。带旋转的 OBB 才需要向量 —— 用分离轴定理 SAT，4 条边法线投影，投影 = 点乘单位向量，用的是投影不是夹角。另：cos 归一化多余，dot < 0 与 cos < 0 等价，还省掉 sqrt 和除零。
- [[奥赛组队]] — 牛客「奥赛组队」（BISHI52）。n 人各有 a_i、b_i，选 p 人进编程队、s 人进体育队不重叠，最大化总和**并输出方案**（n ≤ 3000）。★ 题眼是**交换论证**：最优解中任意编程队员 x 与体育队员 y 必满足 a_x − b_x ≥ a_y − b_y（否则交换后 a_y + b_x 更大），所以按 a−b 降序后两队被一个分界 k 隔开；固定 k 时前缀取 a 最大的 p 个、后缀取 b 最大的 s 个，枚举 k + 前缀/后缀小根堆，O(n log n)。灯皇代码的 7 处问题：**输入读错**（题目第二行全 a、第三行全 b，他成对读）、`vector(n)` 后又 push_back 变 2n 个且前 n 个是 (0,0)、判据方向反了（更强的被 return 掉）、替换时把 stu 而非 stuOut 递回对方堆、双堆互递归无终止条件、**没输出方案**、result 用 int。实测他的程序跑官方样例输出 0（正确 18）；正解 13.5 万组暴力对拍 0 差异、端到端 250 组方案校验 0 失败、n=3000 跑 0.27s。 ★ 另附「按他原思路怎么改」：骨架可留，补未选池 + 把 a>b 分流换成按 a 取前 p 个 + 判据改成两条路增益比较，修正版 112750 组对拍 0 不一致。
- [[数对的最大公约数之和]] — LeetCode 3867「数对的最大公约数之和」（Biweekly 178）。按 prefixGcd[i] = gcd(nums[i], 前缀最大值) 造数组，排序后最小配最大求 gcd 之和（n ≤ 1e5，nums[i] ≤ 1e9）。★ 灯皇思路全对，唯一 bug 是 **`vector<int> mx(n, INT_MIN)` 之后又 push_back**：前 n 个永远是 INT_MIN，`gcd(mx[i], nums[i])` 变成 `gcd(INT_MIN, x)`；libstdc++ 的 std::gcd 内部用 `-(x)` 取绝对值，`-INT_MIN` 超出 int 范围 → 正是 UBSan 报的 `numeric:126 negation of -2147483648`。实测 mx.size() = 2n、前 n 个全是 -2147483648，prefixGcd 从正确的 3 6 2 8 错成 1 2 2 8，样例 2 输出 3（正确 5）。修法：mx 数组根本不需要，直接 `prefixGcd[i] = gcd(preMax, nums[i])`。修复后两样例 2/5 全对、1800 组随机对拍 0 差异、n=1e5 全 1e9 得 5×10¹³（必须 long long，这一点他做对了）。
- [[矩阵快速幂与斐波那契]] — 用矩阵快速幂把 F(n) 从 O(n) 降到 O(log n)。★ 核心：A = [[0,1],[1,1]] 时 A^n = [[F(n−1), F(n)], [F(n), F(n+1)]]，所以 F(n) = A^n 的 (0,1) 元素。灯皇骨架全对（二进制快速幂 / 单位阵 / A=A*A），5 处问题：**① `vector<vector<int>> result;` 没开大小就 `result[i][j]=0` → 越界 UB**；**② `exp <<= 1` 应为 `exp >>= 1`**（13→26→52→… 永不归零 = 死循环）；③ `R = A*R` 对本题恰好对（都是 A 的幂可交换）但通用应写 `R = R*A`；④ `Fibonacci` 里 `O = {0,1}` 是 1×2 不是 2×2 矩阵，直接取 `matPow(A,k)[0][1]`；⑤ int 溢出（取模 + ll 中间量）且 A 按引用传会被改掉。修复版 k=0..90 对拍 0 差异，fib(10^18) 60 轮出结果。
- [[分数取模与逆元]] — 求 (a/b) mod P（P = 1e9+7 质数）。模意义下没有除法，用费马小定理：`a/b mod P = a * b^(P−2) mod P`。★ 灯皇公式和流程都对，唯一问题是快速幂里**两步乘法都没取模**：`result *= a % mod` 应为 `result = result * a % mod`，`a *= a % mod` 应为 `a = a * a % mod`（`a *= a % mod` ≡ `a = a*(a%mod)`，a 已 < mod 时等于裸 `a*a` → 指数膨胀溢出）。实测：exp ≤ 10 全对（2^10=1024 不超），**首个出错点 exp=30**（2^30 > 1e9+7）；`Solve(1,2)` 输出 949035055（应 500000004），`Solve(7,5)` 甚至出负数 −547833403。修正后 5000 组随机（含负 a）用 `res*b ≡ a (mod P)` 校验 0 错。另附边界（b 为 P 倍数 / 负数取模 / ll 溢出界）与 exgcd 求逆元。 ★ 补：C++ 的 `%` 是截断余数（-7%5=-2），数学 mod 在 [0,m)（-7 mod 5=3），所以才有 `(a%P+P)%P`。
- [[快速幂]] — 同算法思想：`qpow` 模板三行（`e & 1` / 平方取模 / `e >>= 1`）；★ `x *= y % mod` 不等价于 `x = x * y % mod`；取模版 `(1e9+7)² ≈ 1e18` 在 ll 内

## Stats

| Tag | Count |
|-----|-------|
| unity | 40 |
| 算法 | 68 |
| 性能优化 | 10 |
| unity面试 | 16 |
| 数据结构 | 55 |
| 二叉树 | 17 |
| cpp | 60 |
| 每日学习 | 2 |
| DOTS | 1 |
| ECS | 1 |
| Profiler | 1 |
| ScriptableObject | 1 |
| 数据驱动 | 1 |
| InputSystem | 1 |
| 输入系统 | 1 |
| 网络 | 4 |
| 网络同步 | 1 |
| 心跳与重连 | 1 |
| 操作系统 | 1 |
| 进程与线程 | 1 |
| 命中判定 | 1 |
| 事件总线 | 1 |
| 工业仿真 | 1 |
| URP | 1 |
| 渲染 | 6 |
| 描边 | 1 |
| 平面反射 | 1 |
| 协程 | 1 |
| 异步 | 1 |
| 对象池 | 1 |
| 动画 | 1 |
| 生命周期 | 4 |
| UGUI | 9 |
| 物理 | 2 |
| daily | 1 |
| 线程安全 | 1 |
| 资源管理 | 1 |
| 热更新 | 1 |
| 闭包 | 2 |
| 寻路 | 1 |
| 序列化 | 1 |
| 设计模式 | 3 |
| 架构 | 5 |
| AI | 3 |
| 行为树 | 2 |
| 类层级 | 1 |
| scripting | 4 |
| Canvas | 2 |
| 屏幕适配 | 1 |
| 事件系统 | 2 |
| 射线检测 | 2 |
| 拖拽 | 1 |
| 物理检测 | 2 |
| DrawCall | 3 |
| 相机 | 1 |

| 状态机 | 1 |
| 集合 | 1 |
| 继承与重写 | 1 |