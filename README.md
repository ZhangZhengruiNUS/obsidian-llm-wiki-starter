# LLM Wiki Vault Template

这是一个用于 Obsidian + Codex / Claude Code / Claudian 的本地 Markdown 知识工程模板。

## 核心原则

* 原始资料保留，不随意改写
* 正式知识页可以被 LLM 维护
* 短知识优先合并，不滥建文件
* 每次入库都要判断重复、补充、冲突或新主题
* 每次修改都要更新索引和日志
* 敏感资料不得上传外部云服务
* Git 仓库只保存系统模板，不保存公司内部知识内容

## 系统架构

```mermaid
flowchart TD
  A[资料入口：网页、视频、Chat LLM 短答案、手写笔记、本地 Word/Markdown 文档] --> B[01-inbox]
  B --> C{LLM 判断}
  C -->|duplicate| D[只补来源，不新建]
  C -->|supplement| E[合并到已有 Wiki 页面]
  C -->|conflict| F[新增冲突与更新段落，标记 review]
  C -->|new-topic| G[新建正式 Wiki 页面]
  C -->|needs-review| H[写入待复核列表]
  D --> I[更新 00-system/index.md]
  E --> I
  F --> I
  G --> I
  H --> I
  I --> J[更新 00-system/log.md]
  J --> K[更新 MOC / Dataview]
  K --> L[维护 02-sources]
  K --> M[维护 10-wiki]
```

## 渐进式检索逻辑

```mermaid
flowchart TD
  A[用户提问] --> B[先读 00-system/index.md]
  B --> C[再读相关 MOC]
  C --> D[再读 3-8 个最相关 Wiki 页面]
  D --> E{答案是否足够}
  E -->|是| F[生成回答]
  E -->|否| G[再读 source 摘要]
  G --> H{答案是否足够}
  H -->|是| F
  H -->|否| I[搜索 02-sources]
  I --> J{答案是否足够}
  J -->|是| F
  J -->|否| K[生成知识缺口 / 写入待复核]
```

## 目录说明

| 目录 | 用途 |
| --- | --- |
| `00-system/` | 系统索引、分类规范、日志、安全策略和待复核列表 |
| `01-inbox/` | 新资料临时入口，按来源类型存放 |
| `02-sources/` | 原始资料摘要和证据层 |
| `10-wiki/` | 长期维护的正式知识层 |
| `20-maps/` | MOC 主题导航页面 |
| `30-dataview/` | Dataview 仪表盘和维护视图 |
| `40-outputs/` | 回答、报告和草稿输出，本模板默认不提交真实内容 |
| `90-archive/` | 归档区 |
| `99-templates/` | Obsidian 页面模板 |
| `.claude/skills/` | 自定义 agent skills |

## 推荐日常工作流

* 单篇资料入库：放入 `01-inbox/`，使用 `obsidian-ingest` 先给出计划，再判断 duplicate / supplement / conflict / new-topic / needs-review，确认后更新 Wiki、索引、日志和 MOC。
* 每周维护：查看 Dataview，使用 `obsidian-lint` 生成报告，处理待复核、冲突、孤立页面和低信心页面。

## 核心规则

* 新资料先进 `01-inbox/`
* 原始资料进 `02-sources/`
* 长期知识进 `10-wiki/`
* 不确定内容写入 `00-system/inbox-review.md`
* 所有正式页面必须有 YAML frontmatter
* 所有修改必须更新 `00-system/log.md`
* 短 chat 优先合并到已有页面
* 与旧知识冲突时，不直接覆盖，必须保留冲突说明
* 不确定就标记 `review: true`

## 页面类型

| type | 说明 |
| --- | --- |
| source | 原始资料摘要页 |
| concept | 概念页 |
| entity | 工具、人物、公司、项目页 |
| method | 方法论或流程页 |
| comparison | 对比页 |
| question | 长期问题页 |
| synthesis | 综合分析页 |
| moc | 主题导航页 |

## 状态字段

| status | 说明 |
| --- | --- |
| inbox | 未处理 |
| processed | 已处理 |
| evergreen | 长期维护 |
| draft | 草稿 |
| needs-review | 需要人工确认 |
| deprecated | 已过时 |
| archived | 归档 |

## 安全说明

* 这是模板仓库，不应该包含真实公司知识
* 不要把公司资料 push 到外部 GitHub
* 不要开启外部云同步
* 不要把敏感资料发给外部 LLM
* 如需使用 LLM，必须遵守公司安全规范
* 建议公司内部使用私有 Git 或本地 Git

## 推荐 Agent 分工

| 场景 | 推荐 Agent |
| --- | --- |
| 当前笔记整理 | Claudian |
| 当前选中文本改写 | Claudian |
| 单篇入库 | Claudian / Codex |
| 批量整理 inbox | Codex / Claude Code 终端 |
| 全库体检 | Codex / Claude Code 终端 |
| 大规模重构 | Codex / Claude Code 终端 |
| Obsidian 内部交互 | Claudian |

## 初始化后的第一步

* 把 3-5 条非敏感公开资料放入 `01-inbox/`
* 使用 `obsidian-ingest` 处理当前 inbox 文件
* 先给出入库计划，不要直接修改
* 判断 duplicate / supplement / conflict / new-topic / needs-review
