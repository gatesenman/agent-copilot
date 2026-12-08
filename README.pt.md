# agent-copilot

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Русский](README.ru.md)

Biblioteca de componentes de copiloto de agente de IA Vue 3 empresarial, com um servidor de referência Java

Biblioteca de componentes de copiloto de agentes de IA empresarial · Vue 3 · TypeScript

[简体中文](README.md) · **English**

Uma biblioteca de componentes Vue 3 para assistentes de IA empresariais e bancadas de agentes: **67 componentes**, **16 cartões de carga útil estruturada** e **mais de 30 predefinições de protocolo** (protocolos de modelo / enquadramentos de agentes / protocolos de interoperabilidade), com o protocolo de fluxo de eventos AG-UI, interrupções HITL (humano no ciclo), IU gerativa, gestão de várias sessões e um sistema de temas embutidos — mais um servidor de referência Java e um sítio de demonstração completo.

> A interface do sítio de demonstração está em chinês; os próprios componentes incluem as localizações `zh-CN` e `en-US`. As capturas abaixo são do sítio de demonstração real.

## Capturas de ecrã

![Início](docs/screenshots/home.png)

*Início*

![Galeria de componentes](docs/screenshots/gallery.png)

*Galeria de componentes*

![Área de testes](docs/screenshots/playground.png)

*Área de testes*

![Testes de protocolo](docs/screenshots/protocol.png)

*Testes de protocolo*

## Funcionalidades

- **Núcleo de conversação**: quatro formas de integração — CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot — de um botão flutuante a uma bancada tudo-em-um
- **Bancada agêntica**: registo de passos de execução, acompanhamento de tarefas / planos (editável, com aprovação), revisão das diferenças de alterações, reversão de pontos de verificação, um terminal real (análise ANSI / histórico de comandos), painéis de ficheiros e de navegador
- **IU generativa**: 16 cartões de carga estruturada (gráfico / tabela / código / diferença / SQL / terminal / cronologia / métricas / citação / comparação / áudio-vídeo / formulário, …) com registo de renderizadores de carga personalizados
- **Melhorias de entrada**: comandos de barra, menções @, referências #, anexos, voz, um comutador de pensamento profundo, ajuda de escrita com IA (completação Tab), paleta de comandos
- **HITL**: cartões de aprovação de ferramentas, formulários de IA (16 controlos + validação de campos + ciclo de verificação de IA), revisão do plano, cartões de clarificação
- **Camada de protocolo**: fluxo de eventos AG-UI (26 tipos de evento), predefinições para OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP e mais de 30 outras, com um runtime direto no navegador ou um runtime de backend HTTP
- **Qualidade de engenharia**: acessibilidade com armadilha de foco, conversas longas virtualizadas, reservas de fronteira de erro, 69 testes unitários, tipos rigorosos vue-tsc

## Notas importantes

```bash
- pnpm status:all
pnpm stop:all
```

O script verifica e instala as dependências em falta (JDK / node_modules / jar do backend) e escreve os registos em `logs/`.

## Requisitos

- **Vue 3.5** + **TypeScript** + **Vite 6**, `vue-router`
- Renderização: `marked` (Markdown), `katex` (matemática), `mermaid` (diagramas)
- Testes e tipos: **Vitest**, **vue-tsc**
- Servidores de referência: `java-backend/` (Spring Boot / WebFlux, Maven) e `server/agent-backend.mjs` (Node, montado como middleware Vite)
- Gestor de pacotes: **pnpm 10+** (`pnpm-workspace.yaml` declara apenas `onlyBuiltDependencies`; o pnpm 9 falha com `packages field missing or empty`)

## Configuração

Mais de 40 opções afinadas em direto: forma da pré-visualização (bancada / conversa), comutadores por painel da barra superior / calha esquerda / calha direita, melhorias de entrada, widgets flutuantes e políticas de comportamento agêntico, com o código de configuração gerado ao mesmo tempo.

## Stack tecnológica

- Vue 3.5 + TypeScript + Vite 6, vue-router
- Renderização: marked (Markdown), katex (matemática), mermaid (diagramas)
- Testes e tipos: Vitest, vue-tsc
- Servidores de referência: java-backend/ (Spring Boot / WebFlux, Maven) e server/agent-backend.mjs (Node, montado como middleware Vite)
- Gestor de pacotes: pnpm 10+ (pnpm-workspace.yaml declara apenas onlyBuiltDependencies; o pnpm 9 falha com o campo packages em falta ou vazio)

## Documentação

- [Registo de alterações](CHANGELOG.md)

## Contribuir

Issues e pull requests são bem-vindos. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Se existir [SECURITY.md](SECURITY.md), reporte problemas de segurança em privado conforme esse ficheiro, e siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) ao participar.

## Licença

Este repositório não inclui um ficheiro LICENSE, pelo que a licença não está especificada.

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

