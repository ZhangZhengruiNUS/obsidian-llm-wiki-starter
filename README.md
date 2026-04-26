# LLM Wiki Vault Template

一个用于 Obsidian + Codex / Claude Code / Claudian 的本地 Markdown 知识工程 starter kit。它只保存系统规则、模板、MOC、Dataview 和 agent skills，不保存真实公司知识。

## 背景与定位

这个模板参考了 “LLM Wiki / Karpathy LLM Wiki” 一类实践：把 LLM 当作知识库维护助手，让它把网页、聊天、视频字幕、手写笔记和本地文档逐步整理成可链接、可复核、可长期演化的 Markdown Wiki。

它不是全自动同步工具，也不是向量数据库或完整 RAG 系统。默认工作方式是本地优先、半自动：你把资料放进 `01-inbox/`，再让 Claudian、Codex 或 Claude Code 按规则先给出入库计划，确认后再修改文件。

## 快速使用

### 新建空 vault

目标路径是空文件夹时，直接 clone：

```powershell
git clone git@github.com:ZhangZhengruiNUS/obsidian-llm-wiki-starter.git "D:\Obsidian\My Wiki"
```

然后用 Obsidian 打开该文件夹。

### 接入已有 vault

不要直接 clone 到已有笔记目录。先 clone 到临时目录，再只复制缺失的模板文件：

```powershell
$src = "$env:TEMP\obsidian-llm-wiki-starter"
$dst = "D:\Obsidian\Existing Wiki"
git clone https://github.com/ZhangZhengruiNUS/obsidian-llm-wiki-starter.git $src
robocopy $src $dst /E /XD .git .obsidian .claudian .backup /XC /XN /XO
```

`/XC /XN /XO` 会避免覆盖已有文件。如果目标 vault 已经使用 Git，复制后先检查 `git status`，再决定是否纳入你自己的仓库。

### Obsidian 设置

1. 模板目录设置为 `99-templates`。
2. 启用 Core Templates，日期格式建议设为 `YYYY-MM-DD`。
3. 安装并启用 Dataview。
4. 建议开启 Internal links / Wikilinks 相关设置，保持 `[[页面名]]` 链接风格。
5. Web Clipper 建议先保存到 `01-inbox/web/`，不要直接写正式 Wiki。
6. 使用 Claudian、Codex 或 Claude Code 时，先读 `AGENTS.md` / `CLAUDE.md`。
7. 从 `01-inbox/` 放入 3-5 条非敏感公开资料开始测试。

## 核心机制

* 原始资料进入 `01-inbox/` 和 `02-sources/`，正式知识进入 `10-wiki/`。
* LLM 每次入库先判断 duplicate / supplement / conflict / new-topic / needs-review。
* 短知识优先合并，不为每个碎片新建文件。
* 与旧知识冲突时保留冲突说明，不直接覆盖旧结论。
* 每次修改都更新 `00-system/index.md`、`00-system/log.md` 和相关 MOC。
* 不确定内容写入 `00-system/inbox-review.md`，并标记 `review: true`。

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

## 目录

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

## 日常工作流

* 单篇资料入库：放入 `01-inbox/`，调用 `obsidian-ingest`，先出计划，确认后再修改。
* 每周维护：查看 `30-dataview/`，调用 `obsidian-lint`，处理待复核、冲突、孤立页面和低信心页面。
* 查询知识库：调用 `obsidian-query`，先索引、再 MOC、再相关 Wiki 页面，不一开始全库扫描。

## 常见入口

| 来源 | 建议入口 | 说明 |
| --- | --- | --- |
| 网页 / 博客 | `01-inbox/web/` | Web Clipper 先抓原文和元数据，LLM 再判断入库方式 |
| Chat LLM 短答案 | `01-inbox/chat/` | 优先合并到已有页面，避免碎片文件泛滥 |
| Bilibili / 视频 | `01-inbox/video/` | 先保存链接、标题、字幕或人工摘要，再让 LLM 提取长期知识 |
| 手写笔记 | `01-inbox/manual/` | 保留原始表述，LLM 只做结构化建议 |
| Word / Markdown 文档 | `01-inbox/documents/` | 公司或隐私文档只在合规本地环境处理 |
| 图片 / 附件 | `02-sources/assets/` | 默认不提交 GitHub，只作为本地证据 |

更细的入口规则见 `00-system/workflows.md`。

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

## 安全边界

* 这是模板仓库，不应该包含真实公司知识
* 不要把公司资料 push 到外部 GitHub
* 不要开启外部云同步
* 不要把敏感资料发给外部 LLM
* 如需使用 LLM，必须遵守公司安全规范
* 建议公司内部使用私有 Git 或本地 Git

默认 `.gitignore` 会忽略 `01-inbox/`、`02-sources/`、`40-outputs/` 和 `90-archive/` 中的真实内容，只保留 README 与 `.gitkeep`。

## Agent 分工

| 场景 | 推荐 Agent |
| --- | --- |
| 当前笔记整理 | Claudian |
| 当前选中文本改写 | Claudian |
| 单篇入库 | Claudian / Codex |
| 批量整理 inbox | Codex / Claude Code 终端 |
| 全库体检 | Codex / Claude Code 终端 |
| 大规模重构 | Codex / Claude Code 终端 |
| Obsidian 内部交互 | Claudian |
