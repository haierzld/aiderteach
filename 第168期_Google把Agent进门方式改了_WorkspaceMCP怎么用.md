# Google 把 Agent 进门方式改了：Workspace MCP 怎么用

![Google Workspace MCP 进门方式](images/第168期/168_01_封面.jpg)

## 一、一句话事实

11 月 24 日，Google 宣布 Workspace MCP 服务器和官方命令行工具 `gwscli` 正式可用，覆盖 Gmail、Drive、Docs、Sheets、Slides、Calendar、Chat、Tasks 八项产品；同时发布 Standard 与 Scaled 两档用量。官方明确：**自 2027 年 2 月 1 日起，被归类为 AI Agent 或类似访问工具的程序若直接调用 Workspace REST API，只能拿到 Standard 档配额。**

这不是把 REST 关门，而是把 Agent 的进门方式改了。

## 二、一句话把它说清

以前 Agent 进 Workspace，像从窗户翻进办公室：API 能调，但身份、用量、审计都混在普通程序里。

现在 Google 给它开了一扇正门：走 MCP 服务器，或用官方 CLI `gwscli`。门后有两档排队规则——Standard 免费、有上限；Scaled 档绑定计费账户、可申请更高配额。

**变的是入口和配额资格，不是数据本身。**

## 三、八扇门和一个命令行入口

![Workspace MCP 的八项产品与两档用量（图源：Google 开发者文档，整理绘制）](images/第168期/168_02_八扇门.jpg)

正式可用的八项 MCP 服务器分别是：Gmail、Google 日历、Google 云端硬盘、Google 文档、Google 表格、Google 幻灯片、Google Chat 和 Google Tasks。Keep 标为「即将推出」；People API、Classroom 与 Universal Search 仍属开发者预览。

`gwscli` 是给终端、虚拟机、沙箱里的 Agent 用的官方入口。它覆盖同样八项产品，不另收工具费用；遥测默认开启。对不喜欢在应用里嵌 SDK、只想让 Agent 在命令行里干活的团队，这是更顺手的一条路。

Standard 档免费、不需要 Google Cloud Billing 账户，正式版 MCP 服务器按「每项目、每产品、每天 5000 次请求」计数，另有每分钟速率限制。注意：有些 MCP 工具一次调用会触发多个 API 请求，按多次计费。**一次点击不等于一次请求。**

Scaled 档需要绑定账单账户。官方配额页写明，Gmail、日历、Drive 的 MCP 用量从 2027 年 4 月 1 日起按成功请求计费；Google 预计不到 1% 的活跃开发者需要升到 Standard 以上。

## 四、迁移清单：从「能调」到「合规地调」

1. **列清单**：把所有触达 Workspace 的 Agent、脚本和第三方工具列出来，包括那些「顺手用 LLM 整理邮件」的小自动化。
2. **分路径**：逐个标注走 REST 还是 MCP / `gwscli`。普通应用继续走 REST 不受影响；被归类为 Agent 的，要按新规则走。
3. **标身份**：Agent 使用的 OAuth 客户端要打开「Use this client for an AI-powered agent」设置，让流量可被识别为 Agent 流量。
4. **算请求量**：按每项目每产品每天 5000 次做基线，把「一次工具调用算多次请求」的情况乘进去。
5. **配管控**：管理员在 Security → API Controls 里检查 AI 工具允许 / 阻断、人工确认与审计日志；DLP 规则会自动适用于 Agent。
6. **定时间**：2027/2/1 前完成 REST → MCP 切换；2027/4/1 前决定要不要 Scaled 档。

## 五、边界：这是配额规则，不是技术封锁

- **REST 没有被关掉。** 2027/2/1 后，直接调用 REST 的 Agent 仍能用，只是被钉在 Standard 档配额上。
- **分档按项目和产品算。** 5000 次是每项目、每产品、每天，不是所有产品共用一个池子。
- **预测时间以官方页面为准。** 新功能在 Rapid Release 与 Scheduled Release 域逐步推送，管理控制项不一定在同一天全部出现。
- **本文没有登录任何 Google 账号。** 上面是官方文档核对与迁移清单，不是「我已经跑通」的实测；真正连通要用你自己的 Workspace 环境验证。
- **不碰政策争议。** 这里只讲工具入口、配额和迁移动作，不评价规则本身。

## 六、今天能做的一件事

![本期行动卡：迁移六步（图源：本项目代码绘制）](images/第168期/168_03_行动卡.jpg)

打开你的代码仓库，搜一遍 `gmail`、`drive`、`calendar`、`sheets` 这些关键词，找出所有直接调 REST 的地方。

给每一处补一行注释：**这是普通程序，还是 Agent？** 如果是 Agent，再补两行：走 MCP 还是 `gwscli`，每天大概多少次请求。

三行注释写完，迁移清单就有了。**进门方式变了，先别急着拆门，先看自己站在哪一边。**

---

**事实依据**

据 Google 开发者文档（11/24）：Workspace MCP 服务器与 `gwscli` 正式可用，覆盖 Gmail、Drive、Docs、Sheets、Slides、Calendar、Chat、Tasks；Standard 档每项目每产品每天 5000 次请求，Scaled 档需绑定账单账户。自 2027/2/1 起，Agent 直接调用 REST 仅限 Standard 配额；Gmail、日历、Drive MCP 自 2027/4/1 起按成功请求计费。文中迁移动作为基于官方文档的整理，未登录账号实测。

**核查时间**：2026 年 12 月 2 日

**TAKEAWAY**：Workspace 没关 REST，只是把 Agent 的入口改到 MCP / `gwscli`；先分清 Agent 与普通程序，再算配额、标身份、定迁移时间。
