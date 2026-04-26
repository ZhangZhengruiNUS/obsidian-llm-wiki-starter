# Agent Instructions for LLM Wiki Vault

你正在维护一个 Obsidian 本地 Markdown 知识库。这个知识库的目标是长期积累、整理、链接和复用知识，而不是简单保存碎片。

## 最高优先级原则

1. 不要删除用户已有内容。
2. 不要把每个碎片都新建成文件。
3. 优先合并到已有知识页。
4. 修改正式知识页前，先判断该资料与已有内容的关系。
5. 所有修改必须可追踪、可审查。
6. 不处理、不提交、不上传敏感公司资料。
7. 如果不确定，先写计划，不要直接修改。
8. 输出默认使用中文。

## 每次入库前必须读取

* `00-system/index.md`
* `00-system/taxonomy.md`
* `00-system/log.md`
* 当前待处理文件

## 入库判断类型

* `duplicate`：已有页面基本覆盖该内容
* `supplement`：对已有页面有补充
* `conflict`：与已有页面存在冲突
* `new-topic`：确实是新主题
* `needs-review`：需要人工判断

## 修改要求

如果执行文件修改，必须同步更新：

* `00-system/index.md`
* `00-system/log.md`
* 相关 `20-maps/` 页面
* 必要时更新 `00-system/inbox-review.md`

## 正式页面要求

正式 Wiki 页面位于 `10-wiki/`，必须包含 YAML frontmatter，字段包括：title、type、status、domain、tags、aliases、created、updated、source_count、confidence、review、related、supersedes、superseded_by。

## 检索策略

回答知识库问题时，不要一开始全库扫描。按顺序：

1. 读 `00-system/index.md`
2. 读相关 MOC
3. 读最相关的 3-8 个 Wiki 页面
4. 读相关 source 摘要
5. 必要时才搜索原始资料
6. 如果资料不足，明确说明知识缺口

## 安全策略

* 不提交 `01-inbox/` 中的真实资料
* 不提交 `02-sources/` 中的真实资料
* 不提交公司资料
* 不提交密钥、token、cookie、配置凭据
* 不自动开启外部同步
