# 输出契约（Output Contract）

最终交付请严格遵循以下约定。

## 1）Markdown 输出模板

```markdown
# 旅行灵感推荐

## A. 用户偏好（User Preference）
- 地区（Region）：
- 兴趣主题（Themes）：
- 出行季节（Season）：
- 旅行时长（Duration）：
- 自定义需求（Custom Requirements）：

## B. 灵感推荐列表（Inspiration List）

### 灵感 1: {title}
- 短描述：{inspirationDescription}
- 详细介绍：{detailedDescription}（150-200字）
- 主题标签：{themes}
- 体验亮点：
  - {highlight_1}
  - {highlight_2}
  - {highlight_3}
- 行程规划参考：
  - 建议天数：{planning_hints.suggested_days}
  - 建议交通：{planning_hints.suggested_transport}
  - 最佳出行时段：{planning_hints.best_travel_window}
  - 建议出发城市：{planning_hints.suggested_origins}
- 推荐评分：
  - 总分：{score.total}/100
  - 偏好匹配度：{score.preference_match}/100
  - 内容质量：{score.content_quality}/100
  - 独特性：{score.uniqueness}/100

### 灵感 2: {title}
...

### 灵感 3: {title}
...

## C. 假设项（Assumptions）

- {assumption_1}
- {assumption_2}

## D. 下一步（可选，仅用户选择灵感转行程规划时输出）

- 选中灵感：{selected_title}
- 目的地：{destination}
- 建议天数：{suggested_days}
- 建议交通：{suggested_transport}
- 最佳出行时段：{best_travel_window}
- 建议出发城市：{suggested_origins}
- 主题标签：{themes}
- 💡 可直接使用 `$travel-itinerary-workflow` 开始行程规划，以上信息将自动带入。
```

## 2）JSON 字段规范

```json
{
  "delivery_preferences": {
    "output_formats": ["markdown", "json"],
    "detected_via": "explicit|inferred|confirmed_by_user|default"
  },
  "user_preference": {
    "region": "string, required",
    "themes": ["string[], required"],
    "season": "string, required",
    "duration": "string, required",
    "custom_requirements": "string, optional"
  },
  "inspirations": [
    {
      "title": "string, required - 带 Emoji 的标题",
      "inspiration_description": "string, required - 短描述",
      "detailed_description": "string, required - 详细介绍(150-200字)",
      "themes": ["string[], required - 主题标签数组"],
      "highlights": ["string[], required - 体验亮点, min 3 items"],
      "planning_hints": {
        "suggested_days": "string, required - 建议天数范围，如 '3-5天'",
        "suggested_transport": "string, required - 建议交通方式，枚举：self-drive|train|flight|mixed",
        "best_travel_window": "string, required - 最佳出行时段，如 '3月-5月' 或 '10月中下旬'",
        "suggested_origins": ["string[], required - 建议出发城市列表，如 ['昆明', '大理']；无法可靠判断时为空数组并写入 assumptions"]
      },
      "score": {
        "total": "number, required - 总分 0-100",
        "preference_match": "number, required - 偏好匹配度 0-100, weight 50%",
        "content_quality": "number, required - 内容质量 0-100, weight 30%",
        "uniqueness": "number, required - 独特性 0-100, weight 20%"
      }
    }
  ],
  "handoff_payload": {
    "selected_inspiration_index": "number, optional - 用户选中的灵感序号（从 0 开始）",
    "selected_title": "string, optional - 用户选中的灵感标题，与 inspirations[].title 完全一致",
    "destination": "string, optional - 从选中灵感提取的具体目的地",
    "suggested_days": "string, optional - 选中灵感的建议天数",
    "suggested_transport": "string, optional - 选中灵感的建议交通方式",
    "best_travel_window": "string, optional - 选中灵感的最佳出行时段",
    "suggested_origins": ["string[], optional - 选中灵感的建议出发城市"],
    "themes": ["string[], optional - 选中灵感的主题标签"],
    "season": "string, optional - 用户偏好中的出行季节",
    "custom_requirements": "string, optional - 用户偏好中的自定义需求"
  },
  "generated_at": "string, required - ISO 8601 时间戳",
  "assumptions": ["string[], optional - 假设项列表"],
  "delivery_metadata": {
    "filenames": {
      "markdown": "日本关西_摄影_灵感_20260308.md",
      "json": "日本关西_摄影_灵感_20260308.json",
      "html": "日本关西_摄影_灵感_20260308.html"
    },
    "formats_included": ["markdown", "json"],
    "html_export": {
      "filename": "string（仅 output_formats 包含 html 时提供）",
      "css_inline": true,
      "is_self_contained": true
    }
  }
}
```

