简体中文 · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [Italiano](README.it.md) · [العربية](README.ar.md)

<p align="center">
  <img src="logo-full.png" alt="AI调度台" width="640">
</p>

# AI调度台

**把一群 AI 变成你的团队。**

AI调度台是一个「工作台的整合台」：把各家大模型拉进同一个空间，像带团队一样给它们派单、定规矩、看账本、做汇总——你只需要说要什么结果，调度、协调、接力、验收都由台子管。

- **中立**：不绑定任何一家模型厂商，谁强用谁，谁便宜用谁
- **省事**：一个入口管全部模型，不用在多个产品之间来回切换
- **数据不出机**：全部数据只存本地，不上云；你填的 Key 只存本机

## 当前状态（请先读）

**当前版本 1.1（Windows 桌面版），持续开发中，靠不断更新迭代。** 如实说明边界：

- 已经真实打通：填自己的 Key 接入模型 → 私聊 / 群聊 → 三种派单 → 账本逐条记账，整条链已在桌面版跑通；首个正式发布版 v1.2 正在准备中，在线更新将随 v1.2 一同在本仓库上线
- 仍在开发：网页登录接入、CLI 真内嵌执行、浏览器 / 桌面操控、语音输入、技能真调用（排在 1.2）；视觉页的可视化神经网络重做中
- 已知问题仍有，正在逐批修复；本仓库随版本持续更新，问题与进度以本页与后续 Release 说明为准
- macOS 版规划中（同一份前端，Electron 打包），尚未发布

## 下载与打开

- **桌面版（完整功能）**：首个正式发布版 v1.2 准备中，完成后将在 [Releases](../../releases) 发布 Windows 安装包。免注册、免激活、免上云，填入你自己在各家大模型的 Key 即可开始派单
- **网页版（仅界面）**：本仓库的 [`index.html`](index.html) 是同一份单文件前端，可用浏览器直接打开查看界面；真实调用需要桌面版（前端要连本机后端）

## 已实现的功能（1.1）

- **空间与成员**：多个空间各自独立，成员、管理员按空间配置；成员带账号名、职责、实时活量状态
- **三种派单方式**：并行、接力、同题竞技；任务带进度、失败重试与中止，完成以真答案落屏并通过验收为准
- **协调规矩**：指派＋确认、胜率优先、讨论熔断、认领锁、管理员裁决为准；规矩可开关、可新增
- **额度自动切换**：成员执行中撞额度不足或限流时，自动按备选链切给下一位，带上原任务和已完成部分继续
- **账本与日志**：每次调用按真实用量计价记账，调用日志、成员绩效档案可查
- **记忆与规则**：共享记忆层全员同步；规则总览、台子底线（失败如实报、敏感动作先批准、数据只存本地）
- **信息**（顶栏搜索浮层）：模型排行榜（多榜＋走势图）、厂商动态、官方优惠信息、技能建议；数据带来源与日期，不编造
- **实时信息带**：副标题栏滚动带，模板自选（自选股／实时消息／关闭）
- **视觉页**：成员星图与实时数据（可视化神经网络重做中）
- **辅助功能**：待办中心、建议箱、右侧预览滑窗、云电脑推荐
- **首次启动向导**：接入第一个模型 → 连通检测 → 首次启动推荐 → 选成员与管理员 → 建第一个空间 → 完成
- **在线更新**：小更新只下变化文件、校验后替换、可回滚；大版本下整包。随 v1.2 发布上线，发布源为本仓库根目录的 `manifest.json`

## 技术说明

- 前端为单个 HTML 文件（全部 CSS 与 JavaScript 内含，零依赖、零构建），桌面端以同一份前端用 Electron 打包，后端只跑在本机
- 深色界面，设计语言「拂辉」（Whispering Radiance）：光随鼠标走，选中只靠变亮，无框无色块
- 接入形态为「内嵌」：台子作为宿主拉起各家官方 CLI 或网页版，用你自己的账号，平台不中转、不保存 Key 到云端

## Logo

<p>
  <img src="logo-icon.png" alt="AI调度台 Logo" width="160">
</p>

一笔画 Logo：一条线从左水平而来，绕圆一整圈，再向右出去——调度，就是让所有能力在一根线上流转。

---

