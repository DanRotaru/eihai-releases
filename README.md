# EiHAI — Releases

**Agent work designed by you, controlled in one app.**

This repository is the **public release channel for EiHAI**. It contains no application source code — the app is developed in a private repository, and only built artifacts, release notes, and the changelog are published here.

- 🌐 Website — <https://eihai.cc>
- ⬇️ Download — <https://eihai.cc/download>
- 📦 All builds — [Releases](../../releases)

---

![EiHAI](https://eihai.cc/static/img/hero-product.webp)

## What is EiHAI?

EiHAI wraps your local CLI agents (like Claude and Codex) in one polished desktop workspace — with parallel execution, multi-pane terminals, a free-form canvas and editor, git AI, live usage tracking, and more.

Running an agent and *working* with one are not the same thing. Instead of a dozen scattered terminal windows, lost session IDs, and constant context-switching to your editor, EiHAI gives you split-pane terminals in one window, one-click resume for every past session, editor/browser/git side-by-side, and searchable history with live usage tracking.

### Highlights

- **Any shell agent** — Claude, Codex, or your own registered CLI agents, launched as first-class citizens.
- **Multi-pane layouts** — split into 1–4 panes and fill each with a full tool: an agent, the editor, the browser.
- **Infinite canvas** — pan and zoom a boundless board where terminals, editors, and browsers become movable frames.
- **Monaco editor + Project Explorer** — the engine behind VS Code, docked beside your agents, with a full diff view against HEAD.
- **Built-in git** — changes grouped by folder, AI commit messages, worktree creation and management.
- **A real browser inside the app** — plus **Flow**, a frameless floating browser one global hotkey (`Alt+X`) away, with a URL command palette and userscript injection.
- **Global search** — one modal across your files, chat transcripts, and live terminal output.
- **Local-first** — EiHAI reads your agents' own files directly. No cloud middleman, no telemetry, no account needed to start.
- **Deep theming** — 14 themes, 22 header gradients, custom accent colors, and the scheme pushed into each agent before launch.
- **Keyboard-driven** — split panes, open projects, search, and switch focus without touching the mouse.

### From folder to flow in four steps

1. **Point at a project** — open any local folder; EiHAI detects your shells and sets up the workspace in seconds.
2. **Pick your agent** — Claude, Codex, or the CLI agents you already run, one click to a conversation.
3. **Work your way** — split terminals, flip to canvas, open the editor and browser, all in one window.
4. **Resume anytime** — every session is saved per project; come back tomorrow and land right back in context.

---

## Platforms

| Platform | Status |
| --- | --- |
| Windows 11 (x64) | ✅ Available now — installer `.exe` and portable `.zip` |
| macOS | 🚧 Coming soon |
| Linux | 🚧 Coming soon |

EiHAI is a native-feeling Electron desktop app that is Windows-first with a cross-platform core.

## Installing on Windows

1. Grab the latest build from [Releases](../../releases/latest) or <https://eihai.cc/download>.
2. **Installer (`.exe`)** — sets up EiHAI and its shortcuts.
   **Portable (`.zip`)** — runs from any folder; no installation, no registry entries.
3. Launch EiHAI, open a project folder, and start an agent.

Windows SmartScreen may warn on a fresh build; choose *More info → Run anyway* if you trust the source.

---

## About this repository

| | |
| --- | --- |
| Purpose | Distribution of EiHAI desktop builds and public release notes |
| Source code | Private — not mirrored here |
| Issues / PRs | Not accepted here; see [Support](#support) |
| Tags | `vX.Y.Z`, one per published release |
| Assets | `EiHAI-Setup-X.Y.Z.exe` (installer), `EiHAI-X.Y.Z-win-x64.zip` (portable) |

The website's download page reads `https://eihai.cc/api/releases`, which resolves the **latest** release in this repository and serves its `.exe` and `.zip` assets. Because of that, asset naming and the *latest release* flag matter — see the release-publishing instructions at the end of [`CHANGELOG.md`](CHANGELOG.md).

## Support

- Contact form — <https://eihai.cc/contact>
- FAQ — <https://eihai.cc/faq>

## License

EiHAI is proprietary software. The binaries published in this repository are distributed for use with EiHAI under its terms of service; the source code is not open source.
