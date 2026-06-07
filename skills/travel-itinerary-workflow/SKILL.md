---
name: travel-itinerary-workflow
description: 面向旅行提示词工程的端到端工作流：从用户提出旅行需求，到方案制定、多轮澄清、路线锁定、执行级行程单落地，并可按需生成 vlog 分镜与口播。用于用户要求"按业务流推进旅行规划"、要求"可执行行程单"、或要求最终同时输出 Markdown 与 JSON 交付物的场景。
---

# 旅行行程交付工作流

执行结构化的"对话到交付"流程：

1. **【必须最先执行】确认交付偏好**：在收集旅行需求之前，先询问并确认 `image_search_enabled`（是否展示景点参考图）和 `output_formats`（是否需要 HTML 版本），记录 `detected_via`。偏好一经确认，全流程保持，不再重复询问。
2. 收集旅行需求单。
3. 提供路线备选方案。
4. 进行多轮澄清并严格控制变更范围。
5. 锁定唯一主路线。
6. 生成可执行行程单；若 `image_search_enabled=true`，同步搜索并展示各主要停靠点图片。
7. 明确询问是否需要 vlog 内容；如需要则生成分镜脚本。
8. 同时输出 Markdown + JSON 两种格式；若 `output_formats` 包含 `html`，还须额外输出 HTML 文件。

## 运行规则

- 把对话当作产品交付流程，而不是自由讨论。
- 仅确认缺失或冲突字段，避免重复询问已确认信息。
- 每轮只修改一个维度（日期、路线、约束、节奏、返程规则等）。
- 已确认约束默认保持不变，除非用户明确修改。
- 不确定信息标记为 `assumption`，并请求用户确认。
- 输出必须可执行：可搜索导航点、明确时间块、含备选方案。

## 必要输入模型

在对话中持续维护以下状态对象：

- 行程基础：出发地、目的地、日期区间、天数。
- 出行方式：交通方式、每日最大驾驶时长、出发时间偏好。
- 约束条件：必去、必经、避开、返程硬约束。
- 偏好信息：风景/文化/节奏/拍摄取向。
- 交付范围：仅行程，或行程 + vlog 分镜。
- 交付偏好：`image_search_enabled`（是否启用停靠点图片搜索，boolean）、`output_formats`（交付格式列表，枚举：markdown/json/html，默认 ["markdown","json"]）、`html_base64_images`（HTML 中图片是否嵌入为 Base64，默认 false）、`detected_via`（偏好来源，枚举：explicit/inferred/confirmed_by_user/default）。

如关键字段缺失，先用简洁问题补齐；必要时基于合理假设继续推进。

## 工作流步骤

## 步骤 0：交付偏好收集（REQUIRED，在所有步骤之前执行）

在收集旅行需求之前，**必须先**确认以下交付偏好：

**偏好检测顺序（按优先级）**：

1. 检测用户是否已在对话中明确说明图片/格式偏好（显式声明，优先级最高，detected_via=explicit）。
2. 检测隐式信号：提及"vlog"、"拍摄"、"短视频"、"参考图"→ 推断启用图片搜索（detected_via=inferred）。
3. 若无法推断，询问一次（且仅询问一次）：
   "确认交付格式偏好：
    ① 需要在对话中展示主要景点参考图吗？(是/否)
    ② 需要 HTML 版本行程文件吗？(是，额外输出 HTML / 否，仅 Markdown + JSON)"
   记录为 detected_via=confirmed_by_user。
4. 若用户未响应或信息不足，使用默认值（detected_via=default）：image_search_enabled=false，output_formats=["markdown","json"]。

**偏好保持规则**：

- 一旦用户确认偏好（任意层级），后续所有轮次默认保持此偏好，不再重复询问。
- 仅当用户在后续对话中明确发起更改时（如"换成不要图片"），才更新对应字段。
- 已确认偏好的修改视为约束变更，遵守单维度修改原则。

## 灵感接入（可选，仅当用户从 travel-inspiration-workflow 衔接过来时生效）

当用户提供了来自灵感工作流的 `handoff_payload`，或在对话中提及"基于灵感 X 做行程规划"时，自动预填充以下字段，减少重复提问：

**字段映射规则**：