AI调度台仍在持续开发中，本仓库随版本迭代更新。

---
---

# AI Dispatch Desk (English)

**Turn a group of AIs into your team.**

AI Dispatch Desk is an "integrator of workbenches": it brings large models from different providers into one space, where you dispatch tasks to them, set the rules, check the ledger, and review summaries — just like leading a team. You only say what result you want; dispatching, coordination, relaying, and acceptance are all handled by the desk.

- **Neutral**: not tied to any single model provider — use whoever is strongest, whoever is cheapest
- **Effortless**: one entry point for all models, no switching between multiple products
- **Your data stays on your machine**: all data is stored locally only, never in the cloud; keys you enter never leave your machine

## Current status (please read first)

**Current version: 1.1 (Windows desktop), under active development and updated continuously.** The boundaries, stated plainly:

- Working for real today: bring your own API key → connect a model → private/group chat → three dispatch modes → every call booked in the ledger; the full chain runs end to end in the desktop build. The first official release, v1.2, is in preparation; online updates will go live with v1.2 from this repository
- Still in development: web-login connections, true embedded CLI execution, browser/desktop control, voice input, and real skill invocation (scheduled for 1.2); the neural-network visualization on the Visual page is being rebuilt
- Known issues remain and are being fixed batch by batch; see this page and the upcoming Release notes for the current state
- A macOS build (same front end, packaged with Electron) is planned but not yet released

## Download

- **Desktop (full features)**: the first official release, v1.2, is in preparation; once ready, the Windows installer will be published under [Releases](../../releases). No registration, no activation, no cloud — enter your own provider keys and start dispatching
- **Web (interface only)**: [`index.html`](index.html) in this repository is the same single-file front end and opens directly in a browser for a look at the interface; real model calls require the desktop edition (the front end talks to a local back end)

## Implemented in 1.1

- **Spaces and members**: multiple fully independent spaces; members and admins are configured per space; members carry an account name, a role, and a live activity status
- **Three dispatch modes**: parallel, relay, and same-task arena; tasks show progress, failure retry, and abort; a task counts as done only when a real answer lands on screen and passes acceptance
- **Coordination rules**: assignment + confirmation, win-rate first, discussion circuit breaker, claim lock, and the admin's call is final; rules can be toggled and new ones added
- **Automatic quota failover**: when a member hits a quota limit or rate limit mid-task, the work is automatically handed to the next member in the fallback chain, carrying the original task and the part already completed
- **Ledger and logs**: every call is priced from real usage and booked; call logs and member performance records are available for review
- **Memory and rules**: a shared memory layer synced to all members; a rules overview, plus the desk's baseline rules (report failures honestly, sensitive actions need approval first, data stays local only)
- **Information** (the top-bar search overlay): model leaderboards (multiple boards + trend chart), vendor news, official offers, and skill suggestions — all data carries a source and a date, nothing is fabricated
- **Live information ticker**: a scrolling band in the subtitle bar with a template of your choice (watchlist stocks / live news / off)
- **Visual page**: a member star map and live data (the neural-network visualization is being rebuilt)
- **Supporting features**: a to-do center, a suggestion box, a right-side preview pane, cloud PC recommendations
- **First-run wizard**: connect your first model → connectivity check → first-run recommendations → choose members and an admin → create your first space → done
- **Online updates**: small updates download only changed files, verify, replace, and can roll back; major versions download the full package. The update source will be `manifest.json` at this repository's root, going live with the v1.2 release

## Technical notes

- The front end is a single HTML file (all CSS and JavaScript inline, zero dependencies, zero build); the desktop edition packages the same front end with Electron, and the back end runs only on your machine
- Dark interface; the design language is "Whispering Radiance": light follows the mouse, selection is shown by brightening alone, no frames and no color blocks
- Connections are "embedded": the desk acts as a host that launches each provider's official CLI or web version under your own account; the platform does not relay traffic and does not store keys in the cloud

## Logo

<p>
  <img src="logo-icon.png" alt="AI Dispatch Desk Logo" width="160">
</p>

A one-stroke logo: a single line comes in horizontally from the left, loops a full circle, and exits to the right — dispatching is letting every capability flow along one line.

---

AI Dispatch Desk is under active development, and this repository is updated as versions iterate.
