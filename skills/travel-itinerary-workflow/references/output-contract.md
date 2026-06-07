# 输出契约（Output Contract）

最终交付请严格遵循以下约定。

## 1）Markdown 输出模板

```markdown
# 旅行交付方案

## A. 旅行需求单（Travel Brief）
- 灵感来源（Source Inspiration，可选）：{source_inspiration.title}（如无则省略本行）
- 出发地（Origin）：
- 目的地（Destination）：
- 日期（Dates）：
- 天数（Days）：
- 交通方式（Transport）：
- 约束条件（Constraints）：
- 偏好（Preferences）：

## B. 路线决策（Route Decision）
- 备选路线（Candidate routes）：
- 已锁定路线（Locked route）：
- 选择理由（Why this route）：

## C. 可执行行程单（Executable Itinerary）
### Day 1 (YYYY-MM-DD)
- 时间安排（Timeline）：
- 驾驶分段（Driving segments）：
- 导航点位（Navigation points）：
  - {停靠点名称}：{关键词或地址} (30.2400°N, 120.1500°E)
  - {停靠点名称}：{关键词或地址} (28.12°N, 117.03°E) ≈
- 必拍镜头（Must-capture shots）：
- 参考景观（Reference Scenery，可选，仅 image_search_enabled=true 时包含）：
  - ![停靠点全景](URL)（代表性景观，第 1 张使用图片语法）
  - [拍摄细节参考](URL)（第 2 张起使用链接语法）
  - 注：若图片搜索失败，在 Assumptions 章节注明，不在此处留空。
- 风险与备选（Risks and fallback）：
- 当日目标 + 收尾镜头（Day objective + closing shot）：

### Day 2 (YYYY-MM-DD)
...

## D. 可选 Vlog 分镜（Optional Vlog Storyboard）
- 是否包含（Included）：yes/no
- 如为 yes，需包含：
  - 每日分镜（Daily storyboard）
  - 10 分钟合辑时间码（10-minute compilation timecodes）
  - 口播脚本（Voice-over script）
  - 声音策略（Audio strategy）
  - 镜头配额表（Shot quota table）

## E. 假设项（Assumptions）
- ...
```

## 2）JSON 输出字段说明与结构

```json
{
  "source_inspiration": {
    "enabled": false,
    "title": "string（选中灵感的标题，如无灵感来源则为 null）",
    "original_themes": ["string（灵感原始中文主题标签）"],
    "mapped_focus": ["string（映射后的英文 focus 枚举值）"],
    "handoff_payload_snapshot": "object（灵感工作流传入的完整 handoff_payload，用于溯源）"
  },
  "delivery_preferences": {
    "image_search_enabled": false,
    "output_formats": ["markdown", "json"],
    "html_base64_images": false,
    "detected_via": "explicit|inferred|confirmed_by_user|default"
  },
  "travel_brief": {
    "origin": "string",
    "destination": "string",
    "date_start": "YYYY-MM-DD",
    "date_end": "YYYY-MM-DD",
    "day_count": 0,
    "transport_mode": "self-drive|train|flight|mixed",
    "constraints": {
      "must_go": ["string"],
      "must_pass": ["string"],
      "avoid": ["string"],
      "return_rule": "string"
    },
    "preferences": {
      "pace": "relaxed|balanced|intensive",
      "focus": ["scenery", "culture", "food", "filming"],
      "max_drive_hours_per_day": 0,
      "start_time_preference": "early|normal|late"
    }
  },
  "route_plan": {
    "candidates": [
      {
        "name": "string",
        "type": "fastest|scenic|balanced",
        "waypoints": ["string"],
        "pros": ["string"],
        "cons": ["string"]
      }
    ],
    "locked_route": {
      "name": "string",
      "waypoints": ["string"],
      "rationale": "string"
    }
  },
  "itinerary": [
    {
      "day": 1,
      "date": "YYYY-MM-DD",
      "objective": "string",
      "timeline": [
        {
          "time": "HH:MM",
          "activity": "string",
          "location": "string"
        }
      ],
      "driving_segments": [
        {
          "from": "string",
          "to": "string",
          "duration_estimate": "string",
          "rest_stop": "string"
        }
      ],
      "navigation_points": [
        {
          "name": "string",
          "keyword_or_address": "string",
          "coordinates": {
            "latitude": 30.2400,
            "longitude": 120.1500,
            "coordinate_system": "WGS-84",
            "coordinate_accuracy": "exact|approximate"
          }
        }
      ],
      "shot_list": ["string"],
      "risks_and_fallbacks": [
        {
          "risk": "string",
          "fallback": "string"
        }
      ],
      "closing_shot": "string"
    }
  ],
  "vlog": {
    "included": false,
    "style": "documentary|travel-short|custom",
    "daily_storyboard": [],
    "compilation_10min": {
      "timecode_sections": []
    },
    "voiceover": {
      "sections": [],
      "target_total_duration": "90-120s"
    },
    "audio_strategy": [],
    "shot_quota": []
  },
  "assumptions": ["string"],
  "delivery_metadata": {
    "filenames": {
      "markdown": "杭州安庆九江3日行_20260218.md",
      "json": "杭州安庆九江3日行_20260218.json",
      "html": "杭州安庆九江3日行_20260218.html"
    },
    "formats_included": ["markdown", "json"],
    "image_search_enabled": false,
    "location_images_count": 0,
    "location_images_failed": 0,
    "generated_at": "YYYY-MM-DDTHH:MM:SSZ",
    "html_export": {
      "filename": "string（如：黄山3日行_20260218.html）",
      "css_inline": true,
      "base64_images": false,
      "embedded_images_count": 0,
      "is_self_contained": true
    }
  },
  "references": {
    "location_images": [
      {
        "location_name": "string（与 navigation_points.name 一致）",
        "search_keyword": "string（实际使用的搜索关键词，含省份/国家上下文）",
        "status": "success|failed|skipped",
        "images": [
          {
            "url": "string",
            "purpose": "scenic|detail|dining|entrance",
            "description": "string（用于 alt 文本）",
            "base64_data": "string（可选，仅 html_base64_images=true 时填充）"
          }
        ],
        "fallback_suggestion": "string（status=failed 时必填，提供用户自行搜索的关键词）"
      }
    ]
  }
}
```

