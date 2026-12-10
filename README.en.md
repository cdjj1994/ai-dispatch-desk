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
