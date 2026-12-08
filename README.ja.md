# agent-copilot

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Java 参照バックエンド付きの、企業向け Vue 3 AI エージェントコパイロットコンポーネントライブラリ

エンタープライズ向け AI エージェント・コパイロットのコンポーネントライブラリ · Vue 3 · TypeScript

[简体中文](README.md) · **English**

エンタープライズ向け AI アシスタントとエージェント作業台のための Vue 3 コンポーネントライブラリ：**67 コンポーネント**、**16 の構造化ペイロードカード**、**30 以上のプロトコルプリセット**（モデルプロトコル / エージェントフレームワーク / 相互運用プロトコル）。AG-UI イベントストリームプロトコル、HITL（ヒューマン・イン・ザ・ループ）割り込み、生成 UI、複数セッション管理、テーマシステムを内蔵し、Java の参照バックエンドと完全なデモサイトもあります。

> デモサイトの UI は中国語です。コンポーネント自体は `zh-CN` と `en-US` のロケールを同梱します。以下のスクリーンショットは実際のデモサイトからのものです。

## スクリーンショット

![ホーム](docs/screenshots/home.png)

*ホーム*

![コンポーネントギャラリー](docs/screenshots/gallery.png)

*コンポーネントギャラリー*

![プレイグラウンド](docs/screenshots/playground.png)

*プレイグラウンド*

![プロトコル試験](docs/screenshots/protocol.png)

*プロトコル試験*

## 機能

- **チャットの中核**：4 つの組み込み形 — CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot — 浮かぶボタンから一体型作業台まで
- **エージェント作業台**：実行ステップのログ、タスク / 計画の追跡（編集可能、承認付き）、変更差分のレビュー、チェックポイントの巻き戻し、本物の端末（ANSI 解析 / コマンド履歴）、ファイルとブラウザのパネル
- **生成 UI**：16 の構造化ペイロードカード（チャート / 表 / コード / 差分 / SQL / 端末 / タイムライン / 指標 / 引用 / 比較 / 音声・映像 / フォーム、…）。カスタムペイロード描画器の登録付き
- **入力の強化**：スラッシュコマンド、@ メンション、# 参照、添付、音声、深い思考の切替、AI 執筆支援（Tab 補完）、コマンドパレット
- **HITL**：ツール承認カード、AI フォーム（16 のコントロール + 欄の検証 + AI 確認ループ）、計画レビュー、確認カード
- **プロトコル層**：AG-UI イベントストリーム（26 種のイベント）。OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP など 30 以上のプリセット。ブラウザ直結ランタイムまたは HTTP バックエンドランタイム。
- **工学品質**：フォーカストラップによるアクセシビリティ、長い会話の仮想化、エラー境界のフォールバック、単体試験 69、厳密な vue-tsc 型

## 注意事項

```bash
- pnpm status:all
pnpm stop:all
```

スクリプトは欠けている依存関係（JDK / node_modules / バックエンド jar）を確認して入れ、ログを `logs/` に書き出します。

## 動作環境

- **Vue 3.5** + **TypeScript** + **Vite 6**、`vue-router`
- 描画：`marked`（Markdown）、`katex`（数式）、`mermaid`（図）
- 試験と型：**Vitest**、**vue-tsc**
- 参照バックエンド：`java-backend/`（Spring Boot / WebFlux、Maven）と `server/agent-backend.mjs`（Node、Vite ミドルウェアとしてマウント）
- パッケージ管理：**pnpm 10+**（`pnpm-workspace.yaml` は `onlyBuiltDependencies` だけを宣言。pnpm 9 は `packages field missing or empty` で失敗します）

## 設定

ライブで調整できる 40 以上のオプション：プレビュー形状（作業台 / チャット）、上バー / 左レール / 右レールのパネルごとの切り替え、入力の強化、フローティングウィジェット、エージェント的な振る舞いの方針。設定コードも合わせて生成されます。

## 技術スタック

- Vue 3.5 + TypeScript + Vite 6、vue-router
- 描画：marked（Markdown）、katex（数式）、mermaid（図）
- 試験と型：Vitest、vue-tsc
- 参照バックエンド：java-backend/（Spring Boot / WebFlux、Maven）と server/agent-backend.mjs（Node、Vite ミドルウェアとしてマウント）
- パッケージマネージャ：pnpm 10 以上（pnpm-workspace.yaml は onlyBuiltDependencies だけを宣言。pnpm 9 は packages 欄が欠けているか空であるとして失敗します）

## 関連ドキュメント

- [変更履歴](CHANGELOG.md)

## 貢献

Issue とプルリクエストを歓迎します。詳細は [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。 [SECURITY.md](SECURITY.md) がある場合は、その手順に従ってセキュリティ問題を非公開で報告し、参加時は [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) を守ってください。

## ライセンス

このリポジトリには LICENSE ファイルがなく、ライセンスは未指定です。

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

