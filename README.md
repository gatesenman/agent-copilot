# agent-copilot

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Enterprise Vue 3 AI agent copilot component library with a Java reference backend

Enterprise AI Agent Copilot component library · Vue 3 · TypeScript

[简体中文](README.md) · **English**

A Vue 3 component library for enterprise AI assistants and agentic workbenches: **67 components**, **16 structured payload cards** and **30+ protocol presets** (model protocols / agent frameworks / interop protocols), with the AG-UI event-stream protocol, HITL (human-in-the-loop) interrupts, generative UI, multi-session management and a theme system built in — plus a Java reference backend and a full demo site.

> The demo site UI is in Chinese; the components themselves ship `zh-CN` and `en-US` locales. Screenshots below are from the real demo site.

## Screenshots

![Home](docs/screenshots/home.png)

*Home*

![Component gallery](docs/screenshots/gallery.png)

*Component gallery*

![Playground](docs/screenshots/playground.png)

*Playground*

![Protocol tests](docs/screenshots/protocol.png)

*Protocol tests*

## Features

- **Chat core**: four integration shapes — CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot — from a floating button to an all-in-one workbench
- **Agentic workbench**: execution step log, task / plan tracking (editable, with approval), change diff review, checkpoint rollback, a real terminal (ANSI parsing / command history), file and browser panels
- **Generative UI**: 16 structured payload cards (chart / table / code / diff / SQL / terminal / timeline / metrics / citation / comparison / audio-video / form, …) with custom payload renderer registration
- **Input enhancements**: slash commands, @ mentions, # references, attachments, voice, a deep-thinking toggle, AI writing assist (Tab completion), command palette
- **HITL**: tool approval cards, AI forms (16 controls + field validation + AI check loop), plan review, clarification cards
- **Protocol layer**: AG-UI event stream (26 event types), presets for OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP and 30+ more, with a browser-direct runtime or an HTTP backend runtime
- **Engineering quality**: focus-trap accessibility, virtualized long conversations, error-boundary fallbacks, 69 unit tests, strict vue-tsc types

## Important notes

```bash
- pnpm status:all
pnpm stop:all
```

The script checks for and installs missing dependencies (JDK / node_modules / backend jar) and writes logs to `logs/`.

## Requirements

- **Vue 3.5** + **TypeScript** + **Vite 6**, `vue-router`
- Rendering: `marked` (Markdown), `katex` (math), `mermaid` (diagrams)
- Tests and types: **Vitest**, **vue-tsc**
- Reference backends: `java-backend/` (Spring Boot / WebFlux, Maven) and `server/agent-backend.mjs` (Node, mounted as Vite middleware)
- Package manager: **pnpm 10+** (`pnpm-workspace.yaml` only declares `onlyBuiltDependencies`; pnpm 9 fails with `packages field missing or empty`)

## Configuration

40+ options tuned live: preview shape (workbench / chat), per-panel toggles for the top bar / left rail / right rail, input enhancements, floating widgets and agentic behaviour policies, with the configuration code generated alongside.

## Tech stack

- Vue 3.5 + TypeScript + Vite 6, vue-router
- Rendering: marked (Markdown), katex (math), mermaid (diagrams)
- Tests and types: Vitest, vue-tsc
- Reference backends: java-backend/ (Spring Boot / WebFlux, Maven) and server/agent-backend.mjs (Node, mounted as Vite middleware)
- Package manager: pnpm 10+ (pnpm-workspace.yaml only declares onlyBuiltDependencies; pnpm 9 fails with packages field missing or empty)

## Documentation

- [Changelog](CHANGELOG.md)

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please report security issues privately as described in [SECURITY.md](SECURITY.md), and follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) when participating.

## Security

Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/gatesenman/agent-copilot/security/advisories/new). Do not open public issues for security reports. See [SECURITY.md](SECURITY.md).

## License

This project is licensed under the MIT license. See the [LICENSE](LICENSE) file for details.

## 版本检查与更新

- **当前版本**：见本仓库 `package.json` / `VERSION` / 应用关于对话框中的版本号。
- **检查最新版**：打开 [GitHub Releases](https://github.com/gatesenman/agent-copilot/releases/latest)，或在桌面应用中使用 **帮助 → 检查更新…**（若提供）。
- **在线更新**：桌面安装版可从关于/帮助入口下载最新 Release 安装包并打开安装；库与 CLI 请使用对应包管理器或 `git pull` 后按文档重新安装。
- **命令行检查（可选）**：

```bash
curl -s https://api.github.com/repos/gatesenman/agent-copilot/releases/latest | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tag_name'), d.get('html_url'))"
```

## 版权说明

Copyright © 2026 gaosichun540（ken · https://x.com/gaosichun540）

