---
theme: default
colorSchema: light
routerMode: hash
transition: slide-left
duration: 30min
title: 万级树表性能重构：从瓶颈定位到协议设计
info: |
  从瓶颈定位到协议设计：一次「不造渲染层轮子」的前端性能优化
  技术分享 · 约 30 分钟
htmlAttrs:
  lang: zh-CN
---

<div class="badge bg-blue-100 text-blue-800">技术分享 · 前端性能优化</div>

# 万级树表性能重构

## 从瓶颈定位到协议设计

<div class="mt-8 text-lg opacity-80">

三个判断 · 四个机制 · 一条从数据到 DOM 的链路

</div>

<div class="mt-6 text-base opacity-70">

不造渲染层轮子，把投入转到真正卡住主线程的地方

</div>

<div class="abs-br m-6 text-sm opacity-60">
Space / → 翻页 · 左下角按钮或新开 /presenter 看讲者视图
</div>

<!--
今天分享一个万级树表的性能重构。先说结论，避免大家猜：核心判断是瓶颈不在渲染层，在数据层。
用一句话立题——不是「我们写了个更快的大表格」，而是「先用数据证明瓶颈在哪，再把投入转到对的一层」。
这场分享会交代三件事：我们怎么看出来是数据层的、在那一层做了什么、以及怎么证明它真的变快了。
开场停一秒，等大家坐定再翻。
-->

---

# 问题现场

<div class="text-2xl font-bold text-blue-700 mt-2">万级节点</div>
<div class="text-lg opacity-80">测算系统的产品树 · 树深 4–5 层</div>

<v-clicks>

<div class="mt-6 text-lg">

**逐层展开 · 全部展开 · 滚动加载 · 折叠切换**

</div>

- 不可变更新：往深层插 100 个子节点，朴素做法 O(n×m)
- 树展平：引用一变就全量重算 scrollHeight
- 全量遍历：expandAll / collapseAll 要改整棵树的展开态
- GC 抖动：全量克隆产生短命对象，V8 高频 GC 掉帧

</v-clicks>

<!--
按设计文档的问题定义讲：业务场景是测算系统的产品树，节点可达万级、树深四到五层，用户需要逐层展开、全部展开、滚动加载、折叠切换。
常见做法是用虚拟滚动解决渲染瓶颈，但虚拟滚动之后真正的卡点在渲染之前，在 JS 数据层——文档列了四类：不可变更新 O(n×m)、树展平全量重算、全量遍历、GC 抖动。
这四条就是后面所有方案的靶子，先让听众记住，再告诉他们虚拟滚动只能解决其中哪一类。
每条要点出现后稍作停顿再讲下一条。
先别急着上方案，看一个反直觉的发现。
-->

---
layout: statement
---

# 虚拟滚动解决 DOM 数量

# 不解决 JS 计算

<!--
这是全场的题眼，放慢语速。
先抛个问题：「用了虚拟滚动，视口只剩 30 行，还会卡吗？」——留几秒让大家猜，再揭晓：会卡。
因为 JS 和渲染在同一主线程互斥，JS 花 300ms，用户就感知 0.3 秒卡顿；虚拟滚动把 DOM 数量降下来了，但每次数据变更要做的 JS 计算一点没少。
这句话是我们后面所有决定的起点：既然瓶颈在 JS，那优化就该投在数据层，而不是继续在渲染层打转。
一句一停地念出这两行结论，记住这个判断，后面三段都围着它转。
-->

---

# 今天讲三件事

<div class="mt-2 text-lg opacity-60">一份导航：讲什么 · 为什么 · 各占多少时间</div>

<div class="mt-8 grid grid-cols-3 gap-4">

<div class="p-4 bg-blue-50 rounded-lg border-t-4 border-blue-500">

<div class="text-sm text-blue-700 font-bold">第一段 · ~5 分</div>
<div class="text-xl font-bold mt-2">问题与架构</div>
<div class="text-sm mt-2 opacity-70">瓶颈在 JS 数据层，不在 DOM</div>

</div>

<div class="p-4 bg-emerald-50 rounded-lg border-t-4 border-emerald-500">

