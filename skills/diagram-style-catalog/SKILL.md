---
name: diagram-style-catalog
description: >-
  Use when 用户要画架构图、分层图、流程图、时序图、路线图、胶囊图、
  泳道图、增加泳道图、给 md 加图、分工时间表，或说内化图样式、对照这张图画、这张图做成 skill、
  图的样式目录、不确定该用哪种图、/draw；以及画成了错的那一种、
  新图该新建 skill 还是改旧 skill、可交互框图、工程图纸框图。不是具体画法。
---

# 图样式目录（路由）

先选**视觉语言**，再选**媒介**。本 skill 只做分诊：命中后 **Read 对应 SKILL.md** 再画。
禁止用 Mermaid `flowchart` / `gantt` 硬凑另一种语言。

落点：个人 `~/.cursor/skills/<name>/SKILL.md`（平级，不要 `skills/diagrams/` 子目录）。
`/draw` 的菜单元数据以 `draw` Skill 为准；本目录提供指纹、默认出口、填空大纲。

## 0. 未点名必须出菜单

用户只说「画图 / 架构图 / /draw」、没有 Skill 名、也没有对照截图时：

1. **一次** AskQuestion：Q1 新画/转换/内化（见 `draw`），Q2 媒介。禁止拆成两轮。
2. 固定出口图种忽略 Q2。选定后贴 §5 大纲，**等用户填完再 Read 样式 Skill 并开画**。
3. **未选就画 = 违规**（尤其禁止直接画 Mermaid flowchart）。

已点名或已有对照图：跳过菜单，命中即停。

**生成 / 增补 markdown 且准备画「流程图」：** 图表用 Mermaid。不要 AskQuestion、不要把口头「流程图」当成已点名 `flowchart`。每一张流程类图先 Read `mermaid-flowchart-layout` 的 `references/choose-diagram.md`。如果你觉得泳道图比流程图更合适的话，那么使用泳道图也可以。但是要先判断。

## 1. 选视觉语言

按用户口头 / 截图指纹命中即停。对不上 → 问用户或走 §3 内化，不要猜。

### 新画

| 指纹 | Skill |
|------|--------|
| 左栏 L0–L7 / 硬件；浅色色带 + 双白卡片；关/改/加/留/决策胶囊；平台角标嵌胶囊内 | `layer-action-capsule-diagram` |
| 浅色层底 + 白底分组框 + 饱和色内卡片；层名在左、层间↓、底栏色块图例 | `fig-tinted-layer-cards` |
| Mermaid `flowchart`、多 subgraph、跨层连线、暗色节点 | `mermaid-flowchart-layout` |
| 深色分层关系图：层框+左右列+语义箭头，内联 SVG；分层协作、左列查树右列开卡、同列下落、不要 mermaid | `fig-dark-layer-relations` |
| 深色分层彩色卡片墙（HTML）；`.layer` / `.halbox` / `customfig` | `markdown-to-html` §3 / §7.6 |
| 深色分层彩色卡片墙（本地 md 内联 SVG）；深底色框 + 层间↓ + 底栏色块 | `fig-dark-layer-cards` |
| 深色平台栈：左栏常驻 + 顶栏业务胶囊 + 中间嵌套栈 + 底栏成对硬件 + 右侧横切；星环/座舱式产品平台、深彩色暗色主题 | `fig-dark-platform-stack` |
| 深色分层色带：左栏层名 + 横向彩色色带 + 层内饱和卡 + 右侧竖条横切；中台分层、日志切面/监控 | `fig-dark-layer-bands` |
| 深色落地阶段图：顶栏三阶段胶囊 + 轴点 + 下方嵌套终局栈 + 模块角标一/二/三；架构分步落地、星环三阶段座舱 | `fig-dark-landing-phases` |
| HTML 时序：贴顶彩色角色栏、生命线、橙色 Note；长时序「阶段 0 / 阶段 1」分隔带 | `html-sequence-swimlane` |
| 左栏阶段 × 顶栏季度；里程碑横条、菱形节点 | `task-roadmap-timeline` |
| 中轴虚线 + 上下交错卡片 + 轴上圆点；开机/阶段墙钟时间线；暗色深彩色卡 | `fig-alternating-timeline` |
| 人员泳道、人力胶囊、Git 式分支合入、底栏星星 | `task-assignment-timeline` |
| 左栏角色/模块、横向分道、同列下落、时间从左到右；BPMN 截图式样；生成 md 时跨层作业交接 | `fig-horizontal-swimlane` |
| 顶栏角色、纵向分道、步骤落在列里、同行左右交接、时间从上到下；BPMN 垂直泳道 | `fig-vertical-swimlane` |
| 流程图太长一屏显示不全、两张竖卡并排、左栏底直角折到右栏顶 | `fig-side-by-side-flowcards` |
| 中心六边形 + 周围模块六边形 + 外侧圆角功能卡、FUNCTION LIST、辐射功能全景 | `fig-hub-function-map` |
| 贴顶生命线、消息往返、ioctl/MSI 请求返回、sequenceDiagram | Markdown 源 `sequenceDiagram`；HTML → `html-sequence-swimlane` |
| REA 反编译/逆向架构文档、`architecture.html`、.so/.apk 静态分析分层页（指标卡+层带 SVG+证据链） | `rea-architecture-html` |
| 可交互系统框图：左栏视角+信号图例、模块卡+正交走线、点击 Inspector、图签、双拓扑、工程图纸 hairline；飞书 /page/ 妙搭交互框图 | `html-interactive-block-diagram` |

