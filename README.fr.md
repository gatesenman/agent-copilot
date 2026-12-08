# agent-copilot

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Bibliothèque de composants de copilote d'agent IA Vue 3 d'entreprise, avec un serveur de référence Java

Bibliothèque de composants de copilote d'agents IA d'entreprise · Vue 3 · TypeScript

[简体中文](README.md) · **English**

Une bibliothèque de composants Vue 3 pour les assistants IA d'entreprise et les ateliers d'agents : **67 composants**, **16 cartes de charge utile structurée** et **plus de 30 préréglages de protocole** (protocoles de modèle / cadres d'agents / protocoles d'interopérabilité), avec le protocole de flux d'événements AG-UI, les interruptions HITL (humain dans la boucle), l'IU générative, la gestion de plusieurs sessions et un système de thèmes intégrés — plus un serveur de référence Java et un site de démonstration complet.

> L'interface du site de démonstration est en chinois ; les composants eux-mêmes livrent les locales `zh-CN` et `en-US`. Les captures ci-dessous proviennent du vrai site de démonstration.

## Captures d'écran

![Accueil](docs/screenshots/home.png)

*Accueil*

![Galerie de composants](docs/screenshots/gallery.png)

*Galerie de composants*

![Aire de jeu](docs/screenshots/playground.png)

*Aire de jeu*

![Tests de protocole](docs/screenshots/protocol.png)

*Tests de protocole*

## Fonctionnalités

- **Cœur de discussion** : quatre formes d'intégration — CopilotChat / CopilotSidebar / CopilotPopup / AgentCopilot — d'un bouton flottant à un banc de travail tout-en-un
- **Plan de travail agentique** : journal des étapes d'exécution, suivi des tâches / plans (éditable, avec approbation), relecture des différences de changements, retour arrière des points de contrôle, un vrai terminal (analyse ANSI / historique des commandes), panneaux de fichiers et de navigateur
- **IU générative** : 16 cartes de charge utile structurée (graphique / tableau / code / différence / SQL / terminal / chronologie / indicateurs / citation / comparaison / audio-vidéo / formulaire, …) avec enregistrement de rendus de charge utile personnalisés
- **Améliorations de saisie** : commandes slash, mentions @, références #, pièces jointes, voix, un basculeur de réflexion approfondie, aide à l'écriture IA (complétion Tab), palette de commandes
- **HITL** : cartes d'approbation d'outils, formulaires IA (16 commandes + validation des champs + boucle de contrôle IA), relecture du plan, cartes de clarification
- **Couche de protocole** : flux d'événements AG-UI (26 types d'événement), préréglages pour OpenAI / Anthropic / DeepSeek / Qwen / A2A / MCP / ACP et plus de 30 autres, avec un runtime direct dans le navigateur ou un runtime de backend HTTP
- **Qualité d'ingénierie** : accessibilité par piège de focus, conversations longues virtualisées, bascules de frontière d'erreur, 69 tests unitaires, types stricts vue-tsc

## Notes importantes

```bash
- pnpm status:all
pnpm stop:all
```

Le script vérifie et installe les dépendances manquantes (JDK / node_modules / jar du backend) et écrit les journaux dans `logs/`.

## Prérequis

- **Vue 3.5** + **TypeScript** + **Vite 6**, `vue-router`
- Rendu : `marked` (Markdown), `katex` (mathématiques), `mermaid` (diagrammes)
- Tests et types : **Vitest**, **vue-tsc**
- Serveurs de référence : `java-backend/` (Spring Boot / WebFlux, Maven) et `server/agent-backend.mjs` (Node, monté comme intergiciel Vite)
- Gestionnaire de paquets : **pnpm 10+** (`pnpm-workspace.yaml` ne déclare que `onlyBuiltDependencies` ; pnpm 9 échoue avec `packages field missing or empty`)

## Configuration

Plus de 40 options réglées en direct : forme de l'aperçu (plan de travail / discussion), bascules par panneau de la barre supérieure / rail gauche / rail droit, améliorations de saisie, widgets flottants et politiques de comportement agentique, le code de configuration étant généré en même temps.

## Pile technique

- Vue 3.5 + TypeScript + Vite 6, vue-router
- Rendu : marked (Markdown), katex (mathématiques), mermaid (diagrammes)
- Tests et types : Vitest, vue-tsc
- Serveurs de référence : java-backend/ (Spring Boot / WebFlux, Maven) et server/agent-backend.mjs (Node, monté comme intergiciel Vite)
- Gestionnaire de paquets : pnpm 10+ (pnpm-workspace.yaml ne déclare que onlyBuiltDependencies ; pnpm 9 échoue avec le champ packages manquant ou vide)

## Documentation

- [Journal des modifications](CHANGELOG.md)

## Contribution

Les issues et les pull requests sont les bienvenues. Voir [CONTRIBUTING.md](CONTRIBUTING.md). Si [SECURITY.md](SECURITY.md) existe, signalez les problèmes de sécurité en privé selon ce document, et respectez [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) lorsque vous participez.

## Licence

Ce dépôt n'inclut pas de fichier LICENSE ; la licence n'est donc pas spécifiée.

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

