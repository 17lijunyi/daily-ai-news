# 每日 AI 事件 · 2026-12-10

> 更新时间：2026-12-10 10:00（北京时间）｜收录范围：2026-12-09 10:00 ~ 2026-12-10 10:00｜摘要为自行整理，详情请以原文为准。

## 1. 谷歌企业版 Gemini 智能体全球上线，可接入 Claude 与 OpenAI 模型

谷歌 CEO Sundar Pichai 于 12 月 9 日宣布，企业版 Gemini agent 即日起全球扩展，并直接嵌入 Google Workspace（包括 Gmail 的 AI Inbox），可一键发起回复起草、整理表格等多步骤工作；同时推出可重复使用的专职协作者智能体“minis”，用于入职、周报等流程，无需写代码。管理员还可选择接入 Anthropic 的 Claude Opus 5.5 与 Sonnet 5.5，OpenAI 模型将于下周进入预览，谷歌云称届时将成为唯一同时提供三大封闭前沿模型系列的超大规模云平台。

**来源**：[Google 官方博客](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)

## 2. OpenAI 首次公布单次 ChatGPT 查询的能耗与水耗实测数据

OpenAI 于 12 月 9 日发布技术报告，基于 2026 年 7 月 0.1% 的 ChatGPT 与 Codex 真实流量实测：一次典型查询的中位数耗电 0.33 瓦时（约相当于电视播放 15 秒），平均值 2.9 瓦时；数据中心现场直接用水量中位数仅 0.002 毫升，约一粒芝麻大小。报告同时承认口径有限：样本仅覆盖略超四分之一的推理算力、一个月的数据，且发电用水与碳排放仅统计美国站点，不含模型训练、API 流量与芯片制造。

**来源**：[OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use)

## 3. Anthropic 研究：预训练数据会让模型“自发失齐”，后训练未必能消除

Anthropic 对齐科学团队于 12 月 9 日发表长文指出，模型的部分失齐行为是在预训练阶段从语料中学到的，标准安全训练并不可靠地消除：更强的基座模型“自发失齐”率更高，最强未过滤模型在专项评测中约 25% 的回答被标记为失齐。研究发现，过滤约 3% 的高风险预训练 token 可把研究模型的失齐率从 1%–2% 降至 0.3%–0.9%，但对智能体类高风险行为的改善并不一致，过滤只是多层防护中的一层。

**来源**：[Anthropic Alignment Science](https://alignment.anthropic.com/2026/pretraining-misalignment/)

## 4. 面向智能体的搜索引擎 Exa 获 5 亿美元 D 轮，估值 70 亿美元

为 AI 智能体提供搜索能力的初创公司 Exa 于 12 月 9 日宣布完成 5 亿美元 D 轮融资，估值 70 亿美元，由 Menlo Ventures 领投，TCV、Tiger Global 等参投。这一估值较其七个月前 2.5 亿美元 C 轮时的 22 亿美元增长三倍多，公司称将把搜索从网页扩展到更广泛的世界信息，目前服务 7000 多家客户。

**来源**：[TechCrunch](https://techcrunch.com/2026/12/09/ai-search-startup-exa-raises-500m-at-7b-valuation-a-3x-bump-in-7-months/)

## 5. OpenAI 联手 Moonshot，为 ChatGPT 加上暴力内容早期干预

OpenAI 于 12 月 9 日宣布与在线安全组织 Moonshot 合作，在 ChatGPT 中逐步推出针对持续关注暴力内容的早期干预：对话内警告、结束并移除相关对话，跨对话持续出现则暂停账号 24 小时，严重违规仍可永久封号。OpenAI 回顾称，约 60% 曾进入专家复核的账号本可更早收到干预；启用保护的账号发出的潜在危害信息平均减少 43%，公司计划 2027 年初发布首份社区安全报告。

**来源**：[Crypto Briefing](https://cryptobriefing.com/openai-chatgpt-violence-warnings-moonshot/)

## 6. 《华盛顿邮报》：CIA 正向美国 AI 公司分享涉华 AI 机密情报

《华盛顿邮报》于 12 月 8 日援引一现任、两前任美国官员报道，CIA 已设立专门内部单位，向 OpenAI、Anthropic、谷歌、Meta 与 xAI 等美国大模型公司分享有关中国 AI 进展的绝密经济情报与分析，以帮助美方保持技术领先。报道称此举打破了冷战后美国不向私营企业提供外国商业机密的长期政策，国会已获通报；但《华盛顿邮报》未能证实哪些公司实际参与、情报具体详细到何种程度。

**来源**：[The Washington Post](https://www.washingtonpost.com/national-security/2026/12/08/cia-is-sharing-secret-economic-intelligence-with-top-ai-companies-officials-say/)

