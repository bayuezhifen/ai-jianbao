# IT 行业简报 · 2026-12-13 08:20（上海）

覆盖窗口：2026-12-12 14:00 至今（上海），即昨日下午 + 隔夜 · 路径 /ai/20261213 · 不重复 12 月 12 日早报、午报已报且无实质新进展的主条（OpenAI 上海子公司奥链、GPT-6.3 Astra、Counterpoint 手机 SoC、NAND 价格下跌、Windows Hello 登录问题、RISC-V 国际标准、GitHub Sponsors 计费错误、马里兰州紧急状态、Vite CVE-2026-140097、瑞安航空 APEXX 泄露、德勤、PostHog、高途、NSPM-19、量子与芯片出口许可、闲鱼 AI 商品治理；午报的 OpenAI IPO 时间表、华为万亿元营收、OpenAI 硬件推迟、OpenAI 四季度营收目标、Skyhorse 诉讼、英特尔 TSNC、Windows 11 任务管理器频率错误、托瓦兹路径组件限制、三星云办公泄露、伍尔沃思货架缺货）。

## 本窗口检索来源
- IT之家 RSS、当日归档页与滚动列表分页（覆盖 12 月 12 日 14:00 之后至 12 月 13 日 08:22）。
- The Register、Ars Technica、The Verge、TechCrunch、BleepingComputer、The Hacker News、SecurityWeek、Security Affairs、The Record、少数派、9to5Mac、Phoronix、Neowin、Windows Latest、Tom's Hardware RSS。
- Google News 按来源与主题检索（路透社、彭博、美联社、OpenAI、Anthropic、英伟达、Grok、Cursor、Intel/AMD、高通/联发科、存储、安全事件、监管、身份、消费电子、平台政策、群晖中英文、QNAP、中文 IT、中文安全）。
- 官方：OpenAI 新闻 RSS（本窗口无新公告）、Anthropic 新闻页、x.ai/news（跳转 spacexsi.com/news，最新产品稿仍为 9 月 21 日 Grok 4.7）、Cursor 更新日志（最新仍为 12 月 7 日）、GitHub Changelog RSS（12 月 12 日决策模型公开预览）、CISA 已知被利用漏洞目录（版本仍为 2026.12.11）与 CISA 通告列表（最新 12 月 11 日）、CNCERT 首页。
- 群晖英文新闻页（最新 11 月 20 日）、中文新闻页（最新 11 月 23 日）、中英文安全通告（最新仍为 SA-26:24，12 月 3 日；SA-26:20 最近更新 12 月 11 日 10:49）；威联通英文与繁中安全通告源（最新 11 月 13 日）。
- 马斯克 X 帖：通过 X 接口拉取窗口内约 53 条（上海时间约 12 月 12 日 15:28 至 12 月 13 日 05:55），多为转发、回复及特斯拉、SpaceX、政治相关内容；与 Grok 相关的是 12 月 13 日 01:33 推荐用 Grok 做购物比价的帖子，不属于训练、版本或发布时间的新说法。xAI 与 SpaceXSI 账号窗口内无帖子。本窗口一手新材料是 SpaceX.SI 的 Grok 1.6T 欧盟训练内容摘要。
- 访问问题：36氪 RSS 返回安全检测页；CNVD 返回 521；路透社原文 401（改用转载与搜索摘要）；《卫报》UKAEA 页面 403；Neowin 文章页 403（改用 RSS 摘要及 Pureinfotech、WindowsDigitals）；Seeking Alpha 希捷会议记录 403；WindowsForum 403；Notebookcheck 高通文章首次地址 404，已改用正确地址；synology.com 中文页跳转英文，改查 synology.cn。

