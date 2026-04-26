---
name: obsidian-ingest
description: 将新资料按 Obsidian LLM Wiki 规则入库，判断重复、补充、冲突或新主题，并更新索引和日志。
---

# Obsidian Ingest Skill

当用户要求入库、整理、处理、吸收、归档某个材料时使用。

## 目标

把 `01-inbox/` 或用户指定的资料转化为可长期维护的知识结构。

## 必读文件

处理前必须读取：

* `AGENTS.md`
* `CLAUDE.md`
* `00-system/taxonomy.md`
* `00-system/index.md`
* `00-system/log.md`
* 当前待处理文件

## 步骤

1. 识别来源类型：web、video、chat、manual、document。
2. 提取材料信息：标题、来源、时间、作者 / 平台、核心观点、关键概念、相关实体、可复用方法、原文证据摘录。
3. 搜索相关 Wiki 页面：`10-wiki/concepts/`、`10-wiki/entities/`、`10-wiki/methods/`、`10-wiki/questions/`、`10-wiki/syntheses/`、`20-maps/`。
4. 生成入库判断：duplicate、supplement、conflict、new-topic、needs-review。
5. 先输出计划，不要直接修改。计划必须包含判断类型、将修改的文件、是否新建文件、是否合并到已有页面、是否需要人工确认、预期更新的 index / log / MOC。
6. 用户确认后再执行修改。
7. 修改后必须更新 `00-system/index.md`、`00-system/log.md`、相关 MOC，必要时更新 `00-system/inbox-review.md`。

## 入库策略

* 短 chat 优先合并，不新建。
* 文章或视频可以保留 source 摘要页。
* 新建正式页面前必须确认没有已有页面可合并。
* 冲突内容不覆盖旧内容，新增“冲突与更新”段落。
* 不确定则设置 `review: true`。
