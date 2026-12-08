# agent-copilot

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Java 참조 백엔드가 있는 엔터프라이즈 Vue 3 AI 에이전트 코파일럿 컴포넌트 라이브러리

엔터프라이즈 AI 에이전트 코파일럿 구성 요소 라이브러리 · Vue 3 · TypeScript

[简体中文](README.md) · **English**

엔터프라이즈 AI 어시스턴트와 에이전트 작업대를 위한 Vue 3 구성 요소 라이브러리: **구성 요소 67개**, **구조화된 페이로드 카드 16개**, **프로토콜 프리셋 30개 이상**(모델 프로토콜 / 에이전트 프레임워크 / 상호운용 프로토콜). AG-UI 이벤트 스트림 프로토콜, HITL(인간 개입) 중단, 생성형 UI, 다중 세션 관리, 테마 시스템이 내장되어 있으며, Java 참조 백엔드와 전체 데모 사이트도 있습니다.

> 데모 사이트 UI는 중국어입니다. 구성 요소 자체는 `zh-CN`과 `en-US` 로케일을 제공합니다. 아래 스크린샷은 실제 데모 사이트에서 찍은 것입니다.

## 스크린샷

![홈](docs/screenshots/home.png)

*홈*

![구성 요소 갤러리](docs/screenshots/gallery.png)

*구성 요소 갤러리*

![플레이그라운드](docs/screenshots/playground.png)

*플레이그라운드*

![프로토콜 시험](docs/screenshots/protocol.png)

*프로토콜 시험*

## 기능

- **채팅 핵심**: 네 가지 통합 형태 — CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot — 떠 있는 단추부터 일체형 작업대까지
- **에이전트 작업대**: 실행 단계 로그, 작업 / 계획 추적(편집 가능, 승인 포함), 변경 차이 검토, 검사점 롤백, 실제 터미널(ANSI 구문 분석 / 명령 이력), 파일과 브라우저 패널
- **생성 UI**: 구조화된 페이로드 카드 16개(차트 / 표 / 코드 / 차이 / SQL / 터미널 / 타임라인 / 지표 / 인용 / 비교 / 오디오·비디오 / 양식, …). 사용자 지정 페이로드 렌더러 등록 포함
- **입력 강화**: 슬래시 명령, @ 언급, # 참조, 첨부, 음성, 깊은 생각 전환, AI 작성 지원(Tab 완성), 명령 팔레트
- **HITL**: 도구 승인 카드, AI 양식(컨트롤 16개 + 필드 검증 + AI 확인 루프), 계획 검토, 명확화 카드
- **프로토콜 계층**: AG-UI 이벤트 스트림(이벤트 유형 26개). OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP 등 30개 이상의 프리셋. 브라우저 직접 런타임 또는 HTTP 백엔드 런타임.
- **공학 품질**: 포커스 트랩 접근성, 긴 대화의 가상화, 오류 경계 대체, 단위 시험 69개, 엄격한 vue-tsc 형식

## 중요 안내

```bash
- pnpm status:all
pnpm stop:all
```

스크립트는 빠진 의존성(JDK / node_modules / 백엔드 jar)을 확인하고 설치하며, 로그를 `logs/`에 씁니다.

## 요구 사항

- **Vue 3.5** + **TypeScript** + **Vite 6**, `vue-router`
- 렌더링: `marked`(Markdown), `katex`(수식), `mermaid`(다이어그램)
- 테스트와 형식: **Vitest**, **vue-tsc**
- 참조 백엔드: `java-backend/`(Spring Boot / WebFlux, Maven)와 `server/agent-backend.mjs`(Node, Vite 미들웨어로 마운트)
- 패키지 관리자: **pnpm 10+**(`pnpm-workspace.yaml`은 `onlyBuiltDependencies`만 선언. pnpm 9는 `packages field missing or empty`로 실패합니다)

## 구성

실시간으로 조정되는 옵션 40개 이상: 미리보기 형태(작업대 / 채팅), 상단 바 / 왼쪽 레일 / 오른쪽 레일의 패널별 전환, 입력 강화, 떠 있는 위젯, 에이전트 행동 정책. 구성 코드도 함께 생성됩니다.

## 기술 스택

- Vue 3.5 + TypeScript + Vite 6, vue-router
- 렌더링: marked(Markdown), katex(수식), mermaid(다이어그램)
- 테스트와 타입: Vitest, vue-tsc
- 참조 백엔드: java-backend/(Spring Boot / WebFlux, Maven)와 server/agent-backend.mjs(Node, Vite 미들웨어로 마운트)
- 패키지 관리자: pnpm 10 이상(pnpm-workspace.yaml은 onlyBuiltDependencies만 선언합니다. pnpm 9는 packages 필드가 없거나 비어 있어 실패합니다)

## 관련 문서

- [변경 기록](CHANGELOG.md)

## 기여

이슈와 풀 리퀘스트를 환영합니다. 자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요. [SECURITY.md](SECURITY.md)가 있으면 그 안내에 따라 보안 문제를 비공개로 보고하고, 참여 시 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)를 지켜 주세요.

## 라이선스

이 저장소에는 LICENSE 파일이 없어 라이선스가 지정되지 않았습니다.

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