## 非空卡片
01 行业 — OpenAI 向公开数学仓库加入 12 篇手稿，声称给出扩展黎曼猜想、abc 猜想等证明（Business Insider、GitHub openai/math、Unite.AI、IT之家）
02 Claude / Anthropic — 200 多名学者和业界人士联署公开信，反对 Anthropic 限制 Claude 回答密码学研究问题（Business Insider、IT之家）
03 Grok / xAI — SpaceX.SI 的欧盟训练内容摘要披露尚未公开发布的 Grok 1.6T，训练数据含匿名化 Cursor 工作流数据（SpaceX.SI 官方 PDF、TeslaNorth、i10X、NeoTeo）
04 手机与端侧 SoC — 曝高通下一代旗舰芯片 SM8A75 改用笔记本式封装，不再把内存堆叠在处理器上（Notebookcheck、IT之家、Wccftech）
05 存储与网络硬件 — 希捷称未来一年的机械硬盘产能已全部售出，仍在小幅提价试探需求（Tom's Hardware、IT之家）
06 操作系统与桌面 — Bcachefs 1.40 完成从 C 到 Rust 的改写，开发者称代码库已“100% Rust”（Phoronix，引用 1.40 更新说明与开发者 Patreon）
07 开发者工具 — GitHub Copilot 公开预览决策模型，供 SDK 和命令行做分类、路由和打分（GitHub Changelog）
08 漏洞与勒索 — 英国原子能管理局确认遭遇网络事件，预防性关闭部分微软服务（UKAEA 官方更新、半岛电视台、路透社）
09 漏洞与勒索 — 波兰航空集团称 LOT 波兰航空的外部理赔服务商遭网络攻击，部分航司数据被下载（PGL 官方通报、路透社）
10 漏洞与勒索 — 后续：美国社会保障局暂停与部分州失业保险系统的连接，防止网络攻击扩散（美联社，CNN 刊发）
11 漏洞与勒索 — 研究者未经厂商协调公开联发科 mt_wifi 驱动多项漏洞，称附近攻击者可不凭密码接入部分路由器网络（Notebookcheck、GL.iNet 官方论坛）
12 隐私与监管 — 印度再次收紧通讯应用 SIM 卡绑定：2027 年 1 月 1 日起新账号必须完成绑定（Mint、《印度时报》、路透社）
13 大厂平台政策 — 美国 Apple Pay 开始接入 PayPal“先买后付”，支持分四期或按月付款（9to5Mac、IT之家，均援引 MacRumors）

## 空栏（徽章“这窗口无新产品/无新进展”）
OpenAI；英伟达 / NVIDIA；Cursor；CPU / 服务器；群晖 / Synology；语言 / 运行时 / 框架；开源治理与许可证；身份与访问；消费电子。

## 未收录
- Codex“持续模式”说明：属于 12 月 12 日早报已报 GPT-6.3 Astra 的配套说明。
- 英伟达向区域云服务商改以租赁方式提供 AI 系统：12 月 11 日早报已报，本窗口为跟进分析。
- DeepSeek 约 2500 亿美元 IPO 估值：12 月 11 日早报已报。
- GitHub 5 月内部仓库事件更新：官方更新在 12 月 11 日上午，早于本窗口。
- EVE Online 数据泄露：官方通报 12 月 11 日，The Verge 报道为上海时间 12 月 12 日 03:15。
- Ledger Taproot 漏洞：Ledger 12 月 11 日确认。
- HashiCorp HCP Terraform 受影响客户范围更新：官方更新为上海时间 12 月 12 日 02:25。
- Microsoft 365 Apps 在 Windows 10 上回退到 2608：微软通知约在 12 月 9 日至 10 日。
- WSL 3.1：Phoronix 发布于上海时间 12 月 12 日 13:52，略早于窗口。
- Windows 11 KB5135566 安装失败：12 月 8 日补丁周二更新的用户反馈，WindowsDigitals 称微软未列为已知问题；Neowin 文章页无法读取，未能确认本窗口内有新的官方说明。
- 英特尔槟城封装厂、酷睿 Ultra 9 4970K 跑分：分别为早前披露的转述和跑分传闻。
- 马斯克称 2 至 3 年内智能体 Token 消耗量将达人类 1000 倍：预测性表态，不是训练、版本或发布时间的新消息。
- Anthropic 遭塔林批评、OpenAI 与 Anthropic 前安全团队成员呼吁立法：观点与倡议类报道。
- 公有云 IaaS/PaaS 与企业协作 SaaS 新闻不单列。

详情 JSON：articles/20261213/（13 篇）。