### 转换（已有图改格式，不是新构图）

| 指纹 | Skill |
|------|--------|
| 已有分层卡片 HTML → `.drawio` | `cards-to-drawio` |
| Mermaid **时序图** → `.drawio` | `mermaid-to-drawio` |

易混：

| 别当成 | 实际 |
|--------|------|
| 「架构图」一律 Mermaid | 先对本表；胶囊 / 深色卡片 / 时间表都不是 flowchart |
| 深色分层关系图 = 深色分层卡片墙 | 关系图有跨层箭头；卡片墙只有层间 ↓ → `fig-dark-layer-cards` |
| 深色分层关系图 = Mermaid flowchart | 交卷是内联 SVG，禁止围栏；仍要 Mermaid → `mermaid-flowchart-layout` |
| 深色分层关系图 = 水平泳道 | 层是归属套盒；泳道是左栏角色 + 时间轴 → `fig-horizontal-swimlane` |
| 胶囊图 = 深色卡片墙 | 胶囊是浅色色带+白卡片；深色卡片墙 HTML → `markdown-to-html` §3；SVG → `fig-dark-layer-cards` |
| 浅色分层彩色卡片墙 = 深色卡片墙 | 浅底白分组彩卡片 → `fig-tinted-layer-cards`；深色 HTML `.layer` → `markdown-to-html` §3；深色内联 SVG → `fig-dark-layer-cards` |
| 深色卡片墙 SVG = HTML sidecar | 点名 SVG / 落本地 md → `fig-dark-layer-cards`；独立 HTML 页 → `markdown-to-html` §3 |
| 深色平台栈 = 深色分层卡片墙 | 平台栈有左栏、顶胶囊、底栏硬件对齐、右侧横切，**没有**层间↓；卡片墙是通栏层框 + ↓ → `fig-dark-layer-cards` |
| 深色分层色带 = 深色分层卡片墙 | 色带把层名放在**左栏色块**，层间无↓，可有右侧竖条 → `fig-dark-layer-bands`；卡片墙层名在框内 + ↓ |
| 深色分层色带 = 深色平台栈 | 色带是通栏一层一条；平台栈是顶胶囊 + 中间嵌套栈 + 底栏硬件对齐 → `fig-dark-platform-stack` |
| 深色落地阶段图 = 深色平台栈 | 有顶栏阶段胶囊和模块角标一/二/三 → `fig-dark-landing-phases`；无阶段、只画终局 → `fig-dark-platform-stack` |
| 深色落地阶段图 = 阶段路线图 | 路线图是左栏阶段×顶栏季度 → `task-roadmap-timeline`；本图是终局栈 + 能力角标 |
| 按层切三期 = 落地阶段 | 内核/硬件是底座必须标一；三期只加固，不新增一层 |
| 浅色中台分层截图 = 必须浅色交卷写进 md | 暗色主题 → `fig-dark-layer-bands`；浅色带+白卡只给飞书侧 |
| 浅米色座舱截图 = 必须浅色交卷写进 md | 知识库默认只交深色平台栈；浅米色只给飞书画板（该 skill 色表） |
| 深色平台栈转飞书 = 贴深底 / 改卡片墙 | 画板用 `fig-dark-platform-stack` 飞书浅米色表，不要回文档找浅色图 → `markdown-to-feishu-doc` |
| 浅色分层彩色卡片墙 = 胶囊图 | 本图无关/改/加/留胶囊、无左栏 L0–L7 |
| roadmap = 人员分工表 | 阶段×时间 → `task-roadmap-timeline`；谁做哪块 → `task-assignment-timeline` |
| 「时间线」= roadmap / gantt | 上下交错卡片 + 中轴圆点 → `fig-alternating-timeline`；阶段×季度排期 → `task-roadmap-timeline` |
| 交错卡片时间线 = Mermaid timeline | 交卷是内联 SVG，禁止 `timeline` / `gantt` 硬凑 |
| 时序 HTML = 分层卡片 | 贴顶角色栏 → `html-sequence-swimlane` |
| 水平泳道 = 贴顶 HTML 时序 | 左栏角色、时间从左到右 → `fig-horizontal-swimlane`；生命线消息 → `html-sequence-swimlane` |
| 垂直泳道 = 贴顶 HTML 时序 | 顶栏角色 + 列内步骤框 → `fig-vertical-swimlane`；生命线消息 → `html-sequence-swimlane` |
| 垂直泳道 = 水平泳道转 90° 但层序仍应用在上 | 垂直图应用在左、硬件在右；下落不再表示下发 |
| 水平泳道 = Mermaid subgraph 分层 | subgraph 是带框竖链，不是左栏格子 → `fig-horizontal-swimlane` |
| 水平泳道 = 人员分工表 | 谁在哪条带做完一件交接 → `fig-horizontal-swimlane`；谁在哪周做哪块 → `task-assignment-timeline` |
| 「分层协作总图」= 职责+时序+GPIO 一张 flowchart | 先定**一个问题**；混装走 `mermaid-flowchart-layout` §3.0，禁止塞进同一张 |
| 用户说「流程图」= 必须 `flowchart` | 生成 md 时过 `choose-diagram.md`；作业交接 → 水平/垂直泳道 SVG，消息往返 → 时序图 |
| 垂直泳道 = `subgraph` 每列一个角色 | 带框竖链不是泳道；列内步骤框走 `fig-vertical-swimlane` |
| 「所有图必须用 Mermaid」= 不能泳道 | 先判断；泳道比流程图更合适也可以用泳道。水平/垂直泳道交卷都是内联 SVG |
| 两张 mermaid 并排 + 夹缝箭头 = 并排竖卡 | 跨图连不了；等高竖卡 + 左底接右顶 → `fig-side-by-side-flowcards` 一张 SVG |
| 并排竖卡 = 垂直泳道 | 竖卡是流程图折列，没有「谁的道」 |
| 辐射功能全景 = 分层卡片墙 | 没有层框、没有层间↓；中心+卫星+外侧卡 → `fig-hub-function-map` |
| 辐射功能全景 = mindmap / flowchart | 不是树、也不是先后顺序；虚线只表示属于 |
| 飞书导出的 SVG = 可编辑辐射图 | 导出常是一张 `<image>` 位图，要重画内联 SVG |
| REA「架构分析」= md2html / 深色卡片墙 / Mermaid | 单文件 `architecture.html` 层带 SVG → `rea-architecture-html`；`.layer` sidecar 仍是 `markdown-to-html` |
| 只说「画个架构图」= REA 分析页 | 无 REA/反编译/产物证据时仍走 §0 菜单 |
| 可交互框图 = 分层卡片墙 / 辐射功能图 | 要能点模块、过滤信号、正交走线+图签 → `html-interactive-block-diagram` |
| 可交互框图 = Mermaid flowchart / md 内联 SVG | 交卷是独立 HTML（或妙搭创意页），禁止围栏硬凑 |
| 可交互框图 = REA architecture.html | 无反编译产物、是工程互联图纸 → `html-interactive-block-diagram` |
| 飞书 /page/ 交互页 = 云文档 docx | `/page/` 是妙搭 HTML，走 `lark-apps` + 本图种，不要 `docs +fetch` |

