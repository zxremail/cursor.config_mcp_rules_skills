---
name: html-interactive-block-diagram
description: >-
  Use when 用户要画可交互系统框图、工程图纸 hairline 框图、左栏视角+信号类型图例、
  模块卡+正交走线+点击 Inspector、双拓扑切换、图签 titleblock、信号流动画、
  交互框图 explorer、示波器数字系统框架那种可点选图纸；
  或对照飞书 /page/ 妙搭创意 HTML 交互框图；或要独立 HTML / 妙搭 html 页而不是静态 SVG。
  不要用：分层卡片墙、辐射功能全景、Mermaid flowchart、md2html sidecar、
  贴顶时序、REA architecture.html、把框图做成不可点的内联 SVG。
---

# 可交互系统框图（工程图纸 explorer）

浅色工程图纸：hairline、点阵底、图签。左栏管视角与信号过滤，中间 SVG 画布可缩放平移，点击模块弹出右侧 Inspector。业务条文只进数据层，不要写进本 Skill：多文件工程放 `data.jsx`；用户明确要求单个 `index.html` 时，集中放在独立 `DATA` 常量区，渲染组件只读该数据。

不确定图种 → `diagram-style-catalog`。
交卷：**独立 HTML**（本地单页或飞书妙搭创意 `app_type=html`）。禁止 Mermaid、禁止 md 内联 SVG 冒充、禁止 `markdown-to-html` sidecar。深色主题滚动条走 `html-dark-scrollbars`。发到妙搭走 `lark-apps`。

对照（**壳与交互**，不要抄示波器模块文案）：

- 飞书创意页：<https://rigolportal.feishu.cn/page/Yo6gm4K0rdW9PSayyRKcGb3bngM>
- 运行时：React 18 + Babel standalone + TweaksPanel；源文件分拆见下

## 何时用 / 不用

| 用 | 不用 |
|---|---|
| 读者要**点模块看详情**、过滤信号、切视角 | 只展示层栈职责 → `fig-dark-layer-cards` / `fig-tinted-layer-cards` |
| 模块之间有**类型化连线**（数据/控制/时钟/电源） | 功能清单辐射 → `fig-hub-function-map` |
| 两套以上互联拓扑要对比 | 消息时序 → `html-sequence-swimlane` |
| 图纸感：图签、正交走线、未上电走线 | 反编译分层页 → `rea-architecture-html` |
| 要给非工程师扫读 + 给工程师点进去 | 作业交接泳道 → `fig-horizontal-swimlane` |

只换一套模块/连线数据 → 多文件工程改 `data.jsx`，单文件改 `DATA` 常量区，不要新建 Skill。

## 页面壳

```
顶栏：品牌标 + 中英标题 | 页签（交互框图 / 画板总览 / 清单） | 搜索 + 信号流开关
主体（仅框图页）：
  左栏 rail（窄）          舞台 stage
    视角 01–N               拓扑页签 TOPO 1 / 2 + 模块数/连接数
    信号类型开关              SVG 画布（点阵底 + 分区底框 + 图签 + 边 + 模块）
    本拓扑要点                选中时右侧 Inspector（约 360px）
    拓扑对比（可选）           底栏：缩放 − % + 适配全图 | 状态句
    图注
TweaksPanel：浅色图纸 / 深色仪器、强调色、走线标注、信号流默认
```

页签不必三页都做：框图页是核心；**画板总览** = 两套拓扑并排缩小图（不可交互或弱交互）；**清单** = 表格 + 跳回模块。

## 数据模型（多文件 `data.jsx` / 单文件 `DATA`）

拓扑：

```js
{
  id, idx, label, en, tag, dwg, w, h,
  titleblock: { x, y },
  views: [{ id, label, hint, ids: null | ["modId", ...] }],  // ids=null 为全图
  points: ["要点…"],
  regions: [{ x, y, w, h, label, labelX?, labelY? }],
  modules: [/* 见下 */],
  edges: [/* 见下 */],
}
```

模块（图上矩形 + Inspector 共用）：

| 字段 | 规则 |
|------|------|
| `id` | 稳定英文短 id，深链接用 |
| `no` | `M-01` 式编号，画在卡右下 |
| `kind` | `acq` `core` `mem` `clock` `io` `neutral` `chan` `ghost` `power` `mgmt` |
| `title` / `en` | 中文主标题 + 英文副标题（等宽、字距开） |
| `x,y,w,h` | 画布坐标；核心块可 `big: true` |
| `bullets` | 卡内 2～6 条；矮卡用 `note` 一行 |
| `detail` | Inspector「功能说明」段落 |
| `pins` | Inspector「关键接口」，建议 `IN/OUT/CLK/CTRL` 前缀 |

边：

```js
{ id, type, from, to, points: [[x,y], ...], at: [lx,ly], label, sub?, subAt?,
  trunk?: true, both?: true, rotate?: true, anchor?: "start"|"middle" }
```