<div class="text-sm text-emerald-700 font-bold">第二段 · ~15 分</div>
<div class="text-xl font-bold mt-2">四个核心机制</div>
<div class="text-sm mt-2 opacity-70">路径、顺序、位置、维度</div>

</div>

<div class="p-4 bg-amber-50 rounded-lg border-t-4 border-amber-500">

<div class="text-sm text-amber-700 font-bold">第三段 · ~8 分</div>
<div class="text-xl font-bold mt-2">渲染链路与工程化</div>
<div class="text-sm mt-2 opacity-70">行不订阅，靠引用变化</div>

</div>

</div>

<div class="mt-8 text-base opacity-70">

中间那段是重点 · 每段结束留时间讨论

</div>

<!--
给大家一张地图：三段——问题与架构、四条重构线与四个机制、渲染链路与工程化。
说明时间分配：第一段约五分钟，第二段约十五分钟是重点，第三段约八分钟。
三张卡片从左到右指一遍，让听众先有全局印象，再逐段展开。
如果时间被压缩，优先保机制部分，架构和工程化各用一页带过。
-->

---
layout: section
---

# 第一段：从现象到架构

<!--
进入第一段，从现象走到架构。停一秒消化上一页的结论。
接下来回答一个问题：既然要动数据层，那这套系统是怎么分层的、哪些东西该放在哪一层。
先看这套系统怎么分层。
-->

---

# 五层架构

```mermaid
graph LR
  A["组件层<br/>PerfxTreeTable"] --> B["渲染层<br/>AntD Table virtual<br/>/ MobileTreeList"]
  B --> C["通知层<br/>ObserverProvider<br/>/ Notifier"]
  C --> D["状态层<br/>Zustand stores"]
  D --> E["服务层<br/>real / mock"]
  C -. "占位行挂载→通知取数" .-> D
```

<div class="mt-3 grid grid-cols-5 gap-2 text-xs opacity-80">
  <div>接 props<br/>暴露接口</div>
  <div>画 DOM<br/>虚拟滚动</div>
  <div>桥：占位行<br/>挂载即通知</div>
  <div>持数据<br/>持游标</div>
  <div>真实 / mock<br/>可切换</div>
</div>

<div class="mt-4 text-base opacity-70">

渲染层交给 AntD，协议层与状态层自研；**换组件库无需改动数据层**

</div>

<!--
别念图上的字，讲分层的理由。
从上往下走一遍：组件层接 props、暴露接口；渲染层画 DOM、负责虚拟滚动；通知层是桥——占位行一挂载就通知状态层取数；状态层持数据和游标；服务层负责真实与 mock 的切换。
最关键的一句：渲染层交给 AntD，协议层和状态层是我们自己的。设计文档原话是「换组件库无需改动数据层」——协议和状态不依赖具体 UI 库，这才是分层做对了的证据。
注意通知层那条虚线，它是整套按需加载的回路起点：占位行不只是 UI，它还是探测器。
用一句话点出状态该放哪，进入下一页。
-->

---
layout: two-cols
layoutClass: gap-12
---

# 状态放哪：一个判断标准

<div class="grid grid-cols-1 gap-3 text-base">

<div class="p-3 border-l-4 border-blue-500 bg-blue-50">

**需要驱动界面、需要被记录的**

→ 放状态层：树数据、展开集合、加载位置

</div>

<div class="p-3 border-l-4 border-amber-500 bg-amber-50">

**跟一次请求同生共死的**

→ 放闭包：当下这次请求的取消器

</div>

<div class="p-3 border-l-4 border-emerald-500 bg-emerald-50">

**纯机制、没有渲染语义的**

→ 放闭包：合并队列、展示数据构造

</div>

</div>

::right::

<div class="mt-16 text-xl">

> 驱动渲染的进状态层，其余留闭包。

</div>

<div class="mt-8 text-sm opacity-70">

判断标准只有一条：**它变了，界面要不要跟着变？**

</div>

<div class="mt-4 text-sm opacity-70">

反例：请求取消器进 store → 污染快照、无法序列化、取消时机脱离组件实例

</div>

