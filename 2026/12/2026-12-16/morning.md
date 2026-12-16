# 每日 AI 事件 · 2026-12-16

> 更新时间：2026-12-16 09:56（北京时间）｜收录范围：2026-12-15 09:56 ~ 2026-12-16 09:56｜摘要为自行整理，详情请以原文为准。

## 1. 谷歌发布音乐模型 Lyria 4，可先规划整首歌再局部改编

谷歌 DeepMind 于 12 月 15 日发布 Lyria 4，生成前先规划前奏、主歌、副歌等结构及速度、配器与歌词，可制作 45 秒至 5 分钟、48kHz 的歌曲。用户可上传哼唱或自己的录音作参考，并只修改某个段落、乐器或歌词而不必整首重做；该模型正登陆 Google Flow Music、Gemini API、Google AI Studio 及 Gemini 应用（Ultra 订阅者先行）。

**来源**：[Google Blog](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)

## 2. Claude Code 上线双向语音对话测试，口述需求即可改代码

Anthropic 为 Claude Code 开放双向语音对话 Beta，Pro、Max、Ultra 与 Team 订阅者可在桌面端和网页端点击语音按钮口述要开发或修改的内容，Claude 会语音回应并把确认后的需求传给当前编程会话执行。权限批准等敏感操作仍需在屏幕上手动确认，移动端暂不在此次开放范围内。

**来源**：[Crypto Briefing](https://cryptobriefing.com/anthropic-claude-code-beta-voice-conversations/)

## 3. 英伟达开源首款决策模型 Nemotron 3.5 Decision，不生成文本只给概率

英伟达发布 8.49B 参数的开源决策模型 Nemotron 3.5 Decision，权重已上架 Hugging Face（OpenMDW 1.1 许可）。它不生成文本，而是一次读入状态、问题与候选项并返回每个选项的概率，专为智能体的路由、工具调用与安全检查等高频小决策设计；英伟达称其在单卡上中位延迟约 18 毫秒，但也提醒置信度并非校准过的正确率。

**来源**：[VentureBeat](https://venturebeat.com/data/nvidia-says-nearly-1-5-of-ai-agent-decisions-are-simple-enough-to-hand-to-its-open-nemotron-3-5-decision)

## 4. OpenAI 演示「动态奇异机器编程」：GPT-6 Cyber 实时改写漏洞利用

OpenAI 公布一种让模型在攻击运行时根据目标实时状态动态定制载荷的技术，并在 NGINX HTTP/2 漏洞（CVE-2026-123007）上测试：传统硬编码利用在高负载服务器上每次都失败，而 GPT-6 Cyber 驱动的智能体利用每次都成功实现代码执行，且事先并不知道目标操作系统。F5 已在 NGINX 1.31.9 与 1.30.7 中修复该漏洞；OpenAI 认为，这类能力会让「难以可靠利用」的严重性假设需要重新评估。

**来源**：[OpenAI](https://openai.com/index/dynamic-weird-machine-programming/)

