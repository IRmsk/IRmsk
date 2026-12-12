### Hi, I'm IRmsk 👋

I take closed protocols apart and then build the unglamorous software around them: Rust binaries, Python tooling, local web consoles. I started with Minecraft server security; today most of my time goes into a campus-fitness client and LLM infrastructure.

Everything below is shipped, tested and released — not a list of prototypes.

#### ⭐ pace-forge — main project

[![release](https://img.shields.io/github/v/release/IRmsk/pace-forge?color=4c8bf5)](https://github.com/IRmsk/pace-forge/releases)
[![stars](https://img.shields.io/github/stars/IRmsk/pace-forge?color=f5a623)](https://github.com/IRmsk/pace-forge)

Unofficial client for 运动世界校园 (campus running app). Pure Rust — no emulator, no click automation, no rooted phone: local Geetest v4 solver, a 31-field request signature, server-side policy and geofence handling, OBS detail upload with read-back verification.

- 660 Rust tests + 72 frontend tests; CI also runs `clippy -D warnings`, `cargo-deny`, a secret scan and a version gate
- **196 stars**, 9 contributors, 376 commits from me
- One binary, three faces: CLI, local web console (Vue 3 + TS, embedded), Windows WebView2 window; plus an Android shell shipped as APK
- `unsafe_code = "forbid"`, `unwrap_used` / `expect_used` / `panic` denied workspace-wide, `missing_docs` enforced — machine-checkable rules instead of good intentions

#### 🧱 Minecraft tooling

| Project | What it does |
|---|---|
| [**mc-scanner-v3**](https://github.com/IRmsk/mc-scanner-v3) | Server scanner and probe: port scan, SLP detection, auth-mode identification, observer bots, web dashboard. Pure Python, 40+ protocol versions, 277 tests, GPL-3.0. |
| [**auto-mlg**](https://github.com/IRmsk/auto-mlg) | Forge mod for 1.20.1 — water-bucket MLG on fall, no item consumption, no OP required. |

#### 🔌 LLM & automation

| Project | What it does |
|---|---|
| [**IRmAPI**](https://github.com/IRmsk/IRmAPI) | OpenAI-compatible gateway with multi-provider routing (Doubao / DeepSeek / Qwen / ARK), SSE streaming, cost guardrails. 51 tests; Docker, desktop and Android builds. |
| [**cidaren-ultimate**](https://github.com/IRmsk/cidaren-ultimate) | Vocabulary-drill framework — multi-source answer fusion, self-learning question bank, mock-server E2E tests. Web console + CLI. |
| [**stepdeck**](https://github.com/IRmsk/stepdeck) | Local step-count console — multi-account, daily scheduled submission, SQLite storage, standard-library HTTP server (no framework). |

#### 🌱 Upstream

- [**AsterCommunity/AsterYggdrasil** #29](https://github.com/AsterCommunity/AsterYggdrasil/pull/29) (merged) — optional Basic auth on the Prometheus scrape endpoint
- [**xiaolinnnnnnn/chaoxing-ai-helper** #1](https://github.com/xiaolinnnnnnn/chaoxing-ai-helper/pull/1) (merged) — headless engine that runs AI tasks without opening a browser

#### 🛠 What I actually work with

![Rust](https://img.shields.io/badge/Rust-000?logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vue](https://img.shields.io/badge/Vue_3-42B883?logo=vuedotjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)

- **Protocol work** — Minecraft multi-version packet codec, TLS and encrypted handshakes, RSA + AES-CBC envelopes, captcha solving, signature tables rebuilt field by field from a decompiled APK
- **Rust** — edition 2024, typed errors and newtypes instead of stringly-typed data, byte-exact golden vectors, no `unwrap` in production paths
- **Python** — asyncio networking, zero-dependency scanners, stdlib-only servers when a framework would be dead weight
- **Frontend** — Vue 3 + TypeScript consoles compiled into the binary and mounted in a WebView shell
- **Release engineering** — matrix builds (windows-msvc / linux-musl), signed APKs, Inno Setup installers, tag-driven publishing
- **Security posture** — default-deny, capability gates, credential hygiene, third-party license audit (`THIRD-PARTY.md`), no telemetry

#### 📦 Retired

- `mc-scanner` · `mc-scanner-v2` — superseded by **mc-scanner-v3**
- `NekoSportsWorldTool` — protocol findings credited in pace-forge, not maintained by me
- `PCL` — mirror of [Meloong-Git/PCL](https://github.com/Meloong-Git/PCL), not my work

> 📫 Open source by default. Everything here is security research and personal tooling — use it on systems you are responsible for.