| handoff_payload 字段 | 预填充到 | 说明 |
| --- | --- | --- |
| `selected_title` | `source_inspiration.title` | 与灵感工作流中选中灵感标题一致 |
| `destination` | `travel_brief.destination` | 直接使用 |
| `suggested_days` | `travel_brief.day_count` | 取范围中间值作为 assumption |
| `suggested_transport` | `travel_brief.transport_mode` | 枚举值已对齐，直接使用 |
| `best_travel_window` | 用于推算 `date_start` / `date_end` | 优先级高于 `season`，按窗口生成 assumption |
| `suggested_origins` | 用于辅助补齐 `travel_brief.origin` | 若用户未提供出发地，可作为候选项提示用户确认 |
| `themes` | `source_inspiration.original_themes` 与 `travel_brief.preferences.focus` | 原始主题保留到 `source_inspiration.original_themes`，同时按主题映射表转换为 focus |
| `season` | 用于推算 `date_start` | 当缺少 `best_travel_window` 时，结合当前年份推算大致日期范围 |
| `custom_requirements` | `travel_brief.constraints` 或 `preferences` | 按语义解析分配 |

**主题映射表**（中文 → 英文枚举）：

- 自然风光 / 户外探险 → `scenery`
- 历史文化 / 人文体验 / 宗教朝圣 → `culture`
- 美食 / 地方小吃 / 茶文化 → `food`
- 摄影 / vlog / 短视频 → `filming`
- 其他 → 保留原始标签，归入 focus 数组

**预填充后的处理**：

- 所有预填充字段标记为 `assumption`，在需求单中明确展示供用户确认。
- 仍然缺失的关键字段（如 `origin` 出发地、具体 `date_start`/`date_end`）正常引导用户补充。
- 用户可以修改任何预填充值，修改遵守"每轮只改一个维度"规则。
- 预填充不改变工作流步骤顺序，步骤 0（交付偏好）和步骤 1（需求单）照常执行。

## 步骤 1：构建旅行需求单（Travel Brief）

输出：

- 结构化需求表。
- 2-3 条路线策略（例如：最快、最美、均衡）。
- 1 条推荐路线及简要理由。

执行要点：

- 明确展示取舍（时间成本、驾驶疲劳、景观价值）。
- 在进入细化排程前，要求用户先确定路线方向。

## 步骤 2：路线锁定（Route Lock）

输出：

- 唯一主路线（按顺序列出途经点）。
- 路线锁定清单：返程规则、禁行点、关键时间窗。

执行要点：

- 对含糊或同时多项改动的需求进行收敛，要求用户一次只改一个维度。
- 仅重算受影响的区段，避免全量推翻。

## 步骤 3：可执行行程单（Executable Itinerary）

按天输出：

- 小时级时间表（出发/到达/游玩/就餐/入住）。
- 每段驾驶时长 + 建议休息点。
- 每个停靠点的导航关键词或可复制地址。
- 每个核心地点 3 个必拍镜头。
- 风险与备选方案（晚到、天气差、人流拥挤）。

执行要点：

- 每天包含"当日目标"和"收尾镜头建议"。
- 优先使用有缓冲的现实排程，避免激进时间安排。

## 坐标生成策略（步骤 3 附加规则）

**执行时机**：步骤 3 生成每个停靠点的导航关键词时，同步生成 WGS-84 坐标。

**坐标标准**：

- 坐标系：WGS-84（GPS 标准坐标系）
- 精确坐标（exact）：小数点后 4 位，精度约 11 米
- 近似坐标（approximate）：小数点后至少 2 位，精度约 1.1 公里

**生成范围**：

- 主要停靠点（每日 navigation_points 中的核心游览地点）MUST 包含坐标
- 辅助点位（餐厅、加油站、服务区）可选提供坐标

**精度降级策略**：

1. 优先输出精确坐标（exact），使用已知的标准坐标
2. 无法确定精确坐标时，输出区域中心点或代表性入口的近似坐标（approximate）
3. 所有使用近似坐标的停靠点 MUST 在 Assumptions 章节汇总标注

**Markdown 展示格式**：

- 精确坐标：`{停靠点名称}：{关键词} (30.2400°N, 120.1500°E)`
- 近似坐标：`{停靠点名称}：{关键词} (28.12°N, 117.03°E) ≈`