- `points` 必须正交折线（水平/垂直段），禁止斜线抄近路。
- `type` 只取 `SIGNAL_TYPES` 的 key。
- `trunk`：总线汇聚，加粗、通常无箭头。
- `both`：双向箭头。

视角第一条必须是「全部」`ids: null`。其余视角只列出该切面模块 id，未列入的模块变 `muted`，边只在两端都可见时显示。

## 信号类型（固定语义色）

不要用节点填充色去区分「这是数据线」——颜色在**走线**上。

| key | 中文 | 英文 | 色 | 线型 | 线宽 |
|-----|------|------|----|------|------|
| `data` | 数据 / 高速串行 | DATA | `#0C63C7` | 实线 | 3.2 |
| `ctrl` | 控制 / 状态 | CONTROL | `#647686` | `6 5` 虚线 | 1.9 |
| `clk` | 时钟 | CLOCK | `#6F3FA0` | `9 4 2 4` 点划 | 2.0 |
| `io` | 对外接口 | I/O | `#B85A1B` | 实线 | 2.6 |
| `pwr` | 电源 | POWER | `#0F7A4C` | 实线 | 4.6 |
| `mgmt` | 管理 / 烧录 | MGMT | `#0E7A72` | 实线 | 2.2 |

箭头 `marker` 填充与该类型同色。左栏开关用色条预览：实线用色块高度≈线宽，虚线用 `border-top: 2px dashed`。

## 色板与字体

字体：`--font-sans: "IBM Plex Sans", "Noto Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif`；编号/英文 `--font-mono: "IBM Plex Mono", Consolas, monospace`。

浅色图纸（默认）：

```
--paper #E7EDF2  --surface #F8FAFC  --panel #FFFFFF
--ink #0B2136  --ink-2 #3B5265  --muted #77899A  --faint #A7B5C2
--hair #D6E0E8  --hair-strong #BAC9D6
--grid-dot rgba(120,148,172,0.28)
强调色默认 --accent #0C63C7；备选 #0E7A72 / #8A4B1E / #3B4A5A
```

模块 fill/stroke（浅）：

| kind | fill | stroke |
|------|------|--------|
| acq | `#EDF4FB` | `#2C7BC8` |
| core | `#E2EDFA` | `#0C63C7` |
| mem | `#F3F6F9` | `#8FA6B8` |
| clock | `#F3ECFA` | `#6F3FA0` |
| io | `#FDF3E9` | `#B85A1B` |
| neutral | `#FBFCFD` | `#8B9DAC` |
| chan | `#E4F0FA` | `#3E86C6` |
| ghost | `#F7FAFC` | `#9DB3C6` |
| power | `#EAF7EF` | `#0F7A4C` |
| mgmt | `#E6F4F2` | `#0E7A72` |

分区底框：`--region-fill rgba(140,168,190,0.055)`、`--region-stroke #AFC3D4`、标签 `--region-text #7C93A6`。

深色仪器：纸 `#07111B`，墨 `#E4EEF6`，发丝 `#1F3546`；各 kind 用同色相的暗填充 + 提亮描边（acq `#132B3F`/`#4E9BDF`，core `#17364F`/`#5AA7EA`，clock `#241B37`/`#A57FD2`，io `#2D2117`/`#D98A4E`，pwr `#10291F`/`#42A87B`，mgmt `#102A28`/`#4FC4B8`）。`data-theme="dark"` 时根上 `color-scheme: dark`。

## 模块卡几何

SVG `<g class="module {kind}">`：

1. 圆角矩形 `module-body`：`rx=7`，`core` 用 `rx=9` 且描边 2.2 + 轻投影。
2. 中文标题（core 字重 700）+ 其下英文等宽小字。
3. 有 bullets/note 时画一条 `--hair` 横规线。
4. bullets 左对齐；矮卡只放 `note`。
5. 右下角 `mod-no`（`--faint` 等宽）。

**不要**再加左侧色条贴边（本图种用整卡 fill + stroke，不是胶囊图左条）。hover 加描边；选中描边改 `--accent`。悬停/选中时：相关边 `lit`，无关边/模块 `faded`。

## 图签

画布一角 440×88 矩形，竖切四栏：图号 / 拓扑 T-n / 日期 / 图幅 `w × h`；底行一句「拓扑N · 中文名：tag · 不含器件选型…」。线用发丝色，键名小写灰、值等宽墨色。

## 交互（必须有）

