# agent-copilot

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

企业级 AI Agent Copilot 组件库（Vue 3 + Java 参考后端）

企业级 AI Agent Copilot 组件库 · Vue 3 · TypeScript

一套面向企业 AI 助手 / Agentic 工作台场景的 Vue 3 组件库：**67 个组件**、**16 种结构化载荷卡**、**30+ 协议预设**（模型协议 / Agent 框架 / 互操作协议），内置 AG-UI 事件流协议、HITL 人机协同中断、生成式 UI、多会话管理与主题系统，并附带 Java 参考后端与完整演示站。

- **对话核心**：CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot 四种接入形态，从悬浮球到一体化工作台
- **Agentic 工作台**：执行步骤日志、任务/计划跟踪（可编辑审批）、变更 Diff 审查、检查点回滚、真实终端（ANSI 解析 / 命令历史）、文件与浏览器面板
- **生成式 UI**：16 种结构化载荷卡（图表 / 表格 / 代码 / Diff / SQL / 终端 / 时间线 / 指标 / 引用 / 对比 / 音视频 / 表单等），支持自定义载荷渲染器注册
- **输入增强**：斜杠命令、@ 提及、# 引用、附件、语音、深度思考开关、AI 写作辅助（Tab 续写）、命令面板
- **HITL 人机协同**：工具审批卡、AI 表单（16 种控件 + 字段校验 + AI 检查闭环）、计划审查、澄清卡
- **协议层**：AG-UI 事件流（26 种事件），适配 OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP 等 30+ 预设，浏览器直连或 HTTP 后端两种运行时
- **工程质量**：焦点圈定无障碍、长会话虚拟化、错误边界降级、69 项单测、vue-tsc 严格类型

```bash
pnpm start:all

pnpm status:all
pnpm stop:all
```

脚本会自动检查并安装缺失的依赖（JDK / node_modules / 后端 jar），日志输出到 `logs/`。

不要把真实密钥提交到仓库。Java 后端读取环境变量 `SILICONFLOW_API_KEY`；浏览器演示可使用 `VITE_SILICONFLOW_API_KEY`（会被打进前端包，仅适合本地演示，生产请走 `http` 运行时由后端持有密钥）。可复制 `.env.example` 为 `.env` 后填写。

```bash
export SILICONFLOW_API_KEY=your-key
```

## 界面截图

![首页](docs/screenshots/home.png)

*首页*

![组件画廊](docs/screenshots/gallery.png)

*组件画廊*

![配置演练场](docs/screenshots/playground.png)

*配置演练场*

![协议测试](docs/screenshots/protocol.png)

*协议测试*

## 功能特性

- **对话核心**：CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot 四种接入形态，从悬浮球到一体化工作台
- **Agentic 工作台**：执行步骤日志、任务/计划跟踪（可编辑审批）、变更 Diff 审查、检查点回滚、真实终端（ANSI 解析 / 命令历史）、文件与浏览器面板
- **生成式 UI**：16 种结构化载荷卡（图表 / 表格 / 代码 / Diff / SQL / 终端 / 时间线 / 指标 / 引用 / 对比 / 音视频 / 表单等），支持自定义载荷渲染器注册
- **输入增强**：斜杠命令、@ 提及、# 引用、附件、语音、深度思考开关、AI 写作辅助（Tab 续写）、命令面板
- **HITL 人机协同**：工具审批卡、AI 表单（16 种控件 + 字段校验 + AI 检查闭环）、计划审查、澄清卡
- **协议层**：AG-UI 事件流（26 种事件），适配 OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP 等 30+ 预设，浏览器直连或 HTTP 后端两种运行时
- **工程质量**：焦点圈定无障碍、长会话虚拟化、错误边界降级、69 项单测、vue-tsc 严格类型

## 重要说明

```bash
- pnpm status:all
pnpm stop:all
```

The script checks for and installs missing dependencies (JDK / node_modules / backend jar) and writes logs to `logs/`.

## 运行环境

- **Vue 3.5** + **TypeScript** + **Vite 6**, `vue-router`
- Rendering: `marked` (Markdown), `katex` (math), `mermaid` (diagrams)
- Tests and types: **Vitest**, **vue-tsc**
- Reference backends: `java-backend/` (Spring Boot / WebFlux, Maven) and `server/agent-backend.mjs` (Node, mounted as Vite middleware)
- Package manager: **pnpm 10+** (`pnpm-workspace.yaml` only declares `onlyBuiltDependencies`; pnpm 9 fails with `packages field missing or empty`)

## 配置

不要把真实密钥提交到仓库。Java 后端读取环境变量 `SILICONFLOW_API_KEY`；浏览器演示可使用 `VITE_SILICONFLOW_API_KEY`（会被打进前端包，仅适合本地演示，生产请走 `http` 运行时由后端持有密钥）。可复制 `.env.example` 为 `.env` 后填写。

```bash
export SILICONFLOW_API_KEY=your-key
```

## 技术栈

- Vue 3.5 + TypeScript + Vite 6, vue-router
- Rendering: marked (Markdown), katex (math), mermaid (diagrams)
- Tests and types: Vitest, vue-tsc
- Reference backends: java-backend/ (Spring Boot / WebFlux, Maven) and server/agent-backend.mjs (Node, mounted as Vite middleware)
- Package manager: pnpm 10+ (pnpm-workspace.yaml only declares onlyBuiltDependencies; pnpm 9 fails with packages field missing or empty)

## 相关文档

- [更新日志](CHANGELOG.md)

## 贡献

欢迎通过 Issue 和 Pull Request 参与，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。参与时请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全

请通过 [GitHub Security Advisories](https://github.com/gatesenman/agent-copilot/security/advisories/new) 私下报告安全漏洞，不要在公开 Issue 中报告。详见 [SECURITY.md](SECURITY.md)。

## 许可证

本项目使用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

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

