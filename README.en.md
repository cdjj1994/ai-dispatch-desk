[中文](README.md) · [English](README.en.md)

<p align="center">
  <img src="logo-full.png" alt="AI Dispatch Desk" width="640">
</p>

# AI Dispatch Desk


**Turn a group of AIs into your team.**

AI Dispatch Desk is an "integrator of workbenches": it brings large models from different providers into one space, where you dispatch tasks to them, set the rules, check the ledger, and review summaries — just like leading a team. You only say what result you want; dispatching, coordination, relaying, and acceptance are all handled by the desk.

- **Neutral**: not tied to any single model provider — use whoever is strongest, whoever is cheapest
- **Effortless**: one entry point for all models, no switching between multiple products
- **Your data stays on your machine**: all data is stored locally only, never in the cloud; keys you enter never leave your machine

## Current status (please read first)

**Current version: 1.7 (Windows desktop), officially released and updated continuously.** The boundaries, stated plainly:

- Working for real today: bring your own API key → connect a model → private/group chat → three dispatch modes → every call booked in the ledger; the full chain runs end to end in the desktop build, and the 16-piece tool layer is connected (see the feature list)
- Stated honestly: Qwen web-login and Windows desktop control are **connected, pending real-machine re-verification**; the voice-input transcription environment installs on this machine at first use; Claude web-login supports manual chat only, no dispatch
- Online updates are live: the update source is preset to `manifest.json` at this repository's root, so checking for updates works out of the box
- Known issues remain and are being fixed batch by batch; see this page and the Release notes for the current state
- A macOS build: source and build chain are ready; the 1.7 dmg follows once the repository workflow authorization is granted, not yet released

## Download

- **Desktop (full features)**: v1.7 is published under [Releases](../../releases) as `AIddt-Win-1.7.exe` (installer: choose install folder, language and shortcuts; uninstall entry included). No registration, no activation, no cloud — enter your own provider keys and start dispatching. Checksums are in the Release notes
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

## What's new in 1.7 (in plain words)

Added — Dispatched work now gets a proper task order (what to deliver, permission level, spending cap and inactivity timeout, all written down; the whole process leaves a trace, delivery counts only after reconciliation and review, cancelling really stops, and orders can be merged and handed over); task orders run on three tiers (direct API, command-line tools, protocol/browser members); a flow panel in the top bar shows how chats move and where each order stands on one line, click to jump back; a third preset space, Visual Creation, ships out of the box (video and design benches, pick and fill a template and the admin dispatches automatically, with a still-frame confirmation as the first video order); every space's overview can add and remove features itself (Rules, Connectors, Ledger, Add, Remove in one row, with suggestions for rules and connectors); the stock space is more professional (pre-market prep, opening proposals, risk checks, discipline red lines, the in-group watchlist and closing recaps in the group chat, plus sector-rotation and turnover-heat views with real data, a fixed holdings P&L percentage, a sector-distribution card, and a daily net-value record); data updates itself (vendors grew from 16 to 19 with 31 models, catalogs and connector lists run over live channels and are honestly marked when stale); voice input is tiered (a free local tier transcribes on your machine, cloud tiers are your choice) and browser members can run web errands; update downloads are steadier (full package first tries the China proxy mirror, falls back to US direct, and verifies the file after download).

Fixed — A cancelled order is no longer overturned by a late completion callback (it used to finish anyway and get booked); a quota handover writes exactly one log line and the successor really continues; drafts survive restarts (auto-refilled, and drafts you cleared stay cleared); first-run steps dropped from 11 to 10; the Visual Creation surface losing all its styles and printing code at the top of the page is fixed, with a build-time check added; the diagnostics package no longer reports a hardcoded old version; two overview cards (Library, Archived) that showed only titles are real now, and archived spaces can be restored.

Removed — The overview's single add/remove edit entry, replaced by separate Add and Remove windows (same capabilities); the dead code behind it and 5 dead dictionary entries are gone.

Known issues — The 10 professional stock cards (portfolio score, Sharpe, return attribution, etc.) are laid out, with data arriving in 1.8 (sector distribution is already live); the Gemini leg of the second review awaits channel credentials (the other two legs are done); cloud voice tiers and the browser member await real-machine testing; 8 OAuth connectors are being registered one by one; the Mac build follows once the workflow authorization is granted; there is still no code-signing certificate, so Windows may show a one-time security prompt. Upgrading from 1.6.2 to 1.7 still downloads directly (the old build has no mirror path); upgrades after 1.7 use the mirror.

## What's new in 1.6.2 (in plain words)

