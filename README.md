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

**当前版本 1.4（Windows 桌面版），已正式发布，持续迭代中。** 如实说明边界：

- 已经真实打通：填自己的 Key 接入模型 → 私聊 / 群聊 → 三种派单 → 账本逐条记账，整条链已在桌面版跑通；工具层 8 项已接入（见功能列表）
- 如实标注：千问网页登录、Windows 桌面操控**已接入、待真机复验**；语音输入的转写环境在首次使用时于本机安装；Claude 网页登录仅支持手动聊天、不派单
- 在线更新已上线：发布源预置为本仓库根目录的 `manifest.json`，装好即可查更新
- 已知问题仍在逐批修复；本仓库随版本持续更新，问题与进度以本页与 Release 说明为准
- macOS 版规划中（同一份前端，Electron 打包），尚未发布

## 下载与打开

- **桌面版（完整功能）**：v1.4 已在 [Releases](../../releases) 发布，附件 `AI-Dispatch-Desk-1.4-win-x64.exe`（portable 免安装）。免注册、免激活、免上云，填入你自己在各家大模型的 Key 即可开始派单。校验值见 Release 说明
- **网页版（仅界面）**：本仓库的 [`index.html`](index.html) 是同一份单文件前端，可用浏览器直接打开查看界面；真实调用需要桌面版（前端要连本机后端）

## 界面一览

<p align="center">
  <img src="docs/screenshots/main.png" alt="主界面" width="860">
</p>
主界面：空间、成员、任务卡与派单同屏（默认 B 脸「编辑极简」）。

<p align="center">
  <img src="docs/screenshots/arena.png" alt="同题竞技" width="860">
</p>
同题竞技：两位成员同题作答、互评打票，平局由用户点选裁定，结果卡当场落定。

<p align="center">
  <img src="docs/screenshots/leaderboard.png" alt="排行榜" width="860">
</p>
排行榜与走势：多榜可切，数据带来源与日期；走势图随每日快照累积生成，不画假线。

<p align="center">
  <img src="docs/screenshots/visual.png" alt="视觉页" width="860">
</p>
视觉页：可视化神经网络——成员在岗、任务流转实时呈现，计数可审计。

<p align="center">
  <img src="docs/screenshots/settings.png" alt="设置页" width="860">
</p>
设置页：界面双脸可切换（深邃材质 / 编辑极简），成员接口、默认语言、声音都在这里管。

## 1.4 更新日志（人话版）

多了什么——视觉页神经网络上线（成员流转实时可见、真数据）；引用回复（真带被引内容）；一个 Key 带全部型号、面板随时切；左列可拖宽/折叠；自动化通栏排版、编辑框可拖高并记住高度。

修了什么——流式回复自动跟随滚动且不拽回；聊天文字可拖选、链接可复制地址；切型号后账本按实际型号记账；同题竞技结果不完整如实标注、不假完成；编辑框高度恢复加上限钳制；错误编号补登记（提示带人话说明与下一步）。

已知问题（如实列）——
1. 千问成员暂时连不上：台子里千问成员的 Key 被上游拒绝（不是台子的 bug），换一个有效 Key 即可恢复；恢复前千问相关的两个场景（型号子项、双成员竞技互评）还没验满
2. 英文模式还有少量中文/英文文案残留：成员通道菜单等个别浮层有中英混合，个别英文文案不够地道；已排进 1.5 一并修，中文模式不受影响
3. 同题竞技中断后会留一条「已中断」记录：不影响结果与账本
4. 设置页「提醒」卡副题有一条旧文案残留，已记 1.5 文案批
5. 神经网络视觉页帧率与长跑请在真机上看流畅度（无头环境测不了帧率）

## 已实现的功能（1.4）

