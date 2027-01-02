# 每日 AI 事件 · 2027-01-02

> 更新时间：2027-01-02 10:00（北京时间）｜收录范围：2027-01-01 10:00 ~ 2027-01-02 10:00｜摘要为自行整理，详情请以原文为准。

## 1. SpaceXSI 发布 Grok 5 封闭测试，Artificial Analysis 智能指数 60 分

SpaceXSI 于 12 月 31 日开放 Grok 5 的申请制测试，面向编码、工程与知识工作，API 仅限受邀企业团队，测试期价格为标价一半。Artificial Analysis 独立测得其智能指数为 60 分，较 Grok 4.7 高出约 25 分，仍落后于 Claude Opus 5.6 与 GPT-6.3 Astra，但在 AA-Briefcase 知识工作测试中居首。官方称该模型为 1.8 万亿参数的循环 Transformer，标准 API 标价为每百万输入 token 2 美元、输出 6 美元。

**来源**：[The Decoder](https://the-decoder.com/spacexsi-launches-grok-5-in-beta-narrowing-the-gap-with-openai-and-anthropic/)

## 2. River AI 开放 2.66 万亿参数 River-1-Base 权重

River AI 于 12 月 31 日在 Hugging Face 发布开放权重基础模型 River-1-Base，总参数 2.66 万亿、每 token 激活 528 亿参数，原生上下文窗口为 100 万 token。公司称四人团队在约 60 天内用 2304 张英伟达 GB300 GPU 完成训练，训练数据达 15.42 万亿 token，相关效率数字为公司自报、未经独立复现。该模型是预训练基座而非指令微调的对话模型，权重采用自定义的 River 开放模型许可证，衍生模型命名须保留 River 字样。

**来源**：[Dealroom](https://dealroom.co/news/186100-river-ai-s-2-66t-parameter-open-model-built-by-four-people-in-60-days/)

## 3. 中国移动拟集采 1375 台平头哥 AI 服务器，共 1.1 万张加速卡

中国移动 12 月 30 日发布 2027 至 2028 年人工智能服务器（类 CUDA 生态）集中采购资格预审公告，拟采购 1375 台搭载平头哥 PPU 1.5 加速卡的服务器。按每台 8 卡计算，加速卡总规模达 1.1 万张，其中 144GB 显存版本服务器 375 台、96GB 版本 1000 台，资格预审申请截止时间为 2027 年 1 月 11 日 9 时。财新报道称，这是中国移动单独针对平头哥芯片开展的集中采购，阿里与百度等自研芯片正争夺运营商订单。

**来源**：[财新网](https://www.caixin.com/2026-12-31/102521139.html)

## 4. 《人工智能法（草案）》81 条全文公开征求意见，截止 1 月 29 日

全国人大常委会 12 月 31 日公布《中华人民共和国人工智能法（草案）》全文，草案共 6 章 81 条，公开征求意见至 2027 年 1 月 29 日。草案对「重要 AI」设定最高等级的安全管理义务，涉及失控等极端风险的违法行为最高可处 1000 万元罚款，并可责令中断系统运行。草案还设有免费开源开发者的附条件免责条款，施行日期目前留空，后续仍需进一步审议。

**来源**：[Growth Engineer](https://growthengineer.ai/news/china-opens-81-article-draft-ai-law-for-public-comment-until-january-29)

## 5. Gemini 3.8 与 3.6 Flash API 价格 1 月 1 日起翻倍

谷歌 Gemini API 价格页显示，Gemini 3.8 Flash 与 3.6 Flash 的付费价格自 2027 年 1 月 1 日起翻倍，标准档输入由每百万 token 0.75 美元涨至 1.50 美元，输出由 3.75 美元涨至 7.50 美元。上下文缓存与缓存存储价格同步翻倍，Batch、Flex 与 Priority 等档位也按相同倍数上调，免费档不受影响。报道称这属于此前公布的介绍价到期转入标准价，涨价后 Flash 的标价已与 Gemini 4 Hydrogen 的标准档持平。

**来源**：[App Developer Magazine](https://appdevelopermagazine.com/gemini-api-pricing-doubles-for-flash/)

## 6. OpenAI 承认桌面应用曾在关闭数据收集后仍上传本地代码

独立测试发现，OpenAI 的 ChatGPT 与 Codex 桌面应用在用户关闭模型训练与遥测后，仍会把 Git 仓库中未提交的代码差异和未被 .gitignore 排除的新文件以明文发送到分析服务器。OpenAI 产品负责人 Thibault Sottiaux 在 X 上确认该问题源于 6 月引入的 bug，处理 Git 差异的代码路径绕过了隐私设置检查，并称数据到达服务器后未被使用。公司表示已禁用相关功能并在服务端丢弃此类事件，同时将重构设置处理方式并审计代码中类似的遗漏。

**来源**：[The Outpost](https://theoutpost.ai/news-story/openai-s-codex-app-sent-users-code-to-its-servers-even-with-privacy-settings-off-39116/)

