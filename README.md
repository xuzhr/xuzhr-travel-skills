# Travel Skills

旅行类 AI Skill 集合，通过结构化提示词工程实现从模糊旅行意愿到可执行行程交付的完整工作流。

## 现有 Skill

| Skill | 触发场景 | 说明 |
|-------|---------|------|
| `travel-inspiration-workflow` | 用户有模糊旅行意愿，尚无明确目的地 | 收集旅行偏好（地区、主题、季节、时长），生成结构化灵感推荐并评分 |
| `travel-itinerary-workflow` | 用户需要可执行的行程规划 | 从需求收集到路线锁定、小时级行程单、可选 vlog 分镜的端到端交付 |

两个 Skill 可独立使用，也可串联：灵感推荐的输出通过 `handoff_payload` 自动衔接到行程规划，减少重复提问。

## Skill 目录结构

每个 Skill 遵循统一的三文件结构：

```
skills/{skill-name}/
├── SKILL.md                      # 工作流定义（步骤、规则、输入模型）
├── agents/openai.yaml            # 接口声明（名称、描述、默认触发 prompt）
└── references/output-contract.md # 输出契约（模板、字段规范、一致性检查清单）
```

## 交付物格式

所有 Skill 的最终交付物均支持：

- **Markdown** — 人类可读的结构化文档（必输出）
- **JSON** — 机器可解析的结构化数据（必输出）
- **HTML** — 可离线浏览的美观页面（可选，用户确认后输出）

三种格式之间事实严格一致，HTML 共享统一的视觉设计语言（Design Tokens）。

## 添加新 Skill

1. 在 `skills/` 下创建新目录，遵循 `{功能}-workflow` 命名
2. 创建 `SKILL.md`，在 frontmatter 中定义 `name` 和 `description`（触发条件）
3. 创建 `agents/openai.yaml`，声明 `display_name`、`short_description`、`default_prompt`
4. 创建 `references/output-contract.md`，定义 Markdown 模板、JSON 字段规范、文件命名规则和一致性检查清单
5. 如需与现有 Skill 衔接，在双方的 `SKILL.md` 中定义 `handoff_payload` 结构和字段映射规则