## 2. 选媒介（交卷）

样式 Skill 规定长什么样；媒介 Skill 负责写到哪。

| 交到 | Skill / 规则 |
|------|----------------|
| 飞书画板（编辑/覆盖） | `lark-whiteboard`；DSL 细节 `lark-whiteboard-cli` |
| 本地 MD → 飞书文档（Mermaid 变画板） | `markdown-to-feishu-doc` |
| 飞书画板保留 Mermaid 颜色 | 规则 `mermaid-to-feishu-whiteboard` |
| 独立 HTML / sidecar | `markdown-to-html` |
| HTML 幻灯片 | `markdown-to-slides` |

**固定出口（不问媒介，用户选了也忽略）：**

| 图种 | 出口 |
|------|------|
| 深色分层卡片（未点名 SVG）/ HTML 时序 / 阶段路线图 / 人员分工表 | `markdown-to-html` sidecar |
| 深色分层卡片墙（用户点名 SVG / 落本地 md） | 目标 `.md` 内联 SVG（`fig-dark-layer-cards`） |
| 深色平台栈 | 目标 `.md` 内联 SVG（`fig-dark-platform-stack`）。转飞书走 `markdown-to-feishu-doc`，画板用该 skill 浅米色表，不要贴深底、不要把浅色图写回 md |
| 深色分层色带 | 目标 `.md` 内联 SVG（`fig-dark-layer-bands`）。转飞书浅带白卡，不要贴深底 |
| 深色分层关系图 | 目标 `.md` 内联 SVG（`fig-dark-layer-relations`） |
| 深色落地阶段图 | 目标 `.md` 内联 SVG（`fig-dark-landing-phases`）。转飞书不要贴深底 |
| 左栏水平泳道 | 目标 `.md` 内联 SVG（`fig-horizontal-swimlane`） |
| 顶栏垂直泳道 | 目标 `.md` 内联 SVG（`fig-vertical-swimlane`） |
| 并排竖卡流程图 | 目标 `.md` 内联 SVG（`fig-side-by-side-flowcards`） |
| 辐射功能全景（中心+卫星六边形） | 目标 `.md` 内联 SVG（`fig-hub-function-map`）；默认深彩色 |
| 上下交错卡片时间线 | 目标 `.md` 内联 SVG（`fig-alternating-timeline`）；默认深彩色。转飞书走 `markdown-to-feishu-doc`，画板用浅彩色 |
| 浅色分层彩色卡片墙 | 飞书画板（`lark-whiteboard`） |
| 分层卡片 → draw.io / 时序 → draw.io | 本地 `.drawio` |
| 内化成 Skill | §3，不构图 |
| REA 架构分析 HTML | 产物旁 `architecture.html`（`rea-architecture-html`）；跳过 /draw 菜单 |
| 可交互系统框图 | 独立 HTML 或妙搭创意 `html`（`html-interactive-block-diagram` + `lark-apps`）；禁止 sidecar / 内联 SVG |