<!--
先给判断标准，不要先给分类：问自己「它变了，界面要不要跟着变」。
要变、而且需要被记录下来的，进状态层；跟一次请求同生共死的，比如这次请求的取消器，放闭包；纯机制没有渲染语义的，比如合并队列和展示数据构造，也放闭包。
再举反例：如果把请求取消器放进状态层，会污染快照、无法序列化，而且取消时机脱离组件实例——本来是「这次请求的事」，被放进了「全局的事」。
一句话收束：驱动渲染的进状态层，其余留闭包。这条判断比记住任何一个具体名字都重要。
三张卡片按「要变 / 同生共死 / 纯机制」的顺序讲，每张停一下。架构讲完，看我们在这些层上做了哪些重构。
-->

---

# 四条重构线

| 线 | 症状 | 方案 | 沉淀的经验 |
|----|------|------|-----------|
| **1 · 主线** | 批量插入慢，O(n×m) | 只复制变更路径 | 成本大头不在克隆，在查找 |
| 2 · 支线 | 快速滚动列表往下跳 | 有序合并队列 | 两个不对等约束，在不同层解决 |
| 3 · 支线 | 取消被误判成失败 | 取消信号全链路透传 | 取消信号透传 + 区分主动取消 |
| 4 · 支线 | 展开后高度错位 | 高度动态计算 | 硬编码高度改为内容自适应 |

<div class="mt-5 text-base opacity-70">

第 1 条深讲 · 第 2 条是过程中发现的独立问题 · 后两条在边界与工程部分呼应

</div>

<!--
四条线，主次分明，不要平均用力。
主线是第一条：从 Profiler 定位到算法复杂度，换掉不可变更新的实现方式，这是今天最值得展开的部分。
第二条是做第一条的过程中发现的独立问题——性能解决了，但用户看到的数据会跳，这是另一类问题。
第三、第四条是工程细节：取消为什么会被误判成失败、硬编码高度为什么会在几个月后以「莫名错位」回来。这两条各一句话带过，后面在边界页再呼应。
先讲主线。
-->

---
layout: section
---

# 第二段：四个核心机制

<!--
进入重头戏。停一秒再翻，给听众一个信号——接下来是今天最密集的部分。
四个机制分别解决四个不同的问题：路径、顺序、位置、维度。
跟不上没关系，课后看备注；先从路径开始。
-->

---
layout: two-cols
layoutClass: gap-10
---

# 机制一：路径复制

```text
原树：            变更后：
    A                 A'
   / \               / \
  B   C             B'  C
 /                 /
D                 D'
                    \
                     E
```

<div class="mt-4 text-sm">

- 先有一张索引表：**任意节点 O(1) 定位**
- 沿父链一路往上：**标出哪些节点脏了**
- 单次遍历：**脏的重建，没脏的沿用原对象**

</div>

::right::

<div class="mt-8">

| 方案 | 复杂度 | 代价 |
|------|--------|------|
| 不可变工具库 | O(n×m) | 代理拦截 + 全树冻结 |
| 整树深拷贝 | O(N) | 内存与 GC 抖动 |
| **路径复制** | **O(深度×m)** | 实测 1–2ms |

</div>

<div class="mt-6 text-lg font-bold text-blue-700">

改一页书，不重印整本

</div>

<div class="mt-3 text-sm opacity-70">

成立前提：O(1) 定位 + 树深只有 4–5 层

</div>

<!--
今天的主故事，多花两分钟。
先讲图：批量插入一批节点时，只重建从根到变更点的那条路径，旁边那棵子树 C 完全不动，继续保持同一个对象引用。这就是结构共享——改一页书，不重印整本。
核心洞察是一句话：**不可变更新的成本大头不在克隆，在查找**。原来的做法每次变更都要从头找父节点，一批变更乘以一次查找，就变成了 O(n×m)。
复杂度说准：是 O(脏路径深度 × 变更数量)，不是 O(1)。之所以能做到，靠两个前提——索引表让任意节点 O(1) 定位，树深只有四到五层所以路径极短。这两个前提任何一个不成立，都要重新评估。
点一下三个经典范式：结构共享、批量变更、脏标记，说明它站在成熟范式上，不是发明新轮子。
讲完停一下让大家消化。
-->

---