字段说明（中文）：

- `travel_brief`：旅行需求单主对象。
- `origin` / `destination`：出发地与目的地。
- `date_start` / `date_end`：行程起止日期，格式 `YYYY-MM-DD`。
- `day_count`：总天数，需与日期区间一致。
- `transport_mode`：交通方式，推荐值：`self-drive|train|flight|mixed`。
- `constraints.must_go`：必去点列表。
- `constraints.must_pass`：必经点列表。
- `constraints.avoid`：明确避开点列表。
- `constraints.return_rule`：返程硬约束（例如“第 3 天必须回杭州”）。
- `preferences.pace`：节奏偏好，推荐值：`relaxed|balanced|intensive`。
- `preferences.focus`：偏好主题标签。
- `preferences.max_drive_hours_per_day`：每日最大驾驶时长（小时）。
- `preferences.start_time_preference`：出发偏好，推荐值：`early|normal|late`。
- `route_plan.candidates`：路线备选数组。
- `route_plan.locked_route`：最终锁定路线。
- `itinerary`：按天的执行级行程数组。
- `timeline`：当日时间轴。
- `driving_segments`：驾驶分段与休息建议。
- `navigation_points`：可直接搜索或复制的导航点。
- `navigation_points[].coordinates`：停靠点地理坐标对象（主要停靠点必填，辅助点位可选）。
- `navigation_points[].coordinates.latitude`：纬度，WGS-84 坐标系，范围 -90 至 90。
- `navigation_points[].coordinates.longitude`：经度，WGS-84 坐标系，范围 -180 至 180。
- `navigation_points[].coordinates.coordinate_system`：坐标系标识，固定值 `"WGS-84"`。
- `navigation_points[].coordinates.coordinate_accuracy`：精度等级，`"exact"`（精确到小数点后 4 位，约 11 米）或 `"approximate"`（精确到小数点后 2 位，约 1.1 公里）。优先输出 exact，无法确定时输出 approximate。
- `shot_list`：拍摄清单。
- `risks_and_fallbacks`：风险与替代方案。
- `vlog.included`：是否包含 vlog 交付。
- `vlog.compilation_10min`：10 分钟合辑结构。
- `assumptions`：需用户确认或暂行采用的假设项。
- `source_inspiration`：灵感来源信息（可选）。仅当行程规划由 travel-inspiration-workflow 衔接触发时填充，否则 `enabled` 为 `false`，其余字段为 `null`。
- `source_inspiration.title`：选中灵感的标题。
- `source_inspiration.original_themes`：灵感的原始中文主题标签数组。
- `source_inspiration.mapped_focus`：按主题映射表转换后的英文 focus 枚举值数组。
- `source_inspiration.handoff_payload_snapshot`：灵感工作流传入的完整 handoff_payload 快照，用于审计和溯源。
- `delivery_preferences`：用户确认的交付偏好，步骤 1 确认后全流程保持。
- `delivery_preferences.image_search_enabled`：是否启用停靠点图片搜索（true/false，默认 false）。
- `delivery_preferences.output_formats`：实际交付的格式列表，枚举值：markdown/json/html，默认 ["markdown","json"]。
- `delivery_preferences.html_base64_images`：HTML 中图片是否嵌入为 Base64（默认 false，使用 URL 外链）。
- `delivery_preferences.detected_via`：偏好来源（explicit=用户明确声明；inferred=自动推断；confirmed_by_user=一次确认问答；default=系统默认）。
- `references.location_images`：各停靠点的图片搜索结果数组（仅 image_search_enabled=true 时填充，否则为空数组 []）。
- `references.location_images[].location_name`：停靠点名称，必须与 itinerary 中 navigation_points.name 一致。
- `references.location_images[].status`：搜索状态（success=成功获取图片；failed=搜索失败；skipped=用户禁用图片功能）。
- `references.location_images[].images[].purpose`：图片用途标签（scenic=风景全景；detail=建筑/工艺细节；dining=美食；entrance=入口参考）。
- `references.location_images[].fallback_suggestion`：status=failed 时必填，提供用户自行搜索的关键词（如"黄山日出 安徽 小红书"）。
- `delivery_metadata`：最终打包元数据，步骤 5 生成。
- `delivery_metadata.filenames`：各格式交付物的建议文件名对象，命名格式统一为 `{目的地}_{天数}日行_{YYYYMMDD}.{ext}`。
- `delivery_metadata.filenames.markdown`：Markdown 文件建议名称。
- `delivery_metadata.filenames.json`：JSON 文件建议名称。
- `delivery_metadata.filenames.html`：HTML 文件建议名称（仅当 `output_formats` 包含 `html` 时提供）。`filenames.html` 与 `html_export.filename` MUST 保持一致（向后兼容）。
- `delivery_metadata.formats_included`：本次实际产出的格式列表（必须与 delivery_preferences.output_formats 一致）。
- `delivery_metadata.location_images_count`：成功获取图片的停靠点数量（status=success 的条目数）。
- `delivery_metadata.location_images_failed`：图片搜索失败的停靠点数量（status=failed 的条目数）。
- `delivery_metadata.html_export.filename`：建议的 HTML 文件名，格式为"目的地+天数+日期.html"（如"黄山3日行_20260218.html"）。
- `delivery_metadata.html_export.is_self_contained`：HTML 是否可离线完整阅读；无外部依赖时为 `true`，若包含外链图片且 `html_base64_images=false` 则必须为 `false`。