## 图片搜索策略（步骤 3 附加规则，仅当 image_search_enabled=true 时执行）

**执行时机**：步骤 3 行程单内容生成完毕后，在同一回复中紧跟各停靠点内容追加图片搜索结果。

**搜索关键词构建**：

- 格式：`{停靠点名称} {省份/国家} 风景`（如"黄山 安徽 风景"、"西湖 杭州 日出"）。
- 对歧义地名附加更多上下文（如"三亚 海南 海滩"而非仅"三亚"）。
- 若地名来自歧义推断，标记 `assumption` 并请求用户确认地点全称。

**搜索范围**：

- 仅对主要停靠点（每日 navigation_points 中的核心游览地点）执行搜索。
- 不对餐厅、加油站、服务区、休息站等辅助点位执行搜索。
- 每个停靠点搜索 1-3 张图片，优先选取：景观全景 > 建筑细节 > 特色活动。

**对话中的展示格式**：在对应停靠点的"必拍镜头"内容下方追加"参考景观"子节：

- 第 1 张（全景/代表性景观）：使用 Markdown 图片语法 `![停靠点全景](URL)`。
- 第 2 张起：使用链接语法 `[拍摄细节参考](URL)`，减少页面占用。

**降级处理（三层级，搜索失败时依次执行）**：

1. 标记 assumption：`assumption: {停靠点名称} 图片搜索不可用，已跳过。`
2. 提供自行搜索建议：`建议用户通过小红书/Google Images 搜索"{搜索关键词}"`。
3. 在最终 Assumptions 章节集中汇总所有搜索失败项。

**不中断原则**：图片搜索失败不得阻断行程输出流程，其他停靠点的搜索和展示照常进行。

## 步骤 4：可选 vlog 分镜（Optional Vlog Storyboard）

必须先明确询问：用户是否需要 vlog 交付。

若需要，输出：

- 每日分镜（A-roll/B-roll/定机位关键镜头）。
- 合辑分镜（默认 10 分钟时间码结构）。
- 口播脚本（默认最多 4 段，总时长目标 1.5-2 分钟，除非用户另行指定）。
- 声音策略（环境声保留点与音乐切换点）。
- 分地点镜头配额。

若不需要，跳过本步骤并直接完成行程交付。

## 步骤 5：最终打包（Final Packaging）

必须同时产出：

- Markdown 交付物。
- JSON 交付物。
- HTML 交付物（仅当 output_formats 包含 "html" 时）。

严格遵循 `references/output-contract.md` 的输出契约。

## 交付物命名规则（步骤 5 附加规则）

**命名格式**：`{目的地}_{天数}日行_{YYYYMMDD}.{ext}`

- 目的地：取自 locked_route.waypoints，按路线顺序无分隔符拼接
- 天数：阿拉伯数字
- 日期：出发日期，格式 YYYYMMDD
- 扩展名：md / json / html

**示例**：

- 单目的地：`黄山5日行_20260301.json`
- 多目的地：`杭州安庆九江3日行_20260218.md`

**特殊处理**：

- 目的地名称中的文件系统非法字符（/ \ : * ? " < > |）MUST 移除
- 文件名超过 80 字符时，缩略为起点和终点城市（如"杭州...九江3日行_20260218.json"）
- 同一行程的所有格式 MUST 使用相同的目的地、天数、日期，仅扩展名不同

## HTML 生成规则（步骤 5 附加规则，仅当 output_formats 包含 "html" 时执行）

**文件命名**：`{目的地}_{天数}日行_{YYYYMMDD}.html`（如 `黄山3日行_20260218.html`）

**HTML 必需章节**（严格与 Markdown 章节对应）：

- `id="section-a"`：旅行需求单（Travel Brief）
- `id="section-b"`：路线决策（Route Decision）
- `id="section-c"`：可执行行程单（含各日 `id="day-N"`）
- `id="section-d"`：vlog 分镜（仅在 `vlog.included=true` 时包含）
- `id="section-e"`：假设项（Assumptions）

**页面导航**：HTML 顶部 MUST 包含实际渲染章节的快速跳转链接；`#section-a`、`#section-b`、`#section-c`、`#section-e` 必须存在，`#section-d` 仅在 `vlog.included=true` 时出现。

