# 每日 AI 事件 · 2026-12-28

> 更新时间：2026-12-28 10:02（北京时间）｜收录范围：2026-12-27 ~ 2026-12-28｜摘要为自行整理，详情请以原文为准。

## 1. 谷歌 DeepMind 为 Gemini 上线密码分析护栏，禁止协助破解常用加密

谷歌 DeepMind 12 月 27 日宣布，已开始为最新 Gemini 模型 Carbon 与 Neon 部署专门的密码分析护栏，防止模型被用于破解广泛使用的加密方案、削弱其数学硬度假设，或缩小影响密码学的计算复杂度类别差距。谷歌还将更新《生成式 AI 禁止使用政策》，明确禁止用其模型降低常用加密的安全性。防御方仍可使用 Gemini 迁移到后量子密码、用密码库加固软件和做安全审查，DeepMind 承认护栏偶尔可能造成不必要的拒绝。

**来源**：[Reuters](https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/)

## 2. 全国人大常委会开始审议人工智能法草案，条文尚未公布

十四届全国人大常委会第二十六次会议 12 月 28 日至 31 日在北京举行，议程包括审议国务院提请的人工智能法草案，这是中国首部全国性人工智能专门法律草案首次进入常委会审议。草案全文尚未公开，适用范围、罚则与施行时间外界还看不到，官员将在会上说明起草过程与主要内容。按《立法法》，列入常委会会议议程的法律案一般经三次审议后才交付表决，一审后通常会公布草案征求意见。

**来源**：[Capital Times](https://capitaltimes.asia/tech/ai/china-draft-ai-law-npc-december-session-data-rules/)

## 3. SK 海力士提前量产 HBM4E，8 层堆叠 32GB 规格先行

SK 海力士 12 月 27 日宣布已完成下一代 AI 高带宽内存 HBM4E 的开发并开始量产，首批为 8 层堆叠、单颗 32GB 的规格，比原先信号的 2027 年时间表提前。该产品由八颗 32Gb DRAM 芯片垂直堆叠而成，公司称每引脚速度超过 16Gbps、能效比上一代 HBM4 提升 20% 以上。SK 海力士表示提前量产可向多家全球客户供应量产级样品用于验证，但尚未公布客户名单与正式出货时间。

**来源**：[GuruFocus / PR Newswire](https://www.gurufocus.com/news/9272773/sk-hynix-completes-development-and-begins-mass-production-of-hbm4e)

## 4. DeepSeek Harness 发布 0.4.0-rc.1，新增会话全文搜索与分任务辅助模型

DeepSeek 于北京时间 12 月 27 日凌晨在 GitHub 发布开源智能体框架 DeepSeek Harness 的 v0.4.0-rc.1，这是 0.4 系列的第一个候选版，仍标记为预发布而非稳定版。新版可在侧边栏全文搜索会话标题、消息正文、思考内容与工具调用记录，并允许标题生成、翻译、时间线与自动审查等辅助任务各用不同模型。工作区也改为可挂载多个本地目录，但发布说明包含面向开发者的迁移变更，升级前需先看说明。

**来源**：[KnowFlowHub](https://www.knowflowhub.com/en/content/news/2026-12-27/deepseek-harness-040-rc1-session-search-aux-models-2026-12-27)

## 5. 蚂蚁 inclusionAI 开源 Uni-Merge，免训练合并 10 个专家模型

蚂蚁集团旗下 inclusionAI 12 月 27 日发布 Uni-Merge-Qwen4-35B-A3B-General-10in1，以 Apache-2.0 许可开源，将 10 个基于 Qwen4-35B-A3B 的专家微调模型合并为单个检查点，其中包括 3 个完整权重与 7 个 LoRA 或手术式适配器。官方称该合并采用 CalibFlow 方法，无需重新训练且不增加推理开销，模型卡自报 19 项核心基准平均分由基座的 75.13% 提升至 77.64%。同日还发布了官方 GGUF 量化权重与免训练模型合并工具包，相关分数为发布方自测、尚无独立评测。

**来源**：[GitHub / inclusionAI](https://github.com/inclusionAI/Uni-merge)

## 6. Perplexity 称其编程 harness 九天处理 2 万亿 token，半数来自最后一天

Perplexity 首席执行官 Aravind Srinivas 12 月 27 日称，公司多模型、多智能体编程 harness 上线九天已跨过 2 万亿 token，统计涵盖 Mac 应用、Windows 应用与命令行界面，其中最近 1 万亿来自最后一天。该产品 Perplexity for Engineering 于 12 月 17 日上线，可在同一环境运行前沿模型与开源权重模型，并让多个模型在开拉取请求前共同检查同一份代码差异。Perplexity 未公布开发者数量、任务数量或统计口径，假期赠送的额度也使这段用量并非纯付费需求的干净样本。

**来源**：[MonoScoops](https://review.monoscoops.com/story/perplexity-coding-harness-tokens-engineering-launch-42abd3c6/)

