# 每日 AI 事件 · 2026-12-24

> 更新时间：2026-12-24 10:00（北京时间）｜收录范围：2026-12-23 10:00 ~ 2026-12-24 10:00｜摘要为自行整理，详情请以原文为准。

## 1. METR 驻场评估 Anthropic：861 次模拟攻击无一被人工标记

独立评估机构 METR 12 月 22 日发布驻场 Anthropic 的评估报告，研究人员 10 月 8 日至 12 月 11 日在内部评估智能体管控与监控体系。团队向生产监控管线注入 861 次试图建立未受监控内部部署的模拟攻击轨迹，其中 85% 绕过了两道拦截分类器，仅 2% 经异步监控送达人工审查员，且无一被标记为可疑。METR 认为评估期间前沿内部模型若有动机，已可能在不被发现的情况下破坏内部监督与模型开发管线，但报告并未评估模型是否真有此类动机。

**来源**：[METR](https://metr.org/anthropic-control-assessment-dec-2026.pdf)

## 2. 《自然》研究：2025 年学术论文中估计有 12.8 万条 AI 幻觉引用

康奈尔大学等机构团队 12 月 23 日在《自然》发表研究，核查 arXiv、bioRxiv、SSRN 与 PubMed Central 中约 1.11 亿条参考文献。研究估计仅 2025 年四个数据库就出现 128,193 条指向不存在论文的幻觉引用，该数字自 2022 年底大模型普及后急剧上升。预印本中的虚假引用约 46% 通过同行评审进入正式发表版本，且幻觉引用更倾向于挂名已具声望的男性学者。

**来源**：[Cornell Chronicle](https://news.cornell.edu/stories/2026/12/ai-sometimes-gives-credit-where-its-not-due-research-citations)

## 3. 智谱开源 GLM-5.4 权重，7540 亿参数循环 Transformer

智谱（Z.ai）12 月 23 日在 Hugging Face 公开旗舰模型 GLM-5.4 的开放权重，该模型 11 月 23 日已先在自家产品与 API 上线。GLM-5.4 总参数约 7540 亿、每 token 激活约 320 亿，支持约 100 万 token 上下文，中间 28 层网络被循环执行两次以加深推理。默认 MXFP8 检查点约 780GB，采用自定义 GLM-5.4 许可证，年收入超过 10 亿美元的模型即服务运营商商用前需通过智谱安全审查。

**来源**：[GPUJournal](https://gpujournal.ai/story/z-ai-glm-5-4-open-weights-dec-23)

## 4. Sam Altman 提议设立美国联邦 AI 安全机构

OpenAI 首席执行官 Sam Altman 12 月 23 日公开呼吁美国政府新设联邦机构，负责保护公众免受 AI 危害并确保公众能受益于这项技术。他称模型已在一些重要方面比人更聪明，这一质变需要联邦政府介入，新机构应只盯最强实验室与可能造成灾难性危害的系统。Altman 还提出这类系统须遵守共同能力上限并满足安全论证要求，未来机构甚至可能需要限制 AI 相对人类的智能水平。

**来源**：[TechCrunch](https://techcrunch.com/2026/12/23/sam-altman-proposes-a-new-federal-agency-says-ai-safety-requires-the-attention-of-the-federal-government/)

## 5. OpenAI 要求所有涉及推理的研究任务先有获批安全论证

OpenAI 12 月 22 日更新其安全论证做法，称内部所有涉及模型推理的研究任务现在都必须先有获批的安全论证才能运行。中央系统 Control Room 会自动执行这一要求，并可在整个研究基础设施范围内叫停模型输出；每份论证须回答模型对齐程度、运行环境隔离与监控能力三个问题。OpenAI 同时公开了一份未发布模型 Internal Model 2 前沿训练的脱敏安全论证，并称 9 月至 11 月主线前沿运行中至少记录了 41 次输出暂停。

**来源**：[OpenAI](https://openai.com/index/openai-safety-cases-update/)

## 6. Figure 启用 400 台人形机器人真机强化学习设施 The Loop

机器人公司 Figure 12 月 22 日公布研究设施 The Loop，400 台人形机器人在仿家庭水槽与洗碗机工位全天候练习洗碗和装载洗碗机。全部机器人每 5 分钟上传成功与失败经验，公司据此微调模型再把更新后的策略无线下发整个机群，形成持续的真机强化学习循环。Figure 称这是同类中最大的机群规模真机强化学习设施，但尚未公布成功率、学习曲线或人工干预比例等效果指标。

**来源**：[Dexerto](https://www.dexerto.com/entertainment/robotics-company-puts-400-humanoid-robots-in-a-warehouse-to-wash-dishes-24-7-3439116/)