**多出口（才采用 Q2）：** 胶囊图、Mermaid 分层架构（围栏，不是 SVG 关系图）。有样式 Skill 时先样式后媒介，不要只走 whiteboard-cli 默认色板。

## 3. 内化新图（用户要把样子做成 Skill）

1. **查本表**。同一种样子 → 改那份 Skill（补色板/禁止项），不新建。
2. **只换业务内容**（同一胶囊换条文）→ 不建 Skill。
3. **新视觉语言** → 新建 `~/.cursor/skills/<name>/SKILL.md`：
   - 新 Skill 名可用 `fig-` 前缀（如 `fig-c4-container`）。**已有名字不要为整齐而改。**
   - `description` 只写触发指纹与反例症状，不写步骤摘要。
   - 正文：色板、几何、何时用/不用（互指兄弟）、禁止项。业务条文留在文档。
4. **在本表 §1 补一行**，并在新 Skill 的「何时用 / 不用」指回本目录与易混项。
5. 只换媒介（飞书 / HTML / draw.io）→ 不新建样式 Skill，走 §2。

**REQUIRED：** 新建或大改图类 Skill 时用 `create-skill` 的 frontmatter 规则。

## 4. 用户怎么点名

- 聊天框输入 **`/draw`**：在 Skill 列表里搜 `draw` 并选中（`~/.cursor/skills/draw/`）。
- 也可以 `/` 后搜具体 Skill 名，如 `layer-action-capsule-diagram`
- 「按分层行动胶囊图画」「走 `layer-action-capsule-diagram`」
- 「按浅色分层彩色卡片墙画」「走 `fig-tinted-layer-cards`」
- 「按深色分层彩色卡片墙 SVG 画」「走 `fig-dark-layer-cards`」
- 「按深色平台栈画」「走 `fig-dark-platform-stack`」
- 「按深色分层色带画」「走 `fig-dark-layer-bands`」
- 「按深色分层关系图画」「走 `fig-dark-layer-relations`」
- 「按深色落地阶段图画」「走 `fig-dark-landing-phases`」
- 「按水平泳道图画」「走 `fig-horizontal-swimlane`」
- 「按垂直泳道图画」「走 `fig-vertical-swimlane`」
- 「按并排竖卡流程图画」「走 `fig-side-by-side-flowcards`」
- 「按辐射功能全景画」「走 `fig-hub-function-map`」
- 「按上下交错时间线画」「走 `fig-alternating-timeline`」
- 「REA 架构文档 / 反编译输出 architecture.html」「走 `rea-architecture-html`」
- 「按可交互框图 / 工程图纸交互框图画」「走 `html-interactive-block-diagram`」
- 「对照这张图内化成 Skill，先查目录有没有同类」
- 只说「画个架构图」→ 先出一轮菜单 + §5 大纲，不要直接画 Mermaid