- **空间与成员**：多个空间各自独立，成员、管理员按空间配置；成员带账号名、职责、实时活量状态
- **三种派单方式**：并行、接力、同题竞技；任务带进度、失败重试与中止，完成以真答案落屏并通过验收为准；竞技计票只认结构化选票，平局亮裁定依据
- **协调规矩**：指派＋确认、胜率优先、讨论熔断、认领锁、管理员裁决为准；规矩可开关、可新增
- **额度自动切换**：成员执行中撞额度不足或限流时，自动按备选链切给下一位，带上原任务和已完成部分继续
- **账本与日志**：每次调用按真实用量计价记账，调用日志、成员绩效档案可查
- **记忆与规则**：共享记忆层全员同步；规则总览、台子底线（失败如实报、敏感动作先批准、数据只存本地）
- **工具层**：CLI 真内嵌执行、浏览器操控（CDP，危险点击任何模式先批准）、看屏幕识别、技能真调用、抓取兜底（Scrapling 未就位时走公开阅读通道）；网页登录接入（千问先行）与 Windows 桌面操控已接入、待真机复验；语音输入为本地转写，首次使用时在本机安装转写环境
- **界面双脸**：A「深邃材质」与 B「编辑极简」在设置里可切换、默认 B；顶栏在任何风格下保持原样
- **信息**（顶栏搜索浮层）：模型排行榜（多榜＋走势图）、厂商动态、官方优惠信息、技能建议；数据带来源与日期，不编造；信息类别由用户自选订阅，没选的不抓
- **实时信息带**：副标题栏滚动带，内容由「信息自选」单选驱动，无缝滚动
- **视觉页**：可视化神经网络实时版（1.4 上线：成员流转实时可见、真数据）与成员星图，流转带方向带状态
- **辅助功能**：待办中心、建议箱（提交直达本仓库 Issues）、右侧预览滑窗、云电脑推荐
- **首次启动向导**：接入第一个模型 → 连通检测 → 首次启动推荐 → 选成员与管理员 → 建第一个空间 → 完成
- **在线更新**：小更新只下变化文件、校验后替换、可回滚；大版本下整包。发布源预置为本仓库 `manifest.json`（v1.3 上线，1.4 沿用）

## 技术说明

- 前端为单个 HTML 文件（全部 CSS 与 JavaScript 内含，零依赖、零构建），桌面端以同一份前端用 Electron 打包，后端只跑在本机
- 界面中英双语；信息按默认语言分地区供源（中文走国内源、英文走 GDELT 与各家官方源）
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

**Current version: 1.4 (Windows desktop), officially released and updated continuously.** The boundaries, stated plainly:

- Working for real today: bring your own API key → connect a model → private/group chat → three dispatch modes → every call booked in the ledger; the full chain runs end to end in the desktop build, and the 8-piece tool layer is connected (see the feature list)
- Stated honestly: Qwen web-login and Windows desktop control are **connected, pending real-machine re-verification**; the voice-input transcription environment installs on this machine at first use; Claude web-login supports manual chat only, no dispatch
- Online updates are live: the update source is preset to `manifest.json` at this repository's root, so checking for updates works out of the box
- Known issues remain and are being fixed batch by batch; see this page and the Release notes for the current state
- A macOS build (same front end, packaged with Electron) is planned but not yet released

## Download

- **Desktop (full features)**: v1.4 is published under [Releases](../../releases) as `AI-Dispatch-Desk-1.4-win-x64.exe` (portable, no install). No registration, no activation, no cloud — enter your own provider keys and start dispatching. Checksums are in the Release notes
- **Web (interface only)**: [`index.html`](index.html) in this repository is the same single-file front end and opens directly in a browser for a look at the interface; real model calls require the desktop edition (the front end talks to a local back end)

## Screenshots

<p align="center">
  <img src="docs/screenshots/main.png" alt="Main window" width="860">
</p>
Main window: space, members, task card and dispatch in one view (default face B, "Editorial Minimal").

<p align="center">
  <img src="docs/screenshots/arena.png" alt="Same-task arena" width="860">
</p>
Same-task arena: two members answer the same task, vote on each other; a tie is decided by your pick and the result card lands immediately.

<p align="center">
  <img src="docs/screenshots/leaderboard.png" alt="Leaderboards" width="860">
</p>
Leaderboards and trend chart: multiple boards, every figure carries a source and a date; the trend line accumulates from daily snapshots — no fabricated lines.

<p align="center">
  <img src="docs/screenshots/visual.png" alt="Visual page" width="860">
</p>
Visual page: the visual neural network — members on duty and task flow in real time, with auditable counters.

<p align="center">
  <img src="docs/screenshots/settings.png" alt="Settings" width="860">
</p>
Settings: two switchable faces (Deep Material / Editorial Minimal), member connections, default language and sounds are managed here.

## What's new in 1.4 (in plain words)

New — the visual-page neural network is live (member flow visible in real time, real data); quoted replies that actually carry the quoted content; one key brings all of a provider's models, switchable anytime in the panel; the left column can be widened, narrowed, or collapsed; automations use a full-width layout, and the editor box can be dragged taller and remembers its height.

