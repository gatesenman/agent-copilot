# agent-copilot

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

企業級 AI Agent Copilot 元件庫（Vue 3 + Java 參考後端）

企業級 AI Agent Copilot 元件庫 · Vue 3 · TypeScript

一套面向企業 AI 助手 / Agentic 工作檯場景的 Vue 3 元件庫：**67 個元件**、**16 種結構化載荷卡**、**30+ 協議預設**（模型協議 / Agent 框架 / 互操作協議），內建 AG-UI 事件流協議、HITL 人機協同中斷、生成式 UI、多會話管理與主題系統，並附帶 Java 參考後端與完整演示站。

- **對話核心**：CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot 四種接入形態，從懸浮球到一體化工作檯
- **Agentic 工作檯**：執行步驟日誌、任務/計劃跟蹤（可編輯審批）、變更 Diff 審查、檢查點回滾、真實終端（ANSI 解析 / 命令歷史）、文件與瀏覽器面板
- **生成式 UI**：16 種結構化載荷卡（圖表 / 表格 / 程式碼 / Diff / SQL / 終端 / 時間線 / 指標 / 引用 / 對比 / 音影片 / 表單等），支持自定義載荷渲染器註冊
- **輸入增強**：斜槓命令、@ 提及、# 引用、附件、語音、深度思考開關、AI 寫作輔助（Tab 續寫）、命令面板
- **HITL 人機協同**：工具審批卡、AI 表單（16 種控件 + 字段校驗 + AI 檢查閉環）、計劃審查、澄清卡
- **協議層**：AG-UI 事件流（26 種事件），適配 OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP 等 30+ 預設，瀏覽器直連或 HTTP 後端兩種運行時
- **工程質量**：焦點圈定無障礙、長會話虛擬化、錯誤邊界降級、69 項單測、vue-tsc 嚴格類型

```bash
pnpm start:all

pnpm status:all
pnpm stop:all
```

腳本會自動檢查並安裝缺失的依賴（JDK / node_modules / 後端 jar），日誌輸出到 `logs/`。

不要把真實密鑰提交到倉庫。Java 後端讀取環境變量 `SILICONFLOW_API_KEY`；瀏覽器演示可使用 `VITE_SILICONFLOW_API_KEY`（會被打進前端包，僅適合本地演示，生產請走 `http` 運行時由後端持有密鑰）。可複製 `.env.example` 爲 `.env` 後填寫。

```bash
export SILICONFLOW_API_KEY=your-key
```

## 介面截圖

![首頁](docs/screenshots/home.png)

*首頁*

![元件畫廊](docs/screenshots/gallery.png)

*元件畫廊*

![配置演練場](docs/screenshots/playground.png)

*配置演練場*

![協議測試](docs/screenshots/protocol.png)

*協議測試*

## 功能特色

- **對話核心**：CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot 四種接入形態，從懸浮球到一體化工作檯
- **Agentic 工作檯**：執行步驟日誌、任務/計劃跟蹤（可編輯審批）、變更 Diff 審查、檢查點回滾、真實終端（ANSI 解析 / 命令歷史）、文件與瀏覽器面板
- **生成式 UI**：16 種結構化載荷卡（圖表 / 表格 / 程式碼 / Diff / SQL / 終端 / 時間線 / 指標 / 引用 / 對比 / 音影片 / 表單等），支持自定義載荷渲染器註冊
- **輸入增強**：斜槓命令、@ 提及、# 引用、附件、語音、深度思考開關、AI 寫作輔助（Tab 續寫）、命令面板
- **HITL 人機協同**：工具審批卡、AI 表單（16 種控件 + 字段校驗 + AI 檢查閉環）、計劃審查、澄清卡
- **協議層**：AG-UI 事件流（26 種事件），適配 OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP 等 30+ 預設，瀏覽器直連或 HTTP 後端兩種運行時
- **工程質量**：焦點圈定無障礙、長會話虛擬化、錯誤邊界降級、69 項單測、vue-tsc 嚴格類型

## 重要說明

```bash
- pnpm status:all
pnpm stop:all
```

The script checks for and installs missing dependencies (JDK / node_modules / backend jar) and writes logs to `logs/`.

## 執行環境

- **Vue 3.5** + **TypeScript** + **Vite 6**, `vue-router`
- Rendering: `marked` (Markdown), `katex` (math), `mermaid` (diagrams)
- Tests and types: **Vitest**, **vue-tsc**
- Reference backends: `java-backend/` (Spring Boot / WebFlux, Maven) and `server/agent-backend.mjs` (Node, mounted as Vite middleware)
- Package manager: **pnpm 10+** (`pnpm-workspace.yaml` only declares `onlyBuiltDependencies`; pnpm 9 fails with `packages field missing or empty`)

## 設定

不要把真實密鑰提交到倉庫。Java 後端讀取環境變量 `SILICONFLOW_API_KEY`；瀏覽器演示可使用 `VITE_SILICONFLOW_API_KEY`（會被打進前端包，僅適合本地演示，生產請走 `http` 運行時由後端持有密鑰）。可複製 `.env.example` 爲 `.env` 後填寫。

```bash
export SILICONFLOW_API_KEY=your-key
```

## 技術棧

- Vue 3.5 + TypeScript + Vite 6, vue-router
- Rendering: marked (Markdown), katex (math), mermaid (diagrams)
- Tests and types: Vitest, vue-tsc
- Reference backends: java-backend/ (Spring Boot / WebFlux, Maven) and server/agent-backend.mjs (Node, mounted as Vite middleware)
- Package manager: pnpm 10+ (pnpm-workspace.yaml only declares onlyBuiltDependencies; pnpm 9 fails with packages field missing or empty)

## 相關文件

- [更新日誌](CHANGELOG.md)

## 貢獻

歡迎透過 Issue 和 Pull Request 參與，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。安全問題請按 [SECURITY.md](SECURITY.md) 私下回報。參與時請遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全性

請透過 [GitHub Security Advisories](https://github.com/gatesenman/agent-copilot/security/advisories/new) 私下回報安全漏洞，不要在公開 Issue 中回報。詳見 [SECURITY.md](SECURITY.md)。

## 授權條款

本專案使用 MIT 授權條款。詳見 [LICENSE](LICENSE) 檔案。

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