New — The connect wizard now lets you pick a default model (choose one from a dropdown to start with; every model is still attached and you can switch any time); to-dos and automation now share one "Affairs" panel (inside each conversation: what needs your decision and that conversation's automatic rules in one place); if a connector is missing from the directory you can register your wish right from the empty search result (we build in order of demand); checking for updates is now a two-way choice (domestic mirror / direct GitHub, mirror by default — if one path fails it switches to the other and tells you which one was used).

Fixed — Page switches, chat switches and in-page segment switches all slide sideways now (the old view slides out, the new one slides in, no more hard jumps); dialogs grow and shrink with a four-side zoom (width and height change together around the center, no sudden height pops); an empty reply from a member no longer counts as done (dispatch hands the task to the next member, DMs honestly ask you to resend, the ledger records what really happened); heatmap filter switching no longer stutters, dragging too far springs back on release, and cell text no longer spills out of its box; the faint rectangular frame inside the input box is gone (one clean round capsule, no box inside a box); popups no longer race ahead of the splash animation (after it settles, the wizard comes first and What's New second, one at a time); until you connect your first model the wizard appears on every launch, and never again once one is connected; the starfield and ticker in the top bar no longer freeze while search or to-do panels are open; the ledger moved into the Log (charges, API calls and activity in one time stream with four filters, the monthly summary is still there as an alternate view); the custom-topic box in subscriptions truly sits at the very top of the panel now (finishing the half-done move from 1.6.1); Settings' "Member Interface" is renamed "Member Access" and split by the four real paths — web login, API Key, CLI and proxy; task orders, environment packs and the review surface were blocked by the shell whitelist in the installed app and could not be opened — fixed.

Removed — The Visual page's view switcher and the "List" view (each space now always shows its own built-in view: the heatmap for the Invest space, the neural network for the rest).

Known issues — The neural-network line brightness still awaits final calibration on real hardware; on some devices it may look slightly bright or dim, and later versions will keep tuning it; the 8 OAuth connectors are being registered by the product side one by one and light up as each is done; there is still no code-signing certificate, so Windows may show one security prompt on first run.

## What's new in 1.6.1 (in plain words)

New — The market heatmap moved into the Invest space's Visual page (full-size by default; neural network, list and heatmap views switch in one place); a three-step font-size setting (Standard / Larger / Large, applied app-wide and remembered, icons unchanged); space templates now state which visual they ship with, and space icons are assigned from the template automatically; the custom topic/keyword box in info subscriptions moved to the top of the panel.

Fixed — The Visual page's flowing lines stuttered (rendering cost cut drastically with pixel-identical output, verified frame by frame); heatmap data is now fetched by the app itself (no external project or credentials — if the machine is online there is data; offline it falls back to the last snapshot and says so; industry sync and the vendor seed moved in-package too); a dual-process temp-file collision that could kill the data poller, caught by the clean-environment first-open gate; Settings title bars overlapping text and pages with inconsistent widths (all top-level pages now full-width); the info band could not be re-opened after closing (the menu now lists every category, one click re-subscribes and selects); connectors not appearing under "Added" after saving a key (they now list immediately, honestly marked as awaiting authorization); the first-run wizard racing ahead of the splash animation; the Ledger's five tabs merged into three (Ledger, Log, Budget); the preset "Invest" space could permanently vanish if the app was closed within a second of first launch.

Removed — The space quick-switch button next to the input box (switching lives in the top bar only; drafts are kept); the "View screen" button next to the input box (just say "look at my screen" — with no vision-capable member connected it warns first instead of capturing in vain); the connector app-credential form in Settings (interfaces and app keys are configured by the product side and ship with the app — you only connect and authorize; anything not configured yet is honestly marked "Not open yet"); the automation section in the To-Do Center (automation now lives inside each group chat and member DM, each with its own rules; existing rules migrate to their conversation automatically).

## What's new in 1.6 (in plain words)

New — Space quick-switch in the input bar (switch spaces without leaving the chat; drafts stay per-space); a Codex-style review surface (three panes: files, line-level diff, status timeline, ask while you read); environment pack & go (plain pack without keys, full pack with credentials under a passphrase; preview the manifest before import, one-click rollback); rearrangeable navigation (drag tabs to reorder, order persists); a To-Do Center (pending decisions in one place, snooze supported, items return on due); automation rules moved into the To-Do Center (the standalone page is gone); members can hold multiple access paths with per-path switching, proxy access joins the recommendations (badged, only lights up after a real check), one-time code access for Dashscope; OAuth app credentials for 8 connectors can be filled in on the Settings page (encrypted on-device, effective on save); the market heatmap in the Invest space (full-market treemap, 5-second refresh, area flows with price moves, Apple-style wheel zoom, exchange & sector filters, industry data reconciled daily from a whole-table source); one unified font system; and an official installer (from 1.6 only the installer ships, with a setup wizard and uninstall entry).

Fixed — Embedded access is now genuinely gated (only vendors with a real executor can be added, and only after a live check passes); the API path got the same guard (no more "connected" without a check); info-section status is driven by each category's own fetch result (no more fake global "fetching", missing sources say so); the update framework is complete (domestic mirror by default, fallback source rotation, resumable downloads, true percentage progress, a source dropdown with Auto first); the catalog hot-update channel has real data files (staleness is badged); an infinite-recursion bug in the review surface is fixed; Settings boards merged 7 into 4; the cloud-PC feature was removed end-to-end and the suggestion box took its place; about 56 KB of dead code removed.

Known issues — The visual page now runs on a WebGPU engine; final picture and frame-rate verdicts belong to a real GPU machine, and devices without WebGPU (Windows 7/8, pre-2012 GPUs, GPU-less VMs) get an honest "not supported" state on that page only; 86 Beijing-exchange stocks still lack industry labels in the heatmap (about 0.07% of float market cap) and will clear automatically via the daily whole-table sync once that channel recovers; the Agent HUD timeline is deferred to 1.7; the 8 OAuth connectors still need the user to register apps on each provider's console (checklist and in-app fields are ready); the unified data service is scheduled for 1.7; there is still no code-signing certificate, so Windows may show one security prompt on first run.

## What's new in 1.5 (in plain words)

New — attachments of every type (images, documents, spreadsheets, slides, videos and other files, with size limits and over-limit blocking before send); the member tool set is truly connected (16 tools including screen viewing, callable by members while they work); connectors added on demand (12 external services, each stating up front what permissions it needs); the suggestion box posts straight from inside the app; a new 5-second splash screen (skippable at any point); launch-on-boot truly wired; member cards gain "delete member", and the takeover panel can re-enter an API key directly.

Fixed — a dedicated fix for visual-page stutter (a cheaper drawing method, pixel-for-pixel identical output, lower cost, and degradation no longer freezes the flowing lines); the health self-check and member cards are now in sync (edit a key on the card and the self-check tests the new key, labelled with which key and when it was saved); member replies carry an identity-colour background and answer in the user's language; names show only the current model's official name; on-duty counts follow real connection state; deleting a member doing nothing and dead buttons on the cloud-PC panel are fixed at the root; English-mode Chinese/English leftovers are cleared, and one mistranslated product promise is corrected.

Removed — the verdict-basis panel, the volume setting, the starfield switch, the motion-strength setting, and the reminder preview button; Settings is rearranged into a single column with capsule segments; the duplicate "Export config JSON" button is gone, leaving one export path.

Known issues, stated honestly —
1. The final attribution of the Qwen self-check incident awaits a real-machine verdict: the sync-structure root cause between member cards and the self-check back end is identified and fixed in this version, but whether that one incident was "the sync never arrived" or "the pasted key itself was wrong" can only be settled by walking the pinpointing steps on a real machine
2. 8 connectors (Gmail, Google Calendar, Drive, Docs, Outlook Calendar, Notion, Slack, GitLab) still need one last step — registering an app with a developer account and allowlisting the callback — before they can truly connect; until then, clicking connect honestly says "not available yet". GitHub connects today
3. Visual-page frame rate and long runs await a real-machine verdict (a headless environment cannot measure frame rates)
4. The close-prompt's native round trip on Windows (choose tray / choose quit / remember the choice) awaits real-machine verification
5. Roughly the last third of the English review was covered by mechanical scanning (the review channel ran out of quota midway); a few English strings may still be less than idiomatic and are scheduled for the next version — Chinese mode is unaffected

## What's new in 1.4 (in plain words)

New — the visual-page neural network is live (member flow visible in real time, real data); quoted replies that actually carry the quoted content; one key brings all of a provider's models, switchable anytime in the panel; the left column can be widened, narrowed, or collapsed; automations use a full-width layout, and the editor box can be dragged taller and remembers its height.

Fixed — streaming replies follow the scroll and no longer yank you back to the bottom; chat text can be selected and link addresses copied; after switching models, the ledger books the model actually used; incomplete arena results are labelled as such instead of being shown as fake-completed; editor height restore is capped; a missing error code was registered (prompts carry a plain-language explanation and a next step).

Known issues, stated honestly —
1. The Qwen member cannot connect for now: its key is rejected by the provider (not a bug in this app); a valid key restores it. Until then, two Qwen-related scenarios (model sub-items, two-member arena cross-review) are not fully verified
2. English mode still has a few Chinese/English leftovers in a handful of overlays such as the member-channel menu, and a few English strings are not fully idiomatic; scheduled for 1.5, Chinese mode unaffected
3. An interrupted arena run leaves one record marked "interrupted"; results and the ledger are unaffected
4. One subtitle on the Settings "Reminders" card is leftover old copy; scheduled for the 1.5 copy pass
5. Visual-page frame rate and long-run smoothness should be judged on a real machine (a headless environment cannot measure frame rates)

## Implemented in 1.5

- **Spaces and members**: multiple fully independent spaces; members and admins are configured per space; members carry a note, a role, and a live activity status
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