Fixed — streaming replies follow the scroll and no longer yank you back to the bottom; chat text can be selected and link addresses copied; after switching models, the ledger books the model actually used; incomplete arena results are labelled as such instead of being shown as fake-completed; editor height restore is capped; a missing error code was registered (prompts carry a plain-language explanation and a next step).

Known issues, stated honestly —
1. The Qwen member cannot connect for now: its key is rejected by the provider (not a bug in this app); a valid key restores it. Until then, two Qwen-related scenarios (model sub-items, two-member arena cross-review) are not fully verified
2. English mode still has a few Chinese/English leftovers in a handful of overlays such as the member-channel menu, and a few English strings are not fully idiomatic; scheduled for 1.5, Chinese mode unaffected
3. An interrupted arena run leaves one record marked "interrupted"; results and the ledger are unaffected
4. One subtitle on the Settings "Reminders" card is leftover old copy; scheduled for the 1.5 copy pass
5. Visual-page frame rate and long-run smoothness should be judged on a real machine (a headless environment cannot measure frame rates)

## Implemented in 1.4

- **Spaces and members**: multiple fully independent spaces; members and admins are configured per space; members carry an account name, a role, and a live activity status
- **Three dispatch modes**: parallel, relay, and same-task arena; tasks show progress, failure retry, and abort; a task counts as done only when a real answer lands on screen and passes acceptance; arena voting accepts structured ballots only, and ties show their deciding basis
- **Coordination rules**: assignment + confirmation, win-rate first, discussion circuit breaker, claim lock, and the admin's call is final; rules can be toggled and new ones added
- **Automatic quota failover**: when a member hits a quota limit or rate limit mid-task, the work is automatically handed to the next member in the fallback chain, carrying the original task and the part already completed
- **Ledger and logs**: every call is priced from real usage and booked; call logs and member performance records are available for review
- **Memory and rules**: a shared memory layer synced to all members; a rules overview, plus the desk's baseline rules (report failures honestly, sensitive actions need approval first, data stays local only)
- **Tool layer**: true embedded CLI execution, browser control over CDP (dangerous clicks always need approval first), screen understanding, real skill invocation, and a fetch fallback (a public reading channel while Scrapling is not in place); web-login connections (Qwen first) and Windows desktop control are connected, pending real-machine re-verification; voice input transcribes locally, with its environment installed on this machine at first use
- **Two faces**: A "Deep Material" and B "Editorial Minimal" can be switched in Settings (B is the default); the top bar stays unchanged under every face
- **Information** (the top-bar search overlay): model leaderboards (multiple boards + trend chart), vendor news, official offers, and skill suggestions — all data carries a source and a date, nothing is fabricated; categories are subscribed by your own choice, and unselected ones are never fetched
- **Live information ticker**: a scrolling band in the subtitle bar, driven by a single "information of your choice" selection, scrolling seamlessly
- **Visual page**: the visual neural network, live in 1.4 (member flow visible in real time, real data) and the member star map, with directed, stateful flow lines
- **Supporting features**: a to-do center, a suggestion box (submissions go straight to this repository's Issues), a right-side preview pane, cloud PC recommendations
- **First-run wizard**: connect your first model → connectivity check → first-run recommendations → choose members and an admin → create your first space → done
- **Online updates**: small updates download only changed files, verify, replace, and can roll back; major versions download the full package. The update source is preset to this repository's `manifest.json` (live since v1.3, continued in 1.4)

## Technical notes

- The front end is a single HTML file (all CSS and JavaScript inline, zero dependencies, zero build); the desktop edition packages the same front end with Electron, and the back end runs only on your machine
- The interface is bilingual (Chinese / English); information sources are routed by default language (domestic sources for Chinese, GDELT and official publisher feeds for English)
- Dark interface; the design language is "Whispering Radiance": light follows the mouse, selection is shown by brightening alone, no frames and no color blocks
- Connections are "embedded": the desk acts as a host that launches each provider's official CLI or web version under your own account; the platform does not relay traffic and does not store keys in the cloud

## Logo

<p>
  <img src="logo-icon.png" alt="AI Dispatch Desk Logo" width="160">
</p>

A one-stroke logo: a single line comes in horizontally from the left, loops a full circle, and exits to the right — dispatching is letting every capability flow along one line.

---

AI Dispatch Desk is under active development, and this repository is updated as versions iterate.