# 机制二：有序合并

<div class="mt-4 grid grid-cols-4 gap-3 text-sm">

<div class="step"><div class="step-title">现象</div>快速滚动时<br/>列表往下跳</div>
<div class="step"><div class="step-title">归因</div>响应顺序<br/>≠ 请求顺序</div>
<div class="step"><div class="step-title">方案</div>网络全并发<br/>写入按序</div>
<div class="step"><div class="step-title">验证</div>耗时不变<br/>抖动消失</div>

</div>

<div class="mt-5 grid grid-cols-3 gap-3 text-sm">

<div class="p-3 bg-slate-50 rounded">

<span class="badge bg-slate-200 text-slate-700">串行</span><br/>
<span class="kpi">600ms</span><br/>
稳，但慢

</div>

<div class="p-3 bg-slate-50 rounded">

<span class="badge bg-slate-200 text-slate-700">无序并发</span><br/>
<span class="kpi">220ms</span><br/>
快，但跳

</div>

<div class="p-3 bg-blue-50 rounded border-2 border-blue-400">

<span class="badge bg-blue-600 text-white">有序并发</span><br/>
<span class="kpi">220ms</span><br/>
<span class="hl">又快又稳</span>

</div>

</div>

```text
t=0    三个请求同一时刻并发发出
t=150  第二个先回 → 队头没到 → 先存着
t=220  第一个到达 → 三个按顺序一次性写入 → 一次界面更新
```

<!--
按「现象→归因→方案→验证」四步讲。
现象是快速滚动时列表往下跳——数据是对的，但出现的顺序乱了。归因是响应顺序不等于请求顺序：先发的请求不一定先回。
方案是本场最值得记住的一句：**把快放在网络层，把序放在写入层**。请求全部并发发出，谁先回都行；响应回来先不写状态，只把「要合并什么」存起来；等队头那个到了，再按发出顺序一次性写入。
看三种方案对比：串行要 600 毫秒，稳但慢；无序并发 220 毫秒，快但跳；有序并发也是 220 毫秒，又快又稳。关键是总耗时等于最慢的那个请求，没有为了顺序牺牲速度。
这里问一句「队头那个请求一直不回怎么办？」——坦诚承认确实有队头阻塞，但只影响何时揭示数据、不影响总耗时；同时窗口只有三个，最长等待就是队头剩余的一次往返，实际影响很小。类比 HTTP/2 多路复用。
上面四步从左到右指一遍，再落到下面的方案对比和时序图。这套协议还有个更隐蔽的设计——位置。
-->

---
layout: two-cols
layoutClass: gap-10
---

# 机制三：方向与位置

<v-clicks>

<div class="grid grid-cols-1 gap-3 text-base">

<div class="p-3 border-l-4 border-blue-500 bg-blue-50">

**方向**：下一批数据从哪取
像书签，告诉我们读到哪一行

</div>

<div class="p-3 border-l-4 border-emerald-500 bg-emerald-50">

**位置**：当前停在哪一个节点
像坐标，用来判断「我在不在要折叠的这棵树里」

</div>

<div class="p-3 border-l-4 border-amber-500 bg-amber-50">

**两个动作**：进门 / 向前走
进入一层取孩子，或跳过当前去找下一个兄弟

</div>

</div>

</v-clicks>

::right::

<div class="mt-16 text-xl">

> 方向用于请求，位置用于判断。

</div>

<div class="mt-8 text-sm opacity-70">

只有方向没有位置：折叠时永远判断不出加载位置已被折叠掉，加载会卡住或重复

</div>

<!--
这页最容易讲混，慢一点。
先把两个概念分开：方向回答「下一批数据从哪取」，像书签告诉我们读到哪一行；位置回答「我现在停在哪一个节点」，像坐标，用来判断「我是不是在被折叠掉的那棵子树里」。
再讲两个动作：进门，是进入一层去取它的孩子；向前走，是跳过当前节点去找它的下一个兄弟。一个往深处走，一个往旁边走。
为什么两个都要有？因为折叠时要判断加载位置是不是已经被折进去了——这只有「位置」能回答，方向回答不了。只有方向没有位置，判断结果会一直为假，表现为加载卡住或者重复请求。
讲完问一句「方向和位置的区别清楚吗」再翻。
-->