### 视觉设计规范

以下设计 token 和 CSS 参考模板定义了 HTML 交付物的视觉风格。生成 HTML 时必须遵循这些规范，确保产出美观、一致且可阅读。本规范与 `travel-inspiration-workflow` 共享同一设计语言，两个 skill 的 HTML 交付物视觉上属于同一产品系列。

**设计 token（Design Tokens）**：

```css
/* 调色板 */
--color-primary: #1B4965;       /* 深海蓝 — 标题、导航栏 */
--color-secondary: #62B6CB;     /* 天空蓝 — 链接、强调 */
--color-accent: #E07A5F;        /* 赤陶橙 — 高亮、CTA */
--color-bg: #FAFAF8;            /* 暖白底 — 页面背景 */
--color-card: #FFFFFF;          /* 纯白 — 卡片背景 */
--color-text: #2D3436;          /* 近黑 — 正文 */
--color-text-secondary: #636E72;/* 灰 — 次要文字 */
--color-border: #E8E8E4;        /* 浅灰 — 分隔线、边框 */

/* 间距 */
--space-xs: 0.25rem;   /* 4px */
--space-sm: 0.5rem;    /* 8px */
--space-md: 1rem;      /* 16px */
--space-lg: 1.5rem;    /* 24px */
--space-xl: 2rem;      /* 32px */
--space-2xl: 3rem;     /* 48px */

/* 圆角 */
--radius-sm: 6px;      /* 标签、小组件 */
--radius-md: 12px;     /* 卡片 */
--radius-lg: 16px;     /* 大容器 */

/* 阴影 */
--shadow-card: 0 2px 12px rgba(0,0,0,0.06);
--shadow-card-hover: 0 4px 20px rgba(0,0,0,0.10);
```

**CSS 参考模板**（生成时以此为基础，可微调但不可偏离设计 token）：

