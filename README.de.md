# agent-copilot

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md) · [Русский](README.ru.md)

Unternehmens-Komponentenbibliothek für einen Vue-3-KI-Agenten-Copiloten, mit einem Java-Referenzbackend

Komponentenbibliothek für Unternehmens-KI-Agenten-Copiloten · Vue 3 · TypeScript

[简体中文](README.md) · **English**

Eine Vue-3-Komponentenbibliothek für unternehmenstaugliche KI-Assistenten und Agenten-Arbeitsbänke: **67 Komponenten**, **16 strukturierte Nutzlastkarten** und **über 30 Protokollvoreinstellungen** (Modellprotokolle / Agentenrahmen / Interoperabilitätsprotokolle), mit dem AG-UI-Ereignisstromprotokoll, HITL-Unterbrechungen (Mensch in der Schleife), generativer Oberfläche, Mehrsitzungsverwaltung und einem Themensystem fest eingebaut — plus einem Java-Referenzbackend und einer vollständigen Demoseite.

> Die Oberfläche der Demoseite ist auf Chinesisch; die Komponenten selbst liefern die Gebietsschemata `zh-CN` und `en-US`. Die Bildschirmfotos darunter stammen von der echten Demoseite.

## Screenshots

![Start](docs/screenshots/home.png)

*Start*

![Komponentengalerie](docs/screenshots/gallery.png)

*Komponentengalerie*

![Spielwiese](docs/screenshots/playground.png)

*Spielwiese*

![Protokolltests](docs/screenshots/protocol.png)

*Protokolltests*

## Funktionen

- **Chat-Kern**: vier Integrationsformen — CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot — von einer schwebenden Schaltfläche bis zu einer Alles-in-einem-Werkbank
- **Agentische Werkbank**: Ausführungsschrittprotokoll, Aufgaben- / Planverfolgung (bearbeitbar, mit Freigabe), Prüfung der Änderungsunterschiede, Zurücksetzen von Prüfpunkten, ein echtes Terminal (ANSI-Auswertung / Befehlsverlauf), Datei- und Browserleisten
- **Generative Oberfläche**: 16 strukturierte Nutzlastkarten (Diagramm / Tabelle / Code / Unterschied / SQL / Terminal / Zeitlinie / Kennzahlen / Zitat / Vergleich / Audio-Video / Formular, …) mit Registrierung benutzerdefinierter Nutzlast-Renderer
- **Eingabeerweiterungen**: Schrägstrichbefehle, @-Erwähnungen, #-Verweise, Anhänge, Stimme, ein Schalter für tiefes Nachdenken, KI-Schreibhilfe (Tab-Vervollständigung), Befehlspalette
- **HITL**: Werkzeugfreigabekarten, KI-Formulare (16 Steuerelemente + Feldprüfung + KI-Prüfschleife), Planprüfung, Klärungskarten
- **Protokollebene**: AG-UI-Ereignisstrom (26 Ereignistypen), Voreinstellungen für OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP und mehr als 30 weitere, mit einer browserdirekten Laufzeit oder einer HTTP-Backend-Laufzeit
- **Ingenieurqualität**: Barrierefreiheit mit Fokusfalle, virtualisierte lange Gespräche, Fehlergrenzen-Rückfälle, 69 Unit-Tests, strenge vue-tsc-Typen

## Wichtige Hinweise

```bash
- pnpm status:all
pnpm stop:all
```

Das Skript prüft und installiert fehlende Abhängigkeiten (JDK / node_modules / Backend-jar) und schreibt Protokolle nach `logs/`.

## Voraussetzungen

- **Vue 3.5** + **TypeScript** + **Vite 6**, `vue-router`
- Darstellung: `marked` (Markdown), `katex` (Mathematik), `mermaid` (Diagramme)
- Tests und Typen: **Vitest**, **vue-tsc**
- Referenz-Backends: `java-backend/` (Spring Boot / WebFlux, Maven) und `server/agent-backend.mjs` (Node, als Vite-Middleware eingehängt)
- Paketverwalter: **pnpm 10+** (`pnpm-workspace.yaml` deklariert nur `onlyBuiltDependencies`; pnpm 9 scheitert mit `packages field missing or empty`)

## Konfiguration

Über 40 live abgestimmte Optionen: Vorschaugestalt (Werkbank / Chat), Umschalter je Leiste für die obere Leiste / linke Schiene / rechte Schiene, Eingabeverbesserungen, schwebende Steuerelemente und agentische Verhaltensrichtlinien, wobei der Konfigurationscode zugleich erzeugt wird.

## Technik

- Vue 3.5 + TypeScript + Vite 6, vue-router
- Darstellung: marked (Markdown), katex (Mathematik), mermaid (Diagramme)
- Tests und Typen: Vitest, vue-tsc
- Referenz-Backends: java-backend/ (Spring Boot / WebFlux, Maven) und server/agent-backend.mjs (Node, als Vite-Middleware eingebunden)
- Paketmanager: pnpm 10+ (pnpm-workspace.yaml deklariert nur onlyBuiltDependencies; pnpm 9 scheitert, wenn das Feld packages fehlt oder leer ist)

## Dokumentation

- [Änderungsprotokoll](CHANGELOG.md)

## Mitwirken

Issues und Pull Requests sind willkommen. Siehe [CONTRIBUTING.md](CONTRIBUTING.md). Falls [SECURITY.md](SECURITY.md) vorhanden ist, melden Sie Sicherheitsprobleme vertraulich gemäß dieser Datei, und halten Sie sich beim Mitwirken an [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Lizenz

Dieses Repository enthält keine LICENSE-Datei; die Lizenz ist daher nicht angegeben.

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