---

# 机制四：折叠 = 降维

```mermaid
graph LR
  A["A"] --> A1["A1"]
  A1 --> A1a["A1a"]
  A --> A2["A2"]
  A2 --> B["B"]
  B --> C["C"]
```

<v-clicks>

<div class="mt-3 text-base">

折叠不是隐藏节点，是**把二维遍历压成一维**：
深度轴消失，广度轴继续。

</div>

<div class="mt-3 text-base">

靠后端下发的**兄弟指针**直接定位 →
**O(1) 跳过整棵子树**

</div>

</v-clicks>

<div class="mt-5 text-sm opacity-70">

同构：B+ 树叶子链 · 浏览器合成层 · 语法树跳过 · 地图瓦片层级

</div>

<!--
这是全项目最有辨识度的思考，值得展开。
换个说法：折叠不是把节点藏起来，是把二维遍历压成一维。深度轴消失，广度轴继续——被折叠的子树变成一个不透明的黑盒，遍历时整体跳过，而不是一层一层走进去再判断要不要显示。
为什么能 O(1) 跳过？因为后端在内存树里给每个节点带了兄弟指针，前端可以直接拿到「下一个兄弟在哪」。这一点很重要：兄弟指针是一等公民，如果靠前端自己算，「跳跃 O(1)」就是空话。
列几个同构领域，说明这不是孤立的技巧：B+ 树的叶子链表、浏览器的合成层、语法树的整段跳过、地图瓦片按层级加载——都是在说「把不需要展开的部分当成一个整体」。
补一个易踩边界：折叠最后一个顶层节点时，要同时关掉「还有更多」的标记，否则表尾的占位行会反复触发加载。这段点到为止。
-->

---

# 渲染链路：从数据到 DOM

<div class="mt-4 grid grid-cols-5 gap-2 text-xs text-center">

<div class="step"><div class="step-title">01 展开</div>先画展开态<br/>不阻塞</div>
<div class="step"><div class="step-title">02 请求</div>发请求<br/>不 await</div>
<div class="step"><div class="step-title">03 合并</div>按序写入<br/>状态</div>
<div class="step"><div class="step-title">04 占位</div>注入占位行<br/>虚拟列表挂载</div>
<div class="step"><div class="step-title">05 再取</div>占位行触发<br/>下一轮</div>

</div>

<div class="mt-5 text-base">

占位行既是 <span class="hl">UI</span>，又是 <span class="hl">探测器</span> —— 它一挂载，就代表「这里的数据该取了」

</div>

<div class="mt-5 grid grid-cols-2 gap-4 text-sm">

<div class="p-3 bg-blue-50 rounded">

**path-copy 负责制造引用差异**
变过的节点换对象，没变的保持同一个引用

</div>

<div class="p-3 bg-emerald-50 rounded">

**memo 负责翻译差异**
引用变了就重算这一行，没变就整个跳过

</div>

</div>

<!--
先沿一条链走一遍：用户点展开箭头 → 先把展开态画出来不阻塞用户 → 发请求 → 回来按序合并 → 注入占位行 → 虚拟列表挂载 → 占位行又触发下一轮加载。
这条链说明占位行既是 UI 又是探测器，是循环的起点和终点。这是整套按需加载最巧的地方：不需要额外的监听逻辑，用「行被挂载」这个现成的事件当触发器。
再说引用变化：先纠正一个直觉——行不是自己去订阅数据变化的，它是被动接到一个新的数据对象。path-copy 制造引用差异，memo 把差异翻译成渲染决策。分工就这十个字：造差异、翻译差异。
memo 要成立有四个条件：行对象引用稳定、其他属性稳定、单元格层也能跳过、行标识用稳定 ID。任何一个不稳，优化都会被抵消。
从算法转到 React 落地，节奏放松一点。
-->

---
layout: two-cols
layoutClass: gap-10
---

# 合并会不会整表重渲染

| 层面 | 会不会 | 发生什么 |
|------|--------|----------|
| 数据层 | 否 | 只重建变更路径 |
| 表格层 | 是，一次 | 新数据进来，展平避不掉 |
| 行 DOM 层 | 否 | 只挂载视口 ~30 行 |