## 5. 选定后的填空大纲

把对应块原样贴出，等用户填。有现成文档/截图时可让用户改贴，不要再拆成五轮追问。

**胶囊图**
```
标题：
层（上→下）：
  - 层名：
    左模块：副标题
      - [共|A|R] 关|改|加|留|决策：短句
    右模块：
层间政策：
飞书链接或画板 token：
```

**Mermaid 分层架构**
```
标题：
只回答的问题（职责 | 时序 | 实现细节，三选一）：
subgraph / 层（上→下）：
节点与边：
.md 路径或飞书链接：
```

**深色分层关系图**
```
标题：深色分层关系图：
只回答的问题（职责 | 时序 | 实现细节，三选一）：
层（上→下）：
  - 层名 / 色槽（蓝红紫橙绿）：
      左列名：节点主题（注解）
      右列名：节点主题（注解）
      （无列则：通栏节点…）
边（谁 → 谁 / 标签 / 语义色）：
跨列主通路小图（有则路径）：
.md 路径：
```

**REA 架构分析 HTML**
```
产物路径（.so / .apk / 分析目录）：
证据目录（decompiled/ 等）：
architecture.html 落点（默认产物旁）：
```

**可交互系统框图**
```
标题 / 英文副标题：
拓扑（每套：id / 中文名 / 英文 / 一句话 tag / 图号）：
  - 分区 regions（名 + 大致左右列）：
  - 模块（id / M-xx / kind / 标题 / 英文 / bullets 或 note / pins / detail）：
  - 连线（from→to / 信号类型 data|ctrl|clk|io|pwr|mgmt / 标签）：
视角（全部 + 每切面包含哪些模块 id）：
要不要第二套拓扑对比（对比行：维度 / T1 / T2）：
清单页（要 / 不要；列名）：
落点（本地 HTML 路径 或 妙搭创意页）：
```

**深色分层卡片（HTML sidecar）**
```
标题：
层（上→下）及每层卡片：
.md 路径：
```

**深色分层卡片墙（内联 SVG）**
```
标题：
副标题：
层（上→下，应用在上）：
  - 层名 / 副标题 / 色槽（灰蓝橙紫绿）：
    分组名（可选）：
      - 卡片标题：一行说明
层间↓：
.md 路径：
```

**深色落地阶段图**
```
标题：深色落地阶段图：
第一阶段（底座，角标一）：
第二阶段（才点亮，角标二）：
第三阶段（加固，角标三；嵌在哪块内侧）：
终局栈（左栏 / 嵌套 / 硬件 / 右侧横切）：
禁止标成三期才出现的底座：
.md 路径：
```

