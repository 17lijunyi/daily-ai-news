# 每日 AI 事件 · 2026-12-05

> 更新时间：2026-12-05 10:00（北京时间）｜收录范围：2026-12-04 10:00 ~ 2026-12-05 10:00｜摘要为自行整理，详情请以原文为准。

## 1. OpenAI 年化收入约 500 亿美元，增长停滞、低于内部目标近两成

《华尔街日报》援引消息人士称，OpenAI 截至 11 月底的年化收入约为 500 亿美元，与 9 月底基本持平，比公司内部四季度目标低近 20%，增长放缓部分归因于 GPT-6.2 上市表现不及预期。消息传出后，美股盘前芯片股普遍走低，OpenAI 未立即置评。需要说明的是，年化收入是按近期订阅与用量推算的全年口径，并非已实现的年收入。

**来源**：[TechCrunch](https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/)

## 2. 阿里巴巴开源 Qwen4-35B-A3B：35B 总参数、3B 激活、百万上下文

阿里巴巴发布 Qwen4 系列首个开源小模型 Qwen4-35B-A3B，采用原生多模态混合专家架构，总参数 350 亿、每步激活 30 亿，原生支持 100 万 token 上下文，以 Apache 2.0 协议开放权重。模型权重已上架 Hugging Face 与 ModelScope，官方称其在 Artificial Analysis 智能指数上取得 25 分，是 1500 亿参数以下模型中的最高分。Qwen4 架构混合线性注意力与稀疏注意力，长序列推理更快、缓存占用更低，量化版本可在单块 GPU 上运行。

**来源**：[Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B)

## 3. 谷歌发布医疗开放模型 MedGemma 2，覆盖服务器与离线设备

谷歌发布 MedGemma 2，称其为面向医疗 AI 开发者的最先进开放模型，基于 Gemma 4 构建，新增原生医疗工具调用与来源 grounding 能力，可在临床监督下协助查询病历、计算临床评分、引用诊疗指南。模型分两个尺寸：26B 混合专家版每次推理仅激活约 40 亿参数，适合医院服务器或私有云；E4B 轻量版则面向手机、平板与笔记本的完全离线使用。MedGemma 2 已上架 Hugging Face、Ollama 等平台，谷歌称初代 MedGemma 在 18 个月内下载量已超 1000 万次。

**来源**：[Google Blog](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)

## 4. Anthropic 发布 Terraform provider 公开测试版，Claude 资源可按代码管理

Anthropic 发布官方 Terraform provider 公开测试版（v0.1.0），团队可用 Terraform 配置文件管理 Claude 组织资源与 Claude Managed Agents：工作区、成员、服务账号、密钥，以及智能体、环境、保险库、Skills 与记忆库等，均可像基础设施一样做版本控制与评审。provider 通过 Terraform Registry 以 anthropics/anthropic 地址安装，需 Terraform 1.0 以上版本与 ant CLI，测试期间资源类型与参数仍可能变更。Anthropic 提醒，务必只从官方地址安装，第三方地址的 provider 可能读取企业凭证。

**来源**：[GitHub](https://github.com/anthropics/terraform-provider-anthropic)

## 5. Claude 个人理财功能向美国全部 Pro、Max 与 Ultra 用户开放测试版

Anthropic 宣布，Claude 的个人理财功能已向美国全部 Pro、Max 与 Ultra 订阅用户开放测试版，用户可连接自己选择的银行与信用卡账户，用日常语言查询余额、交易与支出构成。该功能为只读访问，Claude 不能转账、理财或投资，账户通过 Plaid 连接，Claude 看不到银行密码，理财中心内的对话不用于模型训练。Anthropic 表示，这是 Claude 向协助处理更大金额决策迈出的第一步，未来希望与持牌专业机构合作。

**来源**：[Claude](https://claude.com/resources/articles/introducing-personal-finance-in-claude)