::right::

<div class="mt-12 text-lg">

> 表格渲染一次，行级按需更新，DOM 只改脏路径上的可见行。

</div>

<div class="mt-8 text-sm opacity-70">

展平是 O(n) 的，这笔开销省不掉；路径复制省的是克隆和行级比对，不是展平

</div>

<div class="mt-4 text-sm opacity-70">

memo 不是白给的：回调要稳、行标识要稳

</div>

<!--
先问后答：「大家猜，合并一批数据会不会让整张表重渲染？」——让大家猜完再拆三层答案。
三层拆开说：数据层不全量，只重建变更路径；表格层会渲染一次，因为新的数据根节点必须交出去，组件才知道数据变了，而且虚拟列表要重算高度，展平一次 O(n) 避不掉；行 DOM 层不全量，只挂载视口的三十行，引用没变的会被跳过。
准确说法是「表格渲染一次，行级按需更新，DOM 只改脏路径上的可见行」。只说会或不会都不够准确，拆开说既有层次又有边界感。
这里要主动划清：路径复制省的是克隆和行级比对，没有消灭展平。如果把这说成「整表只处理脏路径」，被问到展平就穿帮了。
改进方向是让每行独立订阅、父表格完全不渲染，但现在不做——那要自己维护渲染层，和复用 AntD 生态的取舍冲突。
-->

---

# 性能账本

| 指标 | 优化前 | 优化后 | 测量方式 |
|------|--------|--------|---------|
| 批量插入 100 节点 | O(n×m) | **1–2ms** | 合并函数前后打点 |
| 并发子级加载 | ~600ms 串行 | **~220ms = max** | 同批并发派发 |
| 视口 DOM | 全量 | **~30** | 虚拟列表挂载数 |
| 一批响应更新 | 3 次 | **1 次** | 批量合并写入 |

<div class="mt-5 grid grid-cols-3 gap-3 text-center text-sm">

<div class="p-3 bg-blue-50 rounded"><div class="kpi">1–2ms</div>合并</div>
<div class="p-3 bg-blue-50 rounded"><div class="kpi">220ms</div>总耗时</div>
<div class="p-3 bg-blue-50 rounded"><div class="kpi">~30</div>挂载行</div>

</div>

<div class="mt-4 text-sm opacity-70">

边界：索引表末尾重建 1–2ms 仍在 · 全展开 10–20ms 未处理 · 未做低端机验证

</div>

<!--
这四个数字是全场的证据落点，数字要敢说。
1–2 毫秒是合并函数前后的打点，是同步耗时，不是线上统计——主动说清测量方式，比含糊地说「很快」可信得多。220 毫秒是并发加载的总耗时，等于最慢的那个请求，不是三个请求相加。三十是视口里实际挂载的行数。一次是一批响应被合并成一次界面更新。
主动说出没验证的部分：索引表末尾重建还有一到两毫秒、全量展开还有十到二十毫秒没处理、没在低端机上验证过。把边界说出来，说明我们知道系统的极限在哪，听众反而更放心。
说完留一秒让数字沉淀。
-->

---

# 文档工程：spec 与设计互补

<div class="mt-2 text-lg opacity-60">一套文档约定，让契约不漂移、实现可追溯</div>

<v-clicks>

<div class="mt-6 grid grid-cols-2 gap-4">

<div class="p-4 bg-blue-50 rounded-lg border-l-4 border-blue-500">

<div class="text-lg font-bold text-blue-800">spec 定义契约</div>
<div class="text-sm mt-2">必须满足什么 · 性能预算 · GIVEN/WHEN/THEN 场景<br/>CI 校验的唯一来源</div>

</div>

<div class="p-4 bg-emerald-50 rounded-lg border-l-4 border-emerald-500">

<div class="text-lg font-bold text-emerald-800">设计文档解释实现</div>
<div class="text-sm mt-2">如何满足 · 为什么这样取舍<br/>算法推导与时序</div>

</div>

</div>

</v-clicks>

<div class="mt-6 grid grid-cols-2 gap-4 text-sm">

