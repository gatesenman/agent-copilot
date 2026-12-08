# agent-copilot

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Biblioteca de componentes de copiloto de agente de IA Vue 3 empresarial, con un servidor de referencia Java

Biblioteca de componentes de copiloto de agentes de IA empresarial · Vue 3 · TypeScript

[简体中文](README.md) · **English**

Una biblioteca de componentes Vue 3 para asistentes de IA empresariales y bancos de trabajo de agentes: **67 componentes**, **16 tarjetas de carga útil estructurada** y **más de 30 preajustes de protocolo** (protocolos de modelo / marcos de agentes / protocolos de interoperabilidad), con el protocolo de flujo de eventos AG-UI, interrupciones HITL (humano en el bucle), IU generativa, gestión de varias sesiones y un sistema de temas integrados — más un servidor de referencia en Java y un sitio de demostración completo.

> La interfaz del sitio de demostración está en chino; los propios componentes incluyen las configuraciones regionales `zh-CN` y `en-US`. Las capturas de abajo son del sitio de demostración real.

## Capturas de pantalla

![Inicio](docs/screenshots/home.png)

*Inicio*

![Galería de componentes](docs/screenshots/gallery.png)

*Galería de componentes*

![Zona de pruebas](docs/screenshots/playground.png)

*Zona de pruebas*

![Pruebas de protocolo](docs/screenshots/protocol.png)

*Pruebas de protocolo*

## Funciones

- **Núcleo de chat**: cuatro formas de integración — CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot — desde un botón flotante hasta un banco de trabajo todo en uno
- **Banco de trabajo agéntico**: registro de pasos de ejecución, seguimiento de tareas / planes (editable, con aprobación), revisión de diferencias de cambios, reversión de puntos de control, un terminal real (análisis ANSI / historial de comandos), paneles de archivos y de navegador
- **IU generativa**: 16 tarjetas de carga estructurada (gráfico / tabla / código / diferencia / SQL / terminal / cronología / métricas / cita / comparación / audio-vídeo / formulario, …) con registro de renderizadores de carga personalizados
- **Mejoras de entrada**: comandos de barra, menciones @, referencias #, adjuntos, voz, un conmutador de pensamiento profundo, ayuda de escritura con IA (completar con Tab), paleta de comandos
- **HITL**: tarjetas de aprobación de herramientas, formularios de IA (16 controles + validación de campos + bucle de comprobación de IA), revisión del plan, tarjetas de aclaración
- **Capa de protocolo**: flujo de eventos AG-UI (26 tipos de evento), preajustes para OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP y más de 30 más, con un tiempo de ejecución directo en el navegador o un tiempo de ejecución de backend HTTP
- **Calidad de ingeniería**: accesibilidad con trampa de foco, conversaciones largas virtualizadas, reservas de frontera de error, 69 pruebas unitarias, tipos estrictos de vue-tsc

## Notas importantes

```bash
- pnpm status:all
pnpm stop:all
```

El script comprueba e instala las dependencias que falten (JDK / node_modules / jar del backend) y escribe registros en `logs/`.

## Requisitos

- **Vue 3.5** + **TypeScript** + **Vite 6**, `vue-router`
- Renderizado: `marked` (Markdown), `katex` (matemáticas), `mermaid` (diagramas)
- Pruebas y tipos: **Vitest**, **vue-tsc**
- Servidores de referencia: `java-backend/` (Spring Boot / WebFlux, Maven) y `server/agent-backend.mjs` (Node, montado como middleware de Vite)
- Gestor de paquetes: **pnpm 10+** (`pnpm-workspace.yaml` solo declara `onlyBuiltDependencies`; pnpm 9 falla con `packages field missing or empty`)

## Configuración

Más de 40 opciones ajustadas en vivo: forma de la vista previa (banco de trabajo / chat), conmutadores por panel de la barra superior / riel izquierdo / riel derecho, mejoras de entrada, widgets flotantes y políticas de comportamiento agéntico, con el código de configuración generado al mismo tiempo.

## Stack tecnológico

- Vue 3.5 + TypeScript + Vite 6, vue-router
- Renderizado: marked (Markdown), katex (matemáticas), mermaid (diagramas)
- Pruebas y tipos: Vitest, vue-tsc
- Servidores de referencia: java-backend/ (Spring Boot / WebFlux, Maven) y server/agent-backend.mjs (Node, montado como middleware de Vite)
- Gestor de paquetes: pnpm 10+ (pnpm-workspace.yaml solo declara onlyBuiltDependencies; pnpm 9 falla con el campo packages ausente o vacío)

## Documentación

- [Registro de cambios](CHANGELOG.md)

## Contribuir

Se aceptan incidencias y solicitudes de incorporación. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Si existe [SECURITY.md](SECURITY.md), informe los problemas de seguridad en privado según ese documento, y siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) al participar.

## Licencia

Este repositorio no incluye un archivo LICENSE, por lo que la licencia no está especificada.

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

