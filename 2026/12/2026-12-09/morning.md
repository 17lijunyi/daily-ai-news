# 每日 AI 事件 · 2026-12-09

> 更新时间：2026-12-09 10:00（北京时间）｜收录范围：2026-12-08 10:00 ~ 2026-12-09 10:00｜摘要为自行整理，详情请以原文为准。

## 1. OpenAI 与 Anthropic 公开前沿模型“速度表”，却难就何时“刹车”达成共识

法新社 12 月 8 日报道，OpenAI 与 Anthropic 首次公开了各自模型的预训练损失曲线等进展数据，被比作前沿 AI 的“速度表”，但双方对衡量单位与何时放缓开发的阈值各执一词：Anthropic 认为 OpenAI 以困惑度为核心的指标容易被操纵，且两家测算方法不同、数字无法直接比较。两家实验室此前都曾因安全事件短暂放缓训练，OpenAI 暂停了 8、9 月的部分训练，Anthropic 则把下一轮训练推迟到明年 1 月，但双方都没有停止发布模型；谷歌尚未披露任何同类指标。

**来源**：[TechXplore（法新社）](https://techxplore.com/news/2026-12-openai-anthropic-unveil-ai-speedometers.html)

## 2. 《纽约时报》起诉 SpaceXAI，指控 Grok 用其版权作品训练

《纽约时报》12 月 8 日向美国旧金山联邦法院起诉 SpaceXAI，指控其在未经许可的情况下用该报的版权作品训练并运行聊天机器人 Grok。诉状称，生成式 AI 与独立新闻并非互斥，Grok 提供新闻类服务恰恰依赖复制人类记者创作的原创内容；该报此前已对 OpenAI、微软与 Perplexity 提起类似诉讼。SpaceXAI 尚未作出回应。

**来源**：[TechCrunch](https://techcrunch.com/2026/12/08/the-new-york-times-sues-spacexai-for-allegedly-training-grok-on-its-copyrighted-work/)

## 3. Anthropic 发文拆解智能体“脚手架”反模式，Claude Code 系统提示词已砍超 80%

Anthropic 12 月 8 日在 claude.dev 发表《Unhobbling agent harnesses》，指出随着模型变强，过去为弥补模型短板加上的提示词与流程结构反而成了负担：在换用 Opus 5 与 Fable 5 系列模型后，Claude Code 团队删掉了 80% 以上的系统提示词，编码评测成绩没有可测量的下降。文章列出 9 类反模式，并随附 harness-audit 与 prompt-audit 两条审计命令，帮开发者找出为旧模型写的脚手架。

**来源**：[Anthropic（claude.dev）](https://claude.dev/blog/unhobbling-agent-harnesses)

## 4. Meta 发布 Muse Ember 1.1，小模型降价 30%，每任务成本约减半

Meta 12 月 8 日发布 Muse Ember 1.1，这是其最小的 Muse 模型的新版本，面向智能体内的重复性工作：输入与输出价格各降 30%，缓存输入降价 50%，并取消了长上下文附加费，Meta 称每任务成本约为上一代的一半。在 Artificial Analysis 指数上，Ember 1.1 得分 41 分，高于上一代的 36 分，但独立测试也发现其幻觉率从 17.4% 升至 24.2%。新模型即日起在 Muse Code 与 Meta Model API 上线，12 月 15 日前免费。

**来源**：[Meta（研究博客）](https://research.meta.ai/blog/muse-ember-1-1)

## 5. OpenAI 披露 Performance Factory，Codex 智能体三个多月排查 1700 多起 ChatGPT 性能回退

据 InfoQ 12 月 8 日报道，OpenAI 披露了内部系统 Performance Factory：ChatGPT 出现性能告警后，云端 Codex 智能体会自动展开调查、定位根因、提交修复方案，并在上线后验证性能是否恢复基线，工程师保留对修复的审核权。该系统的回归工作流运行三个多月来，已跟踪 1700 多起调查、找到 600 多个根因；人工抽查 100 条根因建议，70% 被评为准确。

**来源**：[InfoQ](https://www.infoq.com/news/2026/12/openai-performance-factory/)

## 6. 谷歌将 Gemini Decisions API 各付费档限速提高至原来的三倍

据 The New Stack 12 月 8 日报道，谷歌已把 Gemini Decisions API 各付费档的调用限速提高到原来的三倍。此前有开发者反映，Tier 1 的限速把一套 52 秒的评测拉长到 15 分钟，谷歌 DeepMind 的 Logan Kilpatrick 随后在 X 上承诺放宽额度。新限速覆盖全部付费档，其他 Gemini 模型的限速不变。

**来源**：[The New Stack](https://thenewstack.io/gemini-decisions-limit-triples/)