**深色分层色带**
```
标题：深色分层色带：
层（上→下，应用在上）：
  - 层名 / 色槽：
      - 卡片标题：一行说明
      （或 分组名：卡…；或 圆柱名…）
右侧横切（跨哪几层 / 贯穿全高）：
.md 路径：
```

**深色平台栈**
```
标题：深色平台栈：
左栏常驻（管理面）：
  芯片（箭头指向栈顶哪一条）：
顶栏胶囊（左→右，对齐底栏硬件）：
中间栈：
  跨列条：
  子系统 A / B（盒内 2～4 张卡）：
  跨列共享：
  通栏（内核）：
底栏硬件 A / B：
右侧横切（观察 | 约束/工具）：
.md 路径：
```

**浅色分层彩色卡片墙**
```
标题：
副标题：
层（上→下，灰→红）：
  - 层名 / 副标题：
    分组名：
      - 卡片标题：一行说明
层间↓：
飞书链接或画板 token：
```

**左栏水平泳道**
```
标题：
左栏层/角色（上→下：应用在上、硬件在下；层名不是文件名）：
步骤（谁 / 主题 / （注释） / 第几列；文件名只在节点）：
跨层同列边、同道水平边：
排线：每条边独占竖轨 x；默认一个拐角（倒 L）；禁止先竖到框底再横滑凑侧入
一源三出 / 往返：源放中列，禁止贴顶对穿
轨名：竖轨≥2 则最长竖段写 左轨·/中轨·/右轨·短名；各轨不同色（蓝/青/玫/金）
旁路边标只写动作，不要写夹缝/侧入
左栏色条：写归属（蓝是业务 / 橙是同一用户态库）；整句亮色，不要文件拼盘
图前读法：几何 / 轨名 / 色条 / 线型各一段
.md 路径：
```

**顶栏垂直泳道**
```
标题：
顶栏层/角色（左→右：应用在左、硬件在右；层名不是文件名）：
步骤（谁 / 主题 / （注释） / 第几行；文件名只在节点）：
跨层同行边、同道竖直边：
排线：每条边独占横轨 y；默认一个拐角；禁止贴框滑行凑侧入
一源三出 / 往返：源放中行，禁止贴边对穿
轨名：横轨≥2 则最长横段写 上轨·/中轨·/下轨·短名；各轨不同色
顶栏色条：写归属；整句亮色
图前读法：几何 / 轨名 / 色条 / 线型各一段
.md 路径：
```

**并排竖卡流程图**
```
标题：
左卡（先发生，上→下）：
右卡（后发生，上→下）：
跨卡：左最后一框右边 → 直角折线 → 右第一框左边
.md 路径：
```

**辐射功能全景**
```
标题（胶囊，短）：
中心：
  主名 / 副标题两行内
卫星（8～12 个）：
  - 模块名 / 副标题 / 色槽（蓝橙紫）：
      - 卡片：短标签
.md 路径：
```

**HTML 贴顶角色时序**
```
角色（左→右）：
阶段带（长图必填，段首 Note）：
  - 阶段 N：一句因果（覆盖哪些角色）
消息（谁 → 谁：内容）：
.md 路径：
```

**上下交错卡片时间线**
```
标题（实际含义，无「时间线图」）：
节点（左→右）：
  - 墙钟区间 / 阶段名 / 时长 / 两行说明
等距主图：是
比例条：时长不均则是；终点时刻（若有）：
.md 路径：
浅色对照：仅用户点名时另画
```

**项目阶段路线图**
```
时间轴 ticks：
阶段泳道与卡片：
里程碑：
输出路径：
```

**人员分工时间表**
```
顶栏阶段：
人员：
任务胶囊（谁 / 何时 / 分支）：
输出路径：
```

**分层卡片 → draw.io**
```
源 HTML 或 sidecar 路径：
输出 .drawio 路径：
```

**Mermaid 时序 → draw.io**
```
Mermaid sequence 源（文件或代码块）：
输出 .drawio 路径：
```

**内化成 Skill**
```
对照图（截图或链接）：
更像现有哪一种 / 要新建 fig-…：
```
