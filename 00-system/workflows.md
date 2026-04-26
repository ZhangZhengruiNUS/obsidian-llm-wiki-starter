# Workflows

本文件定义常见资料入口的半自动入库流程。原则是先保留原始资料，再让 LLM 判断与现有 Wiki 的关系。

## 通用流程

1. 新资料先放入 `01-inbox/` 对应子目录。
2. 处理前读取 `AGENTS.md`、`CLAUDE.md`、`00-system/index.md`、`00-system/taxonomy.md` 和 `00-system/log.md`。
3. LLM 先输出入库计划，不直接修改。
4. 判断类型必须是 duplicate / supplement / conflict / new-topic / needs-review 之一。
5. 用户确认后再更新 `02-sources/`、`10-wiki/`、`20-maps/`、`00-system/index.md` 和 `00-system/log.md`。

## 网页和 Web Clipper

* Web Clipper 建议先保存到 `01-inbox/web/`。
* 保留 URL、标题、作者、平台、发布时间、抓取时间和必要摘录。
* 图片和附件放在本地 `02-sources/assets/`，默认不提交 GitHub。
* 不要把网页抓取内容直接写入 `10-wiki/`。

## Chat LLM 短答案

* 放入 `01-inbox/chat/`。
* 优先判断是否能合并到已有 concept / question / method 页面。
* 只有问题长期重要、可复用、且无法合并时才新建正式页面。

## 视频内容

* 放入 `01-inbox/video/`。
* 至少保留标题、链接、作者 / UP 主、发布时间、时长和字幕来源。
* 没有字幕时，可以先保存人工摘要或关键时间点。
* LLM 入库时应区分事实、观点、案例和方法。

## 手写笔记

* 放入 `01-inbox/manual/`。
* 原始表述尽量保留，不确定内容标记 `review: true`。
* LLM 可以改写正式 Wiki 页面，但不应伪造来源。

## 本地文档

* 放入 `01-inbox/documents/`。
* 公司、客户、源码、会议纪要和隐私资料不得提交到外部 GitHub。
* 如需使用外部 LLM，必须先确认公司安全规范允许。

## 查询流程

1. 先读 `00-system/index.md`。
2. 再读相关 MOC。
3. 再读 3-8 个最相关 Wiki 页面。
4. 如果不足，再读 source 摘要。
5. 如果仍不足，再搜索 `02-sources/`。
6. 仍不足时输出知识缺口，并写入待复核。