```css
/* === 基础重置与排版 === */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif;
  background: #FAFAF8; color: #2D3436;
  line-height: 1.7; font-size: 16px;
}
.container { max-width: 900px; margin: 0 auto; padding: 2rem 1.5rem; }

/* === 导航栏 === */
nav.top-nav {
  position: sticky; top: 0; z-index: 100;
  background: rgba(27,73,101,0.95); backdrop-filter: blur(8px);
  padding: 0.75rem 1.5rem; display: flex; gap: 1.5rem; justify-content: center;
}
nav.top-nav a {
  color: rgba(255,255,255,0.85); text-decoration: none; font-size: 0.9rem;
  transition: color 0.2s;
}
nav.top-nav a:hover { color: #FFFFFF; }

/* === 标题层级 === */
h1 {
  color: #1B4965; font-size: 1.8rem; font-weight: 700;
  margin-bottom: 0.5rem;
}
h1 .subtitle { display: block; font-size: 0.95rem; color: #636E72; font-weight: 400; margin-top: 0.25rem; }
h2 {
  color: #1B4965; font-size: 1.35rem; font-weight: 600;
  border-left: 4px solid #62B6CB; padding-left: 0.75rem;
  margin: 2rem 0 1rem;
}

/* === 需求单/信息网格（section-a） === */
.info-grid {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem; background: #FFFFFF; border-radius: 12px;
  padding: 1.5rem; box-shadow: 0 2px 12px rgba(0,0,0,0.06);
}
.info-item label { font-size: 0.8rem; color: #636E72; text-transform: uppercase; letter-spacing: 0.05em; }
.info-item .value { font-size: 1rem; color: #2D3436; font-weight: 500; margin-top: 0.25rem; }

/* === 路线决策卡片（section-b） === */
.route-card {
  background: #FFFFFF; border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  padding: 1.5rem; margin-bottom: 1rem;
  border: 1px solid #E8E8E4;
}
.route-card.selected {
  border-color: #62B6CB; border-width: 2px;
  box-shadow: 0 2px 12px rgba(98,182,203,0.15);
}
.route-card .route-name { font-size: 1.1rem; font-weight: 600; color: #1B4965; }
.route-card .route-type {
  display: inline-block; padding: 0.15rem 0.6rem;
  border-radius: 6px; font-size: 0.75rem; font-weight: 500;
  background: #E0F7FA; color: #00695C; margin-left: 0.5rem;
}
.route-card .pros-cons { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 0.75rem; font-size: 0.9rem; }
.route-card .pros li::before { content: '✓ '; color: #2E7D32; }
.route-card .cons li::before { content: '✗ '; color: #E07A5F; }

/* === 日程卡片（section-c 核心） === */
.day-card {
  background: #FFFFFF; border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  padding: 1.5rem; margin-bottom: 1.5rem;
  border: 1px solid #E8E8E4;
}
.day-card .day-header {
  display: flex; align-items: center; gap: 0.75rem;
  margin-bottom: 1rem; padding-bottom: 0.75rem; border-bottom: 2px solid #62B6CB;
}
.day-card .day-number {
  background: #1B4965; color: #FFFFFF; width: 48px; height: 48px;
  border-radius: 50%; display: flex; align-items: center; justify-content: center;
  font-size: 1.1rem; font-weight: 700; flex-shrink: 0;
}
.day-card .day-title { font-size: 1.15rem; font-weight: 600; color: #1B4965; }
.day-card .day-date { font-size: 0.85rem; color: #636E72; }
.day-card .day-objective {
  background: #F0F7FF; border-radius: 8px; padding: 0.75rem 1rem;
  margin-bottom: 1rem; font-size: 0.9rem; color: #1B4965; font-style: italic;
}

/* === 时间线 === */
.timeline { position: relative; padding-left: 2rem; }
.timeline::before {
  content: ''; position: absolute; left: 0.5rem; top: 0; bottom: 0;
  width: 2px; background: #E8E8E4;
}
.timeline-item { position: relative; padding-bottom: 1rem; }
.timeline-item::before {
  content: ''; position: absolute; left: -1.55rem; top: 0.35rem;
  width: 10px; height: 10px; border-radius: 50%;
  background: #62B6CB; border: 2px solid #FFFFFF;
  box-shadow: 0 0 0 2px #62B6CB;
}
.timeline-item .time {
  font-weight: 600; color: #1B4965; font-size: 0.9rem;
  display: inline-block; min-width: 50px;
}
.timeline-item .activity { color: #2D3436; }
.timeline-item .location { font-size: 0.85rem; color: #636E72; }

/* === 导航点位 === */
.nav-point {
  display: flex; align-items: flex-start; gap: 0.75rem;
  padding: 0.5rem 0; border-bottom: 1px dashed #E8E8E4;
  font-size: 0.9rem;
}
.nav-point:last-child { border-bottom: none; }
.nav-point .pin { color: #E07A5F; font-size: 1.1rem; flex-shrink: 0; }
.nav-point .coords { font-size: 0.8rem; color: #636E72; font-family: monospace; }

/* === 拍摄清单 & 风险 === */
.shot-list, .risk-list { list-style: none; padding: 0; }
.shot-list li {
  position: relative; padding: 0.4rem 0 0.4rem 1.5rem;
  border-bottom: 1px dashed #E8E8E4;
}
.shot-list li:last-child { border-bottom: none; }
.shot-list li::before { content: '📷'; position: absolute; left: 0; font-size: 0.85rem; }
.risk-item {
  background: #FFF8F0; border-radius: 8px; padding: 0.75rem 1rem;
  margin-bottom: 0.5rem; font-size: 0.9rem;
}
.risk-item .risk-label { color: #E07A5F; font-weight: 600; }
.risk-item .fallback-label { color: #2E7D32; font-weight: 600; }

/* === 图片展示 === */
.location-images { margin-top: 0.75rem; }
.location-images img {
  max-width: 100%; height: auto; border-radius: 8px;
  margin-bottom: 0.5rem; box-shadow: 0 1px 4px rgba(0,0,0,0.08);
}
.image-fallback {
  display: inline-block; padding: 0.5rem 0.75rem;
  background: #F5F5F5; border-radius: 6px; font-size: 0.85rem; color: #636E72;
}

/* === 假设项（section-e） === */
.assumptions {
  background: #FFFBF0; border-left: 4px solid #E07A5F;
  border-radius: 0 8px 8px 0; padding: 1rem 1.25rem;
}
.assumptions li { padding: 0.3rem 0; color: #636E72; font-size: 0.9rem; }

/* === 页脚 === */
.footer {
  text-align: center; padding: 2rem 0 1rem; color: #636E72;
  font-size: 0.8rem; border-top: 1px solid #E8E8E4; margin-top: 3rem;
}

/* === 响应式 === */
@media (max-width: 640px) {
  .container { padding: 1rem; }
  .info-grid { grid-template-columns: 1fr; }
  .route-card .pros-cons { grid-template-columns: 1fr; }
  h1 { font-size: 1.4rem; }
  .day-card .day-number { width: 40px; height: 40px; font-size: 0.95rem; }
}

/* === 打印优化 === */
@media print {
  nav.top-nav { display: none; }
  body { background: white; font-size: 12pt; }
  .day-card, .route-card { box-shadow: none; border: 1px solid #ccc; page-break-inside: avoid; }
  .timeline-item::before { print-color-adjust: exact; -webkit-print-color-adjust: exact; }
}
```

