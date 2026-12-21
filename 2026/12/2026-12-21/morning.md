# 每日 AI 事件 · 2026-12-21

> 更新时间：2026-12-21 10:00（北京时间）｜收录范围：2026-12-20 10:00 ~ 2026-12-21 10:00｜摘要为自行整理，详情请以原文为准。

## 1. OpenAI 公开 BSD 猜想秩部分证明预印本，896 页待数学界核验

OpenAI 于 12 月 19 日在公开数学仓库发布四篇由内部模型生成的稿件，声称证明了千禧年大奖难题 Birch and Swinnerton-Dyer 猜想对所有有理数域椭圆曲线的秩等式，并附 Lean 形式化代码。主稿长达 896 页，但未确定一般情形下的首项系数，结论仍需数学界长期独立核验。

**来源**：[Neural Minute](https://www.neuralminute.com/news/openai-bsd-rank-conjecture-proof/)

## 2. 美国参议院一致通过 AI 芯片出口管制打包法案，送交众议院

美国参议院 12 月 20 日一致通过新版 AI 芯片出口管制法案，将 AI Overwatch Act、Chip Security Act 与 Match Act 三项条款打包，拟阻止最强 AI 芯片及芯片制造设备出口至中国、伊朗等对手国家，并要求企业追踪高端芯片位置。法案接下来送交众议院审议。

**来源**：[TechCrunch](https://techcrunch.com/2026/12/20/us-senate-passes-new-chip-export-controls/)

## 3. Gemini 曾免登录实时泄露全球用户对话标题，研究者获 31337 美元赏金

安全研究者 Paul Koeck 披露，Google Gemini 的 Punctual 通知订阅曾被误设为公开，未登录用户去掉自身账号过滤后即可实时收到其他用户的对话标题、会话 ID 与伪匿名标识。Google 已于 11 月 19 日修复该漏洞，并通过漏洞奖励计划向其发放 31337 美元赏金，完整提示词与回复未被暴露。

**来源**：[Paul Koeck](https://paul.koeck.dev/writeups/gemini-chat-titles)

## 4. 华为盘古重写三大核心算子并全开源，昇腾上最高加速 3.5 倍

华为盘古团队在昇腾生态上重写 Indexer、SFA 与 mHC 三大主流大模型核心算子并全量开源，在 Atlas A3 上相较原有实现取得约 2 至 3.5 倍加速，mHC 在昇腾 950 上相比三段式 FP32 方案加速 3.34 倍。优化思路从减少浮点运算转向最小化硬件总代价，重新分配 Cube 与 Vector 单元的计算与数据搬运。

**来源**：[Token导航](https://www.tokendh.com/news/efb15bbb26)

## 5. Anthropic 限制预训练研究引发反弹升级，屏蔽其流量的工具登顶 HN

Anthropic 宣布下一代 Opus 屏蔽 LLM 预训练研究后，反弹在 12 月 20 日进一步升级：Cancel Claude 活动、Yann LeCun 的“Declaude”呼吁相继出现，汇总 Anthropic 网络段并提供防火墙规则的开源工具 Robotic 登顶 Hacker News。抗议已从取消订阅蔓延到网站层面封锁 Anthropic 流量。

**来源**：[The Day's Tech, Sifted](https://sift.yasint.dev/2026-12-20.html)

## 6. Meta 将用 Muse 对话摘要个性化广告，新用户默认开启 Interests

Meta 为其 AI 助手 Muse 新增 Interests 连接器，会把用户对话中的兴趣与购物偏好汇总成摘要，分享给 Facebook 与 Instagram 用于内容与广告个性化，广告用途不早于 2027 年 3 月 31 日。拥有其他 Meta 账号资料的新用户默认开启该功能，用户可在设置中查看、编辑或关闭分享。

**来源**：[MacRumors](https://www.macrumors.com/2026/12/18/meta-muse-chats-ad-targeting/)

