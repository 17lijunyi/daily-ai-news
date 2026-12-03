# 每日 AI 事件 · 2026-12-03

> 更新时间：2026-12-03 10:00（北京时间）｜收录范围：2026-12-02 10:00 ~ 2026-12-03 10:00｜摘要为自行整理，详情请以原文为准。

## 1. 亚马逊发布首款开放权重模型 Ergo，1.1 万亿参数主打智能体编码

亚马逊在 AWS re:Invent 上发布了开放权重模型 Ergo，总参数 1.1 万亿、每次推理激活 550 亿参数，专为智能体编码和多步复杂任务设计，权重已上架 Hugging Face，可下载自托管和商用。亚马逊称 Ergo 在全部 7 项编码基准上位列美国开放权重模型第一，内部测试中比上一代闭源模型更快更便宜；配套发布的 Trainium3SR 推理系统让 Ergo 的输出速度最高达到每秒 2200 个 token，约为现有 Trainium3 芯片的 5 倍。

**来源**：[GeekWire](https://www.geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system/)

## 2. OpenAI 把 Dots 助手下放给 ChatGPT Plus，20 美元档也能用上常驻智能体

OpenAI 宣布 12 月 2 日起把 9 月首发的常驻智能体 Dots 推向全球 ChatGPT Plus 用户，月费从此前的 100 美元 Pro 档降至 20 美元，同时覆盖欧洲经济区、英国和瑞士。Dots 拥有独立的虚拟电脑，可在对话间隙持续工作，调用 Slack、Gmail、Google Drive 等上万个插件，还能通过 1Password 代用户登录网站、通过 ChatGPT Wallet 代为购物；新上线的活动视图可随时查看或叫停正在执行的任务，未来 Dots 还将拥有自己的邮箱地址。

**来源**：[TechCrunch](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/)

## 3. 谷歌发布 Gemini 4 Live 与实时翻译，语音首响快三倍多

谷歌发布实时音频模型 Gemini 4 Live 和 Gemini 4 Live Translate，首音延迟从 1 秒以上降至 0.39 秒，比前代 Gemini 3.8 Live 快三倍以上，并新增主动视频、自定义语音复制和实时视觉回应等能力。Live Translate 则把 70 多种语言的实时翻译启动时间从 3 秒以上压缩到 2 秒以内，翻译准确度提升并支持自动回声消除；两个模型即日起在 Gemini 应用、Google 翻译和 Google Meet 上线，12 月 10 日上市的谷歌智能眼镜也将搭载。

**来源**：[The Decoder](https://the-decoder.com/google-launches-real-time-audio-models-gemini-4-live-and-gemini-4-live-translate/)

## 4. 英伟达联手 SpaceX 把算力送上轨道，发布太空计算平台 Kyber Galaxy

英伟达在 GTC 华盛顿站宣布与 SpaceX 联合设计的太空计算平台 Kyber Galaxy，把 Vera Rubin NVL72 系统（72 颗 Rubin GPU 加 36 颗 Vera CPU）压缩进抗辐射、低释气的太空级紧凑设计，算力密度与地面版相当、体积约三分之一。首批系统将搭载 SpaceX 的 Starmind 轨道数据中心卫星，利用太阳能供电和辐射散热在轨处理地球观测数据，支撑灾害响应、气候监测和地理空间研究；平台同时开放 GeoNeMo 等工具，供开发者构建地理空间基础模型与智能体。

**来源**：[NVIDIA 新闻中心](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)

## 5. 黄仁勋在国会闭门质询中承认：部分英伟达芯片被转运至中国

英伟达 CEO 黄仁勋在 12 月 1 日长达 11 小时的国会闭门质询中承认，部分英伟达 AI 芯片确实被转运到了中国，推翻了他此前多次公开否认存在芯片走私的说法。众议院外交事务委员会民主党领袖格雷格·米克斯表示，黄仁勋是在宣誓后作出这一承认；质询还涉及与涉嫌中国情报人员有关联的云服务商 Megaspeed，以及黄仁勋与该公司前高管的私人关系。黄仁勋定于 12 月 3 日再赴参议院公开作证，英伟达股价在消息后应声下跌。

**来源**：[Engadget](https://www.engadget.com/2333270/jensen-huang-admits-nvidia-ai-chips-were-shipped-to-china/)

## 6. Anthropic：Claude 智能体审代码找回 11 个历史逻辑漏洞，胜过模糊测试

Anthropic 发布研究称，让 Claude 在标准智能体编程环境中直接审读代码，无提示找回了 21 个历史逻辑漏洞中的 11 个，而基于大模型的模糊测试和符号执行在同样条件下一个也没找回。研究还用同一方法在 Caliptra、macOS、eBPF 和 Rust 编译器中发现了此前未公开的漏洞，包括一个已修复的 macOS 特权提升漏洞 CVE-2026-43783。Anthropic 认为，关键不在于堆更复杂的发现引擎，而在于给模型足够的自由去理解代码意图并自主选择工具。

**来源**：[Anthropic](https://www.anthropic.com/research/finding-logic-bugs)