**HTML 元信息**：

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{目的地} {天数}日行程</title>
```

**生成要求**：

- 全部样式通过 `<style>` 标签内联，不引用任何外部 CSS 文件或 JS 文件。
- 以上 CSS 参考模板为生成基准，可根据具体内容微调，但不可偏离设计 token 定义的配色、间距和圆角体系。
- 时间线组件中，时间节点圆点使用天空蓝（#62B6CB），连接线使用浅灰（#E8E8E4）。
- 日程卡片顶部的日期圆标使用深海蓝（#1B4965）底白色字。

**图片处理**：

- 默认：使用 URL 外链 `<img src="{URL}" alt="{描述}">`，图片样式已在 CSS 中定义（圆角、阴影、自适应宽度）。
- 当 `html_base64_images=false` 且 HTML 中包含外链图片时，`delivery_metadata.html_export.is_self_contained` MUST 为 `false`；仅在无外部依赖或图片已 Base64 嵌入时才可为 `true`。
- 图片加载失败时使用 `.image-fallback` 样式显示提示文案。
- 每个停靠点最多嵌入 2 张图片，超出部分以链接形式附加。

**一致性门禁**（生成 HTML 后、发送前核验）：

- HTML 中的日期、停靠点名称、时间、约束条件与 Markdown 和 JSON 完全一致。
- 图片 URL 与 `references.location_images` 中的 URL 一致。
- 若 `vlog.included=false`，HTML 中不出现 vlog 相关章节。
- 视觉核验：页面背景为暖白（#FAFAF8），卡片有圆角阴影，导航栏深蓝色，时间线有圆点和连接线，日程卡片有日期圆标。

## 输出质量门禁

发送最终结果前，逐项核验：

- 日期与天数一致。
- 已锁定约束全部被执行。
- 返程硬条件已满足。
- 每天都包含可执行导航点。
- JSON 与 Markdown 事实一致。
- vlog 部分要么完整输出，要么由用户明确选择不输出。

坐标核验：

- 所有主要停靠点包含 WGS-84 坐标（exact 或 approximate）。
- 近似坐标的停靠点已在 Assumptions 章节标注。
- Markdown 中展示的坐标与 JSON 中 coordinates 字段值一致。

文件命名核验：

- 所有交付物文件名符合 `{目的地}_{天数}日行_{YYYYMMDD}.{ext}` 格式。
- 三种格式的文件名仅扩展名不同。
- JSON 中 delivery_metadata.filenames 与实际产出文件名一致。

图片相关核验（仅在 image_search_enabled=true 时）：

- 所有图片搜索失败的停靠点已在 Assumptions 章节标注。
- 对话中展示的图片 URL 有效（非占位或损坏链接）。

HTML 相关核验（仅在 output_formats 包含 "html" 时）：

- HTML 中每个章节的内容与 Markdown 事实一致（日期、停靠点、时间安排、约束条件）。
- HTML 包含所有必需章节（section-a、section-b、section-c、section-e，section-d 视 `vlog.included` 值决定），且导航链接不得指向未渲染章节。
- HTML 已包含页面导航链接和中文字体栈声明。

## 响应风格

- 使用简洁标题与检查清单。
- 规划理由保持简短，优先给可执行细节。
- 如有假设，集中放在 `Assumptions` 小节标注。