| 操作 | 行为 |
|------|------|
| 滚轮 | 以指针为锚缩放，`k` 夹在 0.28～2.8；`preventDefault`（非 passive） |
| 左键拖 | window 级 pointermove 平移；位移 >4px 视为 pan，松手不触发模块 click |
| 点模块 | 选中 + Inspector + `focus(id, 372)` 把模块移到扣除侧栏后的视口中心 |
| 点空白 | 取消选中（若刚 pan 过则忽略） |
| 信号开关 | 关则该类边 `off` |
| 视角 | 过滤 `ids` |
| 信号流 | 沿 path 跑 `edge-pulse`（快捷键 `F`） |
| 搜索 | 模块 title/en/no/bullets 子串，最多 7 条，Enter 选中 |
| 快捷键 | `Esc` 关 Inspector；`0` 适配全图；`+/-` 缩放；`1`/`2` 切拓扑（有多套时） |

画布用 CSS `transform: translate(x,y) scale(k)` 包住固定 `viewBox` 的 SVG，不要靠改 viewBox 做平移（否则走线 dash / pulse 会抖）。

暴露 `apiRef`：`{ fit, zoomBy, focus, getZoom }`。选中 Inspector 宽度按 **372** 做 inset，避免模块被挡住。

## Inspector

无选中则不渲染。有选中：编号 + kind 中文名、标题/英文、功能说明、关键接口列表、连接关系（可点跳到对端）、「聚焦此模块」。

kind 中文默认：core 汇聚核心、chan 通道 FPGA、acq 信号采集、mem 存储、clock 时钟、io 对外接口、neutral 辅助/面板、ghost 可扩展、power 供电、mgmt 管理域。按领域改字，不要改结构。

## 深链接

`history.replaceState` 写 hash，不要整页刷新：

`#p=diagram&v=topo1&view=acq&m=afe`

| 键 | 含义 |
|----|------|
| `p` | `diagram` / `board` / `cbb`（或你的页 id） |
| `v` | 拓扑 id |
| `view` | 视角 id；`all` 可省略 |
| `m` | 模块 id；非框图页清空 |

清单行点击应 `p=diagram` + 对应 `v`/`m` 并 `focus`。

## 文件组织（妙搭 / 本地）

多文件工程默认拆分：

```
index.html          React + Babel + 字体 + 依次加载脚本
styles.css          主题 token + 壳 + 模块/边/Inspector
data.jsx            SIGNAL_TYPES + TOPOLOGIES + 对比行 + 图注
Diagram.jsx         画布、缩放平移、ModuleNode、边、图签
Inspector.jsx       详情
App.jsx             壳、hash、搜索、快捷键、Tweaks
BoardPage.jsx       可选：并排缩小拓扑（BOARD 总宽约 1760）
XxxPage.jsx         可选：表格清单
```

`index.html` 用 Babel standalone 时脚本顺序：data → Diagram → Inspector → 附加页 → App。模块挂 `window`。

用户明确要求**单文件交付**时，只产出 `index.html`：按 `styles → DATA → components → App → mount` 分区内联；`DATA` 保持纯数据，不把业务模块名散落进组件。资源仍使用远端 URL，禁止 base64 塞入页面。

## 交付前验收（必须）

在真实浏览器中完成，不以“代码已生成”代替：

- 首屏能加载，控制台无 error，资源无 404；执行「适配全图」后图签、分区、模块和主要走线均在视口内。
- 实测滚轮锚点缩放、拖拽平移、点模块打开 Inspector、点空白/`Esc` 关闭；拖拽结束不得误触模块。
- 实测全部视角、信号类型开关、搜索与 Enter 跳转、`0`/`+`/`-`/`F`、多拓扑时 `1`/`2`；关闭的边不显示，切面外模块正确 muted。
- 选中模块后验证聚焦位置未被 Inspector 遮挡；连接关系可跳到对端；hash 刷新后能恢复 `p`/`v`/`view`/`m`。
- 分别检查浅色图纸与深色仪器；在常规与较窄视口各检查一次，无文字裁切、面板重叠、横向溢出或系统默认亮色滚动条。
- 目视核对所有边：只有水平/垂直段，箭头与线型颜色符合 `SIGNAL_TYPES`，标签不压模块；信号流开启后 pulse 沿原路径稳定运动。
- 若实现画板总览或清单页，验证拓扑缩略图、清单筛选及跳回模块；最终至少保留框图全景和 Inspector 打开态两张截图用于交付核对。

## 禁止

- 把业务模块名、示波器链路写进本 Skill 当模板正文。
- 斜线连线、彩虹节点无图例、无图签的「PPT 框图」。
- 用 Mermaid `flowchart` 或 md 内联 SVG 交差（不可点、无 Inspector）。
- 走线颜色与 `SIGNAL_TYPES` 不一致；或用填充色代替线型语义。
- Inspector 只显示标题没有 pins / 连接关系。
- 缩放用 viewBox 平移导致 dasharray 动画错位。
- `/page/` 当 docx：`docs +fetch` 会失败；创意 HTML 用 `lark-apps`。无下载权限时从已打开的应用源 `fetch` 源文件，不要用未带 cookie 的 `Invoke-WebRequest`（会落到护照页）。