**字段约束**：

- `inspirations` 数组至少包含 3 条灵感
- `score.total` = `score.preference_match * 0.5 + score.content_quality * 0.3 + score.uniqueness * 0.2`（四舍五入取整）
- 同批次中任意两条灵感必须在目的地、体验类型或旅行风格上有可辨识差异；`score.uniqueness` 用于表达独特性强弱，不强制分差
- `highlights` 数组至少包含 3 个亮点
- `detailed_description` 长度 150-200 字
- `planning_hints.suggested_transport` 枚举值与 itinerary 的 `transport_mode` 一致：`self-drive|train|flight|mixed`
- `planning_hints.suggested_origins` 为必填数组；国内目的地提供 1-3 个城市，海外或无法可靠判断时填 `[]` 并写入 `assumptions`
- `handoff_payload` 仅在用户选择某条灵感并希望转入行程规划时填充，否则整个对象为 `null`
- `delivery_preferences.output_formats`：交付格式列表，枚举值：markdown/json/html，默认 `["markdown","json"]`
- `delivery_preferences.detected_via`：偏好来源（explicit=用户明确声明；inferred=自动推断；confirmed_by_user=一次确认问答；default=系统默认）
- `delivery_metadata.filenames`：各格式交付物的建议文件名，命名规则见第 3 节
- `delivery_metadata.filenames.html`：仅当 `output_formats` 包含 `html` 时提供
- `delivery_metadata.formats_included`：本次实际产出的格式列表，必须与 `delivery_preferences.output_formats` 一致
- `delivery_metadata.html_export`：HTML 导出元数据，仅当 `output_formats` 包含 `html` 时填充
- `delivery_metadata.html_export.is_self_contained`：HTML 是否可离线完整阅读（无外部依赖时为 true）

## 3）文件命名规则

交付物文件命名格式：`{地区}_{主题}_灵感_{YYYYMMDD}.{ext}`

- `{地区}`：用户指定的地区，中文名，空格替换为下划线
- `{主题}`：主要兴趣主题（取 themes 数组第一个元素），空格替换为下划线
- `{YYYYMMDD}`：生成日期
- `{ext}`：`md`、`json` 或 `html`

**示例**：
- `云南省_自然风光_灵感_20260306.md`
- `云南省_自然风光_灵感_20260306.json`
- `云南省_自然风光_灵感_20260306.html`（仅当 output_formats 包含 html 时）

## 4）一致性检查清单

发送最终结果前，必须逐项核验：

- [ ] Markdown 与 JSON 中的灵感标题完全对应
- [ ] Markdown 与 JSON 中的描述（短描述 + 详细介绍）完全对应
- [ ] Markdown 与 JSON 中的主题标签完全对应
- [ ] Markdown 与 JSON 中的体验亮点完全对应
- [ ] Markdown 与 JSON 中的评分（总分 + 三个子维度）完全对应
- [ ] JSON 中 `inspirations` 数组的顺序与 Markdown 中灵感列表的顺序一致
- [ ] 文件命名符合 `{地区}_{主题}_灵感_{YYYYMMDD}.{ext}` 规则
- [ ] 评分 `total` 等于加权公式计算结果（四舍五入取整）
- [ ] 每条灵感的 `planning_hints` 四个字段均已填充
- [ ] `planning_hints.suggested_transport` 使用规范枚举值（self-drive|train|flight|mixed）
- [ ] 若用户选择了灵感转行程规划，`handoff_payload` 字段与选中灵感数据一致，且包含 `selected_title`、`best_travel_window`、`suggested_origins`
- [ ] `delivery_metadata.filenames` 中所有文件名仅扩展名不同，地区、主题、日期部分完全一致
- [ ] `delivery_metadata.formats_included` 与 `delivery_preferences.output_formats` 一致
- [ ] HTML 相关（仅当 output_formats 包含 html 时）：
  - [ ] HTML 中的灵感标题、描述、评分与 Markdown 和 JSON 完全一致
  - [ ] HTML 包含所有必需章节（section-a、section-b、section-c；section-d 仅在 `handoff_payload` 非 null 时包含）
  - [ ] HTML 已包含页面导航链接和中文字体栈声明
  - [ ] `delivery_metadata.filenames.html` 与 `delivery_metadata.html_export.filename` 值一致

## 5）HTML 生成规则（仅当 output_formats 包含 html 时执行）

**文件命名**：`{地区}_{主题}_灵感_{YYYYMMDD}.html`