<div class="p-3 bg-slate-50 rounded">

**单源约束**
spec 正文只写一处；索引文件 ≤ 30 行（CI 校验）；DESIGN / FLOW / readme 不放契约语句

</div>

<div class="p-3 bg-slate-50 rounded">

**失败回归归档**
历史失败用例单独入库，与 spec 互补，避免同类问题复发

</div>

</div>

<!--
按 SPEC-INDEX 的原文讲：spec 定义「必须满足什么」，设计文档解释「如何实现 + 为什么这样实现」，二者互补不可替代。
先讲左右两栏的分工：spec 是 CI 校验的唯一来源，放 GIVEN/WHEN/THEN 场景和性能预算；DESIGN 和 INTERACTION-FLOW 放算法推导、方案对比、时序图。
再讲单源约束：spec 正文只能写在一处，索引文件不超过三十行且由 CI 校验，三个设计文档都不放契约语句——目的是避免同一句话在多处漂移。
最后讲失败归档：历史失败用例单独入库，和新 spec 互补。
可以问一句「你们现在的规范是单源，还是多份拷贝？」——贴合听众自己的实践，容易引发讨论。
每条要点出现后稍作停顿再讲下一条。
-->

---

# 已知边界与后续

<v-clicks>

- **索引表末尾重建**：O(n)，实测 1–2ms；增量维护收益不抵风险
- **队头等待**：只影响揭示时机，不影响总耗时，窗口 = 3 下影响可忽略
- **expandAll / collapseAll**：万级浅克隆 10–20ms，暂不改动
- **十万级**：再考虑扁平化 + Web Worker，当前规模收益不足

</v-clicks>

<div class="mt-6 text-lg">

> 知道系统极限在哪，比宣称它完美更让人放心。

</div>

<!--
按设计文档的性能权衡和后续方向讲，四条都能在文档里找到原话。
索引表末尾重建是 O(n)、实测一到两毫秒，改成增量维护的复杂度和风险不划算；队头等待只影响数据什么时候揭示，不影响总耗时，窗口等于三时影响可忽略；全量展开折叠的万级浅克隆是十到二十毫秒，牵扯面过大暂不改动。
第四条是文档明确的后续方向：如果未来到十万级，优先考虑扁平化，其次 Web Worker；当前万级规模下各项耗时都在可接受范围。
主动说边界不是自曝短板，而是说明我们知道系统的极限和下一步在哪。
每条要点出现后稍作停顿再讲下一条。用四句话收束全场。
-->

---
layout: default
---

<div class="mt-16 flex flex-col items-center">

<div class="text-4xl font-bold mb-8">四个判断</div>

<div class="text-left text-xl leading-loose">

<div><span class="inline-block w-14 text-blue-600 font-bold">一</span>先证明瓶颈在 JS，再决定投在哪</div>
<div><span class="inline-block w-14 text-blue-600 font-bold">二</span>成本大头不在克隆，在查找</div>
<div><span class="inline-block w-14 text-blue-600 font-bold">三</span>网络全并发、写入按序：两个约束放不同层</div>
<div><span class="inline-block w-14 text-blue-600 font-bold">四</span>折叠不是隐藏，是把子树降维跳过</div>

</div>

<div class="mt-8 text-base opacity-70">

落点：驱动渲染的进状态层，其余留闭包；零拷贝消费节点引用。

</div>

</div>

<!--
用四句话收束全场，每句都对应前面的一个核心决定，不引入新信息。
四句分别是：先证明瓶颈再决定投入；成本大头不在克隆在查找；快和序放在不同层；折叠不是隐藏，是把子树降维跳过。
节奏：一句一停地念，每念一句停顿一下，让听众有机会对号入座；如果时间够，可以问哪一句最想展开。
如果大家对实现细节感兴趣，准备最充分的一条是路径复制的引用稳定性怎么一路保证到行级——这条链路从数据层到 DOM 是完整的。
-->

---
layout: end
---

# 谢谢

<!--
正常收尾，停在这里即可。
全部分享落在前面四个判断上：先证明瓶颈在 JS 再决定投入；成本大头在查找；快和序放在不同层；折叠是把子树降维跳过。
-->
