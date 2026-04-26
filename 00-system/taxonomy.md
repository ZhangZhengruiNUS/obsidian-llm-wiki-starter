# Taxonomy

本文件定义知识库的分类、标签、类型和状态规范。

## type

* source：原始资料摘要页
* concept：概念页
* entity：工具、人物、公司、项目页
* method：方法论或流程页
* comparison：对比页
* question：长期问题页
* synthesis：综合分析页
* moc：主题导航页

## status

* inbox：未处理
* processed：已处理
* evergreen：长期维护
* draft：草稿
* needs-review：需要人工确认
* deprecated：已过时
* archived：归档

## confidence

* low：低置信度，需要复核
* medium：中等置信度
* high：高置信度

## 标签规范

推荐标签结构：

* domain/ai/llm
* domain/pkm/obsidian
* domain/software/engineering
* type/source
* type/concept
* type/entity
* type/method
* status/inbox
* status/review
* source/web
* source/video
* source/chat
* source/document

## 命名规范

* 文件名使用中文或英文均可，但要稳定。
* 概念页用名词，例如 `Embedding.md`。
* 方法页用动宾结构，例如 `构建本地知识库.md`。
* 对比页用 `A vs B.md`。
* MOC 页面用 `MOC - 主题.md`。
* 原始资料摘要页用 `YYYY-MM-DD - 标题.md`。

## 合并优先级

1. 短 chat 优先合并到已有 concept / question。
2. 工具信息优先合并到 entity。
3. 操作流程优先合并到 method。
4. 多来源观点汇总优先进入 synthesis。
5. 只有主题足够长期重要时才新建页面。