**HTML 必需章节**（严格与 Markdown 章节对应）：

- `id="section-a"`：用户偏好（User Preference）
- `id="section-b"`：灵感推荐列表（Inspiration List），每条灵感使用 `id="inspiration-N"`
- `id="section-c"`：假设项（Assumptions）
- `id="section-d"`：下一步（仅在 `handoff_payload` 非 null 时包含）

**页面导航**：HTML 顶部包含各章节的快速跳转链接。

**灵感卡片样式要求**：

- 每条灵感渲染为视觉卡片，包含标题、短描述、详细介绍、主题标签（标签样式）、体验亮点、行程规划参考和评分。
- 评分使用进度条可视化展示，总分突出显示。
- 主题标签使用圆角小标签样式（tag/badge）。

### 视觉设计规范

以下设计 token 和 CSS 参考模板定义了 HTML 交付物的视觉风格。生成 HTML 时必须遵循这些规范，确保产出美观、一致且可阅读。本规范与 `travel-itinerary-workflow` 共享同一设计语言，两个 skill 的 HTML 交付物视觉上属于同一产品系列。

**设计 token（Design Tokens）**：

```css
/* 调色板 */
--color-primary: #1B4965;       /* 深海蓝 — 标题、导航栏 */
--color-secondary: #62B6CB;     /* 天空蓝 — 链接、强调 */
--color-accent: #E07A5F;        /* 赤陶橙 — 高亮、CTA、总分数字 */
--color-bg: #FAFAF8;            /* 暖白底 — 页面背景 */
--color-card: #FFFFFF;          /* 纯白 — 卡片背景 */
--color-text: #2D3436;          /* 近黑 — 正文 */
--color-text-secondary: #636E72;/* 灰 — 次要文字、标签说明 */
--color-border: #E8E8E4;        /* 浅灰 — 分隔线、卡片边框 */

/* 评分进度条渐变 */
--score-gradient: linear-gradient(90deg, #62B6CB, #1B4965);

/* 主题标签配色（按主题自动选色） */
--tag-photography: #FFF3E0 / #E65100;   /* 暖橙底/深橙字 */
--tag-food: #FFF8E1 / #F57F17;          /* 浅金底/深金字 */
--tag-nature: #E8F5E9 / #2E7D32;        /* 浅绿底/深绿字 */
--tag-culture: #EDE7F6 / #4527A0;       /* 浅紫底/深紫字 */
--tag-outdoor: #E0F7FA / #00695C;       /* 浅青底/深青字 */
--tag-city: #E3F2FD / #1565C0;          /* 浅蓝底/深蓝字 */
--tag-default: #F5F5F5 / #616161;       /* 灰底/深灰字（未匹配主题） */

/* 间距 */
--space-xs: 0.25rem;   /* 4px */
--space-sm: 0.5rem;    /* 8px */
--space-md: 1rem;      /* 16px */
--space-lg: 1.5rem;    /* 24px */
--space-xl: 2rem;      /* 32px */
--space-2xl: 3rem;     /* 48px */

/* 圆角 */
--radius-sm: 6px;      /* 标签 */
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

/* === 用户偏好区（section-a） === */
.preference-grid {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem; background: #FFFFFF; border-radius: 12px;
  padding: 1.5rem; box-shadow: 0 2px 12px rgba(0,0,0,0.06);
}
.preference-item label { font-size: 0.8rem; color: #636E72; text-transform: uppercase; letter-spacing: 0.05em; }
.preference-item .value { font-size: 1rem; color: #2D3436; font-weight: 500; margin-top: 0.25rem; }

/* === 灵感卡片（section-b 核心） === */
.inspiration-card {
  background: #FFFFFF; border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  padding: 1.5rem; margin-bottom: 1.5rem;
  border: 1px solid #E8E8E4;
  transition: box-shadow 0.25s ease;
}
.inspiration-card:hover { box-shadow: 0 4px 20px rgba(0,0,0,0.10); }
.inspiration-card .card-title {
  font-size: 1.4rem; font-weight: 700; color: #1B4965; margin-bottom: 0.25rem;
}
.inspiration-card .card-subtitle {
  font-size: 0.95rem; color: #636E72; margin-bottom: 1rem;
  font-style: italic;
}
.inspiration-card .card-description {
  line-height: 1.8; color: #2D3436; margin-bottom: 1rem;
  text-indent: 2em;
}

/* === 主题标签 === */
.tags { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 1rem; }
.tag {
  display: inline-block; padding: 0.2rem 0.75rem;
  border-radius: 6px; font-size: 0.8rem; font-weight: 500;
}
/* 按主题匹配标签颜色 — 以下为推荐配色 */
.tag-摄影, .tag-filming    { background: #FFF3E0; color: #E65100; }
.tag-美食, .tag-food        { background: #FFF8E1; color: #F57F17; }
.tag-自然风光, .tag-scenery  { background: #E8F5E9; color: #2E7D32; }
.tag-历史文化, .tag-culture  { background: #EDE7F6; color: #4527A0; }
.tag-户外探险, .tag-outdoor  { background: #E0F7FA; color: #00695C; }
.tag-城市探索, .tag-city     { background: #E3F2FD; color: #1565C0; }
.tag-人文体验              { background: #FCE4EC; color: #AD1457; }
.tag-街头文化              { background: #FBE9E7; color: #BF360C; }
.tag-default               { background: #F5F5F5; color: #616161; }

/* === 体验亮点 === */
.highlights {
  list-style: none; padding: 0; margin-bottom: 1rem;
}
.highlights li {
  position: relative; padding: 0.4rem 0 0.4rem 1.5rem;
  border-bottom: 1px dashed #E8E8E4;
}
.highlights li:last-child { border-bottom: none; }
.highlights li::before {
  content: '✦'; position: absolute; left: 0; color: #E07A5F; font-size: 0.85rem;
}

/* === 行程规划参考（planning_hints） === */
.planning-hints {
  display: grid; grid-template-columns: repeat(2, 1fr); gap: 0.75rem;
  background: #F8F9FA; border-radius: 8px; padding: 1rem;
  margin-bottom: 1rem; font-size: 0.9rem;
}
.planning-hints .hint-label { color: #636E72; font-size: 0.8rem; }
.planning-hints .hint-value { color: #2D3436; font-weight: 500; }

/* === 评分可视化 === */
.score-section { margin-top: 1rem; }
.score-total {
  font-size: 2rem; font-weight: 700; color: #E07A5F;
  display: inline-block; margin-right: 0.25rem;
}
.score-total-label { font-size: 0.9rem; color: #636E72; }
.score-bar-group { margin-top: 0.75rem; }
.score-bar-item {
  display: flex; align-items: center; gap: 0.75rem;
  margin-bottom: 0.5rem; font-size: 0.85rem;
}
.score-bar-item .bar-label { width: 80px; color: #636E72; text-align: right; flex-shrink: 0; }
.score-bar-item .bar-track {
  flex: 1; height: 8px; background: #E8E8E4; border-radius: 4px; overflow: hidden;
}
.score-bar-item .bar-fill {
  height: 100%; border-radius: 4px;
  background: linear-gradient(90deg, #62B6CB, #1B4965);
  transition: width 0.5s ease;
}
.score-bar-item .bar-value { width: 36px; font-weight: 600; color: #2D3436; }

/* === 假设项（section-c） === */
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
  .preference-grid { grid-template-columns: 1fr; }
  .planning-hints { grid-template-columns: 1fr; }
  h1 { font-size: 1.4rem; }
  .score-total { font-size: 1.6rem; }
}

/* === 打印优化 === */
@media print {
  nav.top-nav { display: none; }
  body { background: white; font-size: 12pt; }
  .inspiration-card { box-shadow: none; border: 1px solid #ccc; page-break-inside: avoid; }
  .score-bar-item .bar-fill { print-color-adjust: exact; -webkit-print-color-adjust: exact; }
}
```

**HTML 元信息**：

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{地区} {主题} 旅行灵感推荐</title>
```

**生成要求**：

- 全部样式通过 `<style>` 标签内联，不引用任何外部 CSS 文件或 JS 文件。
- 以上 CSS 参考模板为生成基准，可根据具体内容微调（如标签颜色种类），但不可偏离设计 token 定义的配色、间距和圆角体系。
- 主题标签的 CSS 类名使用 `.tag-{主题名}` 格式，遇到模板未预设的主题使用 `.tag-default` 样式。
- 评分进度条的宽度通过 `style="width: {score}%"` 内联设置。

**一致性门禁**（生成 HTML 后、发送前核验）：

- HTML 中的灵感标题、描述、主题标签、评分与 Markdown 和 JSON 完全一致（三格式事实对齐）。
- 若 `handoff_payload` 为 `null`，HTML 中不出现 section-d 章节。
- `delivery_metadata.formats_included` 列出的所有格式必须全部实际产出。
- 视觉核验：页面背景为暖白（#FAFAF8），卡片有圆角阴影，导航栏深蓝色，评分有进度条，标签有彩色圆角样式。
