# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个旅行类 AI Skill 仓库，包含两个结构化工作流 Skill，用于旅行灵感推荐和行程规划。Skill 通过 YAML 接口定义 + Markdown 提示词工程实现，不包含传统代码（无构建、无测试、无依赖）。

## 仓库结构

```
skills/
├── travel-inspiration-workflow/   # 灵感推荐 Skill（前置环节）
│   ├── SKILL.md                   # Skill 主定义：偏好收集→灵感生成→评分→交付
│   ├── agents/openai.yaml         # 接口声明（display_name, short_description, default_prompt）
│   └── references/output-contract.md  # 输出契约：Markdown/JSON/HTML 模板、字段规范、命名规则、一致性检查清单
│
└── travel-itinerary-workflow/     # 行程规划 Skill（可独立使用，也可接收灵感衔接）
    ├── SKILL.md                   # Skill 主定义：需求单→路线锁定→可执行行程→vlog 分镜→打包
    ├── agents/openai.yaml         # 接口声明
    └── references/output-contract.md  # 输出契约
```

## 架构要点

- **两个 Skill 构成流水线**：`travel-inspiration-workflow` 的输出（`handoff_payload`）可作为 `travel-itinerary-workflow` 的输入，通过主题映射表（中文→英文枚举）衔接。
- **每个 Skill 由三个文件组成**：`SKILL.md`（工作流逻辑和步骤定义）、`agents/openai.yaml`（接口元数据）、`references/output-contract.md`（输出契约和质量门禁）。
- **交付物为三格式对齐**：Markdown + JSON 必须同时输出且事实一致，HTML 为可选格式。两个 Skill 共享同一套设计 token（深海蓝 #1B4965、天空蓝 #62B6CB、赤陶橙 #E07A5F 等）。
- **SKILL.md 的 frontmatter**（YAML `---` 块）包含 `name` 和 `description`，是 Skill 的触发条件描述，修改时需确保触发意图准确。

## 编辑规范

- 修改 `SKILL.md` 中的工作流步骤时，必须同步更新对应的 `references/output-contract.md`（字段、模板、检查清单）。
- 两个 Skill 的 HTML 视觉设计规范（Design Tokens、CSS 参考模板）必须保持一致，修改一处需同步另一处。
- `output-contract.md` 中的一致性检查清单是质量门禁，新增字段时必须在检查清单中补充对应校验项。
- `agents/openai.yaml` 中的 `default_prompt` 使用 `$skill-name` 语法触发 Skill。