## 3）一致性规则

- 天数必须与起止日期一致。
- 已锁定约束必须在每日行程中得到落实。
- 用户拒绝 vlog 交付时，保持 `vlog.included=false`。
- Markdown 与 JSON 必须事实一致（路线、日期、时间、约束、点位）。
- `references.location_images` 中的每个 `location_name` 必须在 `itinerary` 某天的 `navigation_points` 中存在。
- HTML 中展示的所有图片 URL 必须与 `references.location_images` 对应条目的 `images[].url` 一致。
- `delivery_metadata.formats_included` 列出的所有格式必须在步骤 5 中全部实际产出。
- `image_search_enabled=false` 时，`references.location_images` 必须为空数组 `[]`，且 HTML 中不得出现图片元素。
- HTML 版本的日期、停靠点名称、时间安排、约束条件必须与 Markdown 和 JSON 完全一致（三格式事实对齐）。
- `navigation_points` 中 `coordinate_accuracy` 为 `"approximate"` 的停靠点 MUST 在 `assumptions` 数组中有对应说明。
- Markdown 中展示的坐标值 MUST 与对应 `navigation_points[].coordinates` 中的值一致。
- `delivery_metadata.filenames` 中所有文件名 MUST 仅扩展名不同，目的地、天数、日期部分完全一致。
- `delivery_metadata.filenames.html`（如存在）MUST 与 `delivery_metadata.html_export.filename` 值一致。
- `source_inspiration.enabled=false` 时，`title`、`original_themes`、`mapped_focus`、`handoff_payload_snapshot` 均为 `null`。
- `source_inspiration.enabled=true` 时，`mapped_focus` 中的值必须与 `travel_brief.preferences.focus` 一致。
- `source_inspiration.enabled=true` 时，`title` 必须来自 `handoff_payload.selected_title`，`original_themes` 必须来自 `handoff_payload.themes`，`handoff_payload_snapshot` 必须保留完整传入对象。
- 当 `handoff_payload.best_travel_window` 存在时，日期假设优先依据该字段；仅缺失时再使用 `season` 推算。
- 当用户未提供 `origin` 且 `handoff_payload.suggested_origins` 非空时，只能作为候选出发地提示用户确认，不得静默锁定。
- 若 HTML 包含外链图片，`delivery_metadata.html_export.is_self_contained` 必须为 `false`；若 `is_self_contained=true`，则 HTML 不得依赖外部 CSS、JS 或未嵌入图片。
