# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Claude Code、Codex、Cursor で使えるデザインスキルを、インストールする前に試してみましょう。

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](../data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](../data/skills.json) [![Updates weekly](https://img.shields.io/badge/updates-weekly-4c6ef5)](#リストの更新方法) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](../LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](../CONTRIBUTING.md)

[English](../README.md) | [简体中文](README.zh-CN.md) | **日本語** | [Español](README.es.md) | [Français](README.fr.md) | [Русский](README.ru.md)

<a href="https://ai-design-skills.linklyai.page/ja"><img src="../assets/hero.webp" alt="8 つのデザインスキルのライブデモ：3D マテリアル、Web サイト、スライド、iOS 画面、図解、モーション、グラフ、ポスター" width="100%"></a>

[ランディングページ](https://ai-design-skills.linklyai.page/ja/frontend/frontend-design)の雰囲気を変えたり、[スライド](https://ai-design-skills.linklyai.page/ja/slides/frontend-slides)をめくったり、[3D モデル](https://ai-design-skills.linklyai.page/ja/3d/threejs-materials)の質感を変えたりできます。各デモにはプロンプトの例とインストールコマンドが付いています。

数万件のスキルの中から、自動チェックと人の目による審査で各分野のおすすめを厳選しています。Web サイト、スライド、図表、動画、3D など 11 分野をカバーし、毎週更新しています。

**[デモを試す](https://ai-design-skills.linklyai.page/ja)**

## スキルのインストール方法

ほとんどのスキルは [skills CLI](https://github.com/vercel-labs/skills) でインストールできます。Claude Code、Codex、Cursor、OpenCodeなどのエージェントに対応しています。

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

Claude Codeなら `~/.claude/skills/` に、他のエージェントなら各エージェントのスキル用ディレクトリに、スキルフォルダを直接コピーして使うこともできます。

<!-- LIST:START -->
## 目次

- [Webサイトとフロントエンド UI](#webサイトとフロントエンド-ui)
- [デザインレビューと仕上げ](#デザインレビューと仕上げ)
- [デザインシステムとブランド](#デザインシステムとブランド)
- [アニメーションとモーション](#アニメーションとモーション)
- [スライドとドキュメント](#スライドとドキュメント)
- [図解とフローチャート](#図解とフローチャート)
- [画像・ポスター・ロゴ](#画像ポスターロゴ)
- [動画](#動画)
- [Apple スタイルとモバイル UI](#apple-スタイルとモバイル-ui)
- [グラフとデータ可視化](#グラフとデータ可視化)
- [3D とモデリング](#3d-とモデリング)

## Webサイトとフロントエンド UI

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | コーディングエージェントに、アートディレクション、参考画像、ブラウザでの確認を提供し、ウェブサイトがAIで生成されたように見えなくなるようにします。 | 132k | 881k | 95 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/taste-skill) |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Web とモバイル向けの UI スタイル、カラーパレット、フォントの組み合わせ、UX ルールを検索できるライブラリです。 | 166k | 526k | 93 | [見る](https://ai-design-skills.linklyai.page/ja/apple/ui-ux-pro-max) |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | UI を構築または再設計する際に、個性的で意図の明確な視覚デザインを行うための Anthropic 製スキル。 | 210k | 1.3M | 92 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/frontend-design) |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | フロントエンドの設計、批評、監査、仕上げを行い、20以上のコマンドとAI設計特有の痕跡を検出するチェックを提供します。 | 129k | 502k | 92 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/impeccable) |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | shadcn のコンポーネントとプロジェクトを管理し、追加、検索、修正、デバッグ、スタイリング、UI 構成を行います（チャットインターフェースを含む）。 | 131k | 466k | 91 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/shadcn) |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | UIの仕上げ、コンポーネント設計、アニメーションの判断、そしてソフトウェアを心地よく感じさせる目立たない細部のための、Emil Kowalskiの設計エンジニアリング思想。 | 67k | 552k | 90 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/emil-design-eng) |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | 本番品質でアクセシブルかつレスポンシブなユーザー向けUIを構築する。 | 126k | 95.9k | 80 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/frontend-ui-engineering) |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | React、Tailwind、shadcn/ui を使って、複数のコンポーネントからなる HTML アーティファクトを構築します。 | 210k | 134k | 75 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/web-artifacts-builder) |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Stitch を使い、自律的なバトンパス型ループパターンで Web サイトを反復的に構築する方法をエージェントに教えます。外部サービスのアカウントが必要です。 | 18.6k | 64.3k | 66 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/stitch-loop) |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | shadcn/ui コンポーネントを使ったアプリケーションの統合と構築について、コンポーネントの発見、インストール、カスタマイズ、ベストプラクティスを含む専門的なガイダンスを提供します。 | 18.6k | 61.6k | 66 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/shadcn-ui) |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Uizzeの参考資料を使い、プロジェクトのコードとアセットでUIを構築・改善します。 | 425 | 451k | 65 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/uizze-ui) |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | 専門家によるレビュー付きで、HTMLベースの高忠実度プロトタイプ、スライド、アニメーション、可視化を作成し、まず三つのデザイン方向案を提示します。 | 32.6k | 57.6k | 65 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/huashu-design) |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | 角丸の半径、光学的な位置合わせ、影、アイコンの状態に正確な値を用いて、面とアイコンの見た目を整えます。 | 14.4k | 62.9k | 63 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/better-ui) |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | 文字の描画方法を設定・確認し、文字サイズの体系や字間からフォント機能、折り返し、省略表示、句読点までを扱います。 | 14.4k | 58.2k | 62 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/better-typography) |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | ブランド優先のランディングページ設計ツール。ブランドアイデンティティのインタビュー（色、タイポグラフィ、形状の言語）を行い、洗練されたランディングページを生成・反復改善する。経由で…. | 44k | 38.1k | 53 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/brand-landingpage) |
| [antislop](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop) | AIコーディングエージェントに、画一的なUI、ウェブページ、ユーザー向けの文言、コードコメントを避けさせ、すべての視覚的な選択に明確な目的を持たせるルール。 | 11.7k | 16.9k | 50 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/antislop) |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | マーケティングページや機能カード向けに、実際のプロダクトらしく見える疑似UIを静止画またはカーソル付きのアニメーションデモとして作成し、React と CSS で実装します。 | 4.8k | 31.8k | 47 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/stageshow) |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | 画像、スクリーンショット、モックアップを 1:1 の UI 実装として再現します。 | 425 | 153k | 46 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/image-to-ui) |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | ダッシュボード、管理画面、設定ページなどのプロダクトUIについて、視覚的階層、デザイントークン、状態表示、デザインシステムの一貫性を改善します。 | 6.2k | 38.9k | 44 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/interface-design) |
| [antislop-layoutmobile](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-layoutmobile) | 断点、グリッド、オーバーフロー、タップターゲットを扱い、スマホからデスクトップまでレイアウトが正しく再配置されるようにします。 | 11.7k | 13.2k | 42 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/antislop-layoutmobile) |
| [gemini-frontend-design](https://github.com/google-gemini/demolab/tree/HEAD/skills/gemini-frontend-design) | 要件に合わせて洗練されたウェブサイトやWebアプリを設計・構築し、レイアウト、配色、タイポグラフィ、カスタム画像、モーションを整えます。 | 8.1k | 11.9k | 40 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/gemini-frontend-design) |
| [web-design-engineer](https://github.com/conardli/garden-skills/tree/HEAD/skills/web-design-engineer) | HTML、CSS、JavaScript、React を使い、ページ、ダッシュボード、スライド、グラフなどブラウザ上の視覚的成果物を構築・リデザインします。 | 17k | 11.5k | 36 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/web-design-engineer) |
| [penpot-uiux-design](https://github.com/github/awesome-copilot/tree/HEAD/skills/penpot-uiux-design) | MCPツールを使ってPenpotでUI/UXデザインを作成するためのガイドで、コンポーネント、デザイントークン、アクセシビリティの確認、プラットフォーム仕様を扱います。 | 42.3k | 13.1k | 33 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/penpot-uiux-design) |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | AIでデザインのバリエーションを生成し、比較ボードを開いて、フィードバックを受けながら反復改良する。 | 145k |  | 33 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/design-shotgun) |
| [refactoring-ui](https://github.com/wondelai/skills/tree/HEAD/refactoring-ui) | Webインターフェースの視覚的階層、余白、色、奥行きを点検・修正し、制約のあるスケールとグレースケール先行の設計を助けます。 | 3.6k | 13.3k | 32 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/refactoring-ui) |
| [threejs-game-ui-designer](https://github.com/majidmanzarpour/threejs-game-skills/tree/HEAD/skills/threejs-game-ui-designer) | Three.js ゲームの HUD、メニュー、オーバーレイ、タッチ操作、レスポンシブなレイアウトを設計し、ゲーム状態と連動させます。 | 3.9k | 6.8k | 32 |  |
| [web-typography](https://github.com/wondelai/skills/tree/HEAD/web-typography) | ウェブ用の書体の選定、組み合わせ、実装を支援し、行長、行送り、見出しの階層、フォント読み込みを整えて読みやすさを高めます。 | 3.6k | 12k | 30 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/web-typography) |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | Open Design にミラーされた OpenAI のフロントエンドスキルで、抑制の利いた構成による質の高いランディングページやアプリ UI を作成できます。 | 113k | 3.6k | 28 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/frontend-skill) |
| [figma-generate-design](https://github.com/figma/mcp-server-guide/tree/HEAD/skills/figma-generate-design) | ハードコードされた値ではなく、デザインシステムのコンポーネント、変数、スタイルを使って Figma の画面や複合ビューを構築・更新します。 | 2.6k | 7.5k | 28 |  |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | shadcn/ui コンポーネント（Radix UI + Tailwind 上に構築）、Tailwind CSS のユーティリティファーストなスタイリング、canvas ベースの視覚…を用いて、美しくアクセシブルなユーザーインターフェースを作成します。 | 166k |  | 27 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/ui-styling) |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | まずウェブサイトのデザインを画像として生成し、それからコードで構築します。 | 11.7k |  | 21 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/image-to-code) |
| [bencium-innovative-ux-designer](https://github.com/bencium/bencium-marketplace/tree/HEAD/bencium-innovative-ux-designer/skills/bencium-innovative-ux-designer) | タイポグラフィのみの10案を通じて、ブランド、Web、プロダクトのための独自の視覚言語を作り、方向性は人が選びます。 | 514 | 9.2k | 20 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/bencium-innovative-ux-designer) |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | 高コンバージョンのランディングページを構築するための完全な体系で、ヒアリング項目、ページ構成、レイアウト選定、コンバージョンを狙うコピーライティング、SEO、そして厳格なビジュアルルールを含みます。 | 17.8k |  | 19 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/landing-page-design) |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | デザイン優先かつ仕様駆動の UI 生成用プロンプトを作成します。 | 11.7k | 3.2k | 16 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/design-first-ui-prompting) |
| [design-systems-slds-apply](https://github.com/forcedotcom/sf-skills/tree/HEAD/skills/design-systems-slds-apply) | 正しいブループリント、スタイリングフック、ユーティリティクラス、アイコンを使い、SLDS準拠のUIを構築するようエージェントを導く。 | 1.8k | 6.4k | 14 |  |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | OpenAI による、新規のフロントエンドアプリ、ダッシュボード、ゲーム、視覚主導のUIをゼロから構築するためのスキル。 | 12.5k | 606 | 13 | [見る](https://ai-design-skills.linklyai.page/ja/frontend/frontend-app-builder) |

## デザインレビューと仕上げ

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | UI コードを Web インターフェースガイドラインと照合してレビューする Vercel のスキルで、アクセシビリティも対象に含む。 | 36.2k | 1M | 86 | [見る](https://ai-design-skills.linklyai.page/ja/review/web-design-guidelines) |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | 画面、フロー、インターフェース全体を、アクセシビリティ、レイアウト、文章、タイポグラフィ、色、UIの仕上げ、モーションの観点で審査し、優先度順に並べた一つのレポートを返す。 | 14.4k | 50.2k | 64 | [見る](https://ai-design-skills.linklyai.page/ja/review/better-interface) |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | インターフェースを洗練された印象に仕上げるためのデザインエンジニアリングの原則。 | 4.7k | 80.2k | 58 | [見る](https://ai-design-skills.linklyai.page/ja/review/make-interfaces-feel-better) |
| [unslop](https://github.com/heydamir/unslop/tree/HEAD/skills/unslop) | AI 生成風の vibecoded UI を、独自の個性を持つデザインされたインターフェースに作り替え、間隔・色・アイコン・文言・書体・レイアウト・視覚要素を9段階で修正する。 | 32.3k | 13.9k | 56 | [見る](https://ai-design-skills.linklyai.page/ja/review/unslop) |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | 配色、レイアウト、コンポーネント、モーションを、よくある AI 生成の見た目から遠ざけます。 | 11.7k | 15.2k | 48 | [見る](https://ai-design-skills.linklyai.page/ja/review/antislop-ui) |
| [antislop-human](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-human) | 視力や手の動き、使用環境の異なる人が界面を使えるよう、コントラスト、キーボード操作、フォーカス、状態、操作の手がかりを改善します。 | 11.7k | 13.4k | 46 | [見る](https://ai-design-skills.linklyai.page/ja/review/antislop-human) |
| [web-design-reviewer](https://github.com/github/awesome-copilot/tree/HEAD/skills/web-design-reviewer) | ローカルまたはリモートで稼働中のウェブサイトを視覚的に検査し、レスポンシブ対応、アクセシビリティ、レイアウトのデザイン上の問題をソースコード上で修正します。 | 42.3k | 15.1k | 41 | [見る](https://ai-design-skills.linklyai.page/ja/review/web-design-reviewer) |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | デザイナーの目線によるQA：視覚・余白・階層の問題を見つけて修正し、--build を指定するとUIを作成中にチェックします。 | 145k |  | 33 | [見る](https://ai-design-skills.linklyai.page/ja/review/design-review) |
| [design-critique](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/design/skills/design-critique) | デザインの使いやすさ、視覚的階層、一貫性、アクセシビリティについて構造化されたフィードバックを提供します。 | 38.5k | 7.5k | 33 |  |
| [agentation-self-driving](https://github.com/benjitaylor/agentation/tree/HEAD/skills/agentation-self-driving) | Agentation ツールバー経由で、表示中のブラウザ上の Web ページに設計批評の注釈を自律的に付ける。 | 5.7k | 7.4k | 20 |  |

## デザインシステムとブランド

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | UI UX Pro Max プロジェクトによる、3層のデザイントークン、コンポーネント仕様、スライド生成。 | 166k | 76.9k | 75 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/design-system) |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | 既成のテーマまたはカスタムテーマで、スライド、文書、レポート、ランディングページのスタイルを整えます。 | 210k | 117k | 74 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/theme-factory) |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | 任意の成果物にブランドの配色とタイポグラフィを適用し、例として Anthropic 自身のブランドを同梱する。 | 210k | 133k | 74 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/brand-guidelines) |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | UX戦略、ブランドロゴキット、ビジュアルの方向性、ウェブサイトデザイン、UI監査を作成し、DESIGN.md、EXPERIENCE.md、BRAND.md の仕様書を出力します。 | 57.1k | 36.4k | 70 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/bmad-agent-ux-designer) |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Stitch プロジェクトを分析し、意味づけされたデザインシステムを DESIGN.md ファイルにまとめます。 | 18.6k | 74.3k | 68 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/design-md) |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | 調色板の生成、セマンティックトークンの命名、形式間の変換、コントラストの測定によって配色システムを構築し、検証します。 | 14.4k | 53.5k | 65 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/better-colors) |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Higgsfield CLI と同梱の決定論的なローカルツールを通じて、完全なビジュアルブランドシステムを作成・拡張します：パレット、SVG ロゴマーク、タイポグラフィ、モックアップ… | 2.2k | 186k | 64 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/higgsfield-brandkit) |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Tailwind CSS v4、デザイントークン、コンポーネントライブラリ、レスポンシブパターンを使い、拡張しやすいデザインシステムを構築します。 | 44k | 80.3k | 63 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/tailwind-design-system) |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Expo アプリのデザイントークンと再利用可能なコンポーネントを作成または拡張し、ハードコードされた色、余白、フォントのずれを監査します。 | 4.4k | 29k | 50 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/expo-design-system) |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 有名ブランドのウェブサイトから抽出した DESIGN.md ファイル。プロジェクトに入れるだけで、そのブランドの見た目を借りられます。 | 143k |  | 33 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/awesome-design-md) |
| [brand-intake](https://github.com/charlie947/motion-graphics-skills/tree/HEAD/skills/brand-intake) | 短いインタビューと参考フレームから brand.md、MOTION.md、CLAUDE.md のルールを作成し、モーション制作をブランドに沿わせます。 | 1.1k | 6.4k | 24 |  |
| [design.md](https://github.com/google-labs-code/design.md) | コーディングエージェントにビジュアルアイデンティティを記述するための Google のオープンフォーマットで、リンターとトークンのエクスポート機能を備えています。 | 30.1k |  | 16 | [見る](https://ai-design-skills.linklyai.page/ja/design-system/design-md-spec) |
| [design-tokens](https://github.com/julianoczkowski/designer-skills/tree/HEAD/design-tokens) | セマンティックな色、余白、タイポグラフィ、モーション、ライトとダークの配色を含むデザイントークンファイルを生成し、CSS変数またはTailwind設定として出力します。 | 627 | 6.7k | 11 |  |
| [design-systems-slds2-migrate](https://github.com/forcedotcom/sf-skills/tree/HEAD/skills/design-systems-slds2-migrate) | SLDS linter を実行して違反を修正し、Lightning Web Components を SLDS 1 から SLDS 2 へ移行して、スタイリングフックを適用する。 | 1.8k | 5.8k | 10 |  |

## アニメーションとモーション

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Emil Kowalski のデザインエンジニアリング思想に基づく高い品質基準で、アニメーションとモーションのコードをレビューします。 | 67k | 395k | 87 | [見る](https://ai-design-skills.linklyai.page/ja/animation/review-animations) |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | 上級モーションアドバイザーとしてコードベースのアニメーションとモーションのコードを調査し、優先度付きの監査結果と、他のエージェント向けの自己完結型実装計画を作成します。 | 67k | 356k | 87 | [見る](https://ai-design-skills.linklyai.page/ja/animation/improve-animations) |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | アニメーションを一から構築し、見え方の良し悪しを決める順序で判断を進めます。アニメーション自体の必要性、目的、使用するツール、その他の選択肢などを含みます。 | 67k | 311k | 87 | [見る](https://ai-design-skills.linklyai.page/ja/animation/animate) |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Slack向けにサイズを調整し、検証済みのアニメーションGIFを作成します。 | 210k | 91.2k | 71 | [見る](https://ai-design-skills.linklyai.page/ja/animation/slack-gif-creator) |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | GSAP公式のコアAPI向けスキルで、gsap.to()、from()、fromTo()、easing、duration、stagger、defaults、gsap.matchMedia()（レスポンシブ、prefers-reduced-motion）を扱います。 | 20.2k | 122k | 67 | [見る](https://ai-design-skills.linklyai.page/ja/animation/gsap-core) |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | GSAP公式のScrollTriggerスキルで、スクロール連動アニメーション、ピン留め（pinning）、scrub、トリガーを扱います。 | 20.2k | 116k | 66 | [見る](https://ai-design-skills.linklyai.page/ja/animation/gsap-scrolltrigger) |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | GSAP 公式のタイムライン用スキル。gsap.timeline()、position パラメータ、ネスト、再生制御を扱う。 | 20.2k | 113k | 66 | [見る](https://ai-design-skills.linklyai.page/ja/animation/gsap-timeline) |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | GSAP プラグインを使ったコードの作成とレビューを助け、プラグインの登録、スクロール、Flip、Draggable、SVG、テキスト、イージング系プラグインに対応します。 | 20.2k | 108k | 65 | [見る](https://ai-design-skills.linklyai.page/ja/animation/gsap-plugins) |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | モーションデザインの原則を適用し、感情に訴えかけつつ技術的に確かなアニメーションとトランジションを作成します。 | 4.8k | 38.3k | 51 | [見る](https://ai-design-skills.linklyai.page/ja/animation/motion-design) |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | UI スレッドで動く React Native と Expo のアニメーションを構築し、ジェスチャー、シート、画面遷移、触覚フィードバックを扱います。 | 4.4k | 27.6k | 49 | [見る](https://ai-design-skills.linklyai.page/ja/animation/expo-animation) |
| [interaction-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/interaction-design) | マイクロインタラクション、モーション、トランジション、ユーザーフィードバックのパターンを設計・実装し、UI操作をより分かりやすく応答性の高いものにする。 | 44k | 18.8k | 44 | [見る](https://ai-design-skills.linklyai.page/ja/animation/interaction-design) |
| [design-motion-principles](https://github.com/kylezantos/design-motion-principles/tree/HEAD/skills/design-motion-principles) | 目的のあるUIモーションを構築し、既存のアニメーションにAI生成的な定型パターンがないか監査する。Emil Kowalski、Jakub Krehel、Jhey Tompkinsの視点を文脈に応じて重み付けする。 | 1.8k | 17.1k | 28 | [見る](https://ai-design-skills.linklyai.page/ja/animation/design-motion-principles) |
| [microinteractions](https://github.com/wondelai/skills/tree/HEAD/microinteractions) | トグル、読み込み状態、フォーム検証などの小さな操作の細部を設計し、トリガー、ルール、フィードバック、ループとモードを整えます。 | 3.6k | 9.4k | 27 | [見る](https://ai-design-skills.linklyai.page/ja/animation/microinteractions) |
| [swiftui-animation](https://github.com/dpearson2699/swift-ios-skills/tree/HEAD/skills/swiftui-animation) | SwiftUI のモーションを作成、修正、レビューし、明示的・暗黙的アニメーション、スプリング、トランジション、キーフレームと Reduce Motion への対応を改善します。 | 1.4k | 6.3k | 21 |  |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Web アプリ向けの本番対応 CSS トランジション。 | 7k |  | 17 | [見る](https://ai-design-skills.linklyai.page/ja/animation/transitions) |
| [motion-framer](https://github.com/freshtechbro/claudedesignskills/tree/HEAD/.claude/skills/motion-framer) | React と JavaScript のUIに宣言的なアニメーションを追加し、ジェスチャー、レイアウト遷移、退場アニメーション、スプリング物理、スクロール効果を実現します。 | 1.6k | 7.9k | 17 |  |

## スライドとドキュメント

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | PowerPoint ファイルを作成、読み取り、編集し、レイアウト、テンプレート、スピーカーノートに対応する。 | 210k | 283k | 85 | [見る](https://ai-design-skills.linklyai.page/ja/slides/pptx) |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Feishu Slidesの資料を作成・編集し、ページの追加、削除、読み取り、部分的な差し替えに対応します。 | 18.4k | 466k | 72 | [見る](https://ai-design-skills.linklyai.page/ja/slides/lark-slides) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | 編集可能なPPTXプレゼンテーションを生成し、スライドの視覚表現を再構築し、ネイティブテンプレートに内容を流し込み、既存のPPTXファイルを強化します。 | 85.9k | 28.6k | 64 | [見る](https://ai-design-skills.linklyai.page/ja/slides/ppt-master) |
| [ppt](https://clawhub.ai/zhj7860/ppt) | 講演原稿を、ミニマルな単一ファイルの縦型 HTML プレゼンテーションに変換します。 |  | 10.9k (ClawHub) | 55 | [見る](https://ai-design-skills.linklyai.page/ja/slides/ppt) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 単一の HTML ファイルで横スワイプ式スライドを生成し、WebGL 背景、発表者ビュー、スピーカーノートを備えます。雑誌風とスイス風の2種類のスタイルがあります。 | 31.6k | 30.7k | 52 | [見る](https://ai-design-skills.linklyai.page/ja/slides/guizang-ppt-skill) |
| [nature-paper2ppt](https://github.com/yuan1z0825/nature-skills/tree/HEAD/skills/nature-paper2ppt) | 科学論文や読書メモから、原典の図と発表者ノート付きの中国語学術PPTXを作成・改善します。 | 57.8k | 19.5k | 48 | [見る](https://ai-design-skills.linklyai.page/ja/slides/nature-paper2ppt) |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | 開発者向けに、Slidev を使い、Markdown、Vue コンポーネント、コードハイライト、アニメーション、インタラクティブ機能を備えたWebスライドを作成し、発表する。 | 49.9k | 14.9k | 45 | [見る](https://ai-design-skills.linklyai.page/ja/slides/slidev) |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | PowerPoint プレゼンテーションの作成、確認、編集を支援し、レイアウト、テンプレート、プレースホルダー、ノート、グラフの信頼性と視覚的な品質確認を高めます。 |  | 59.2k (ClawHub) | 39 | [見る](https://ai-design-skills.linklyai.page/ja/slides/powerpoint-pptx) |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | 36 のテーマ、レイアウト、アニメーションを使った静的な HTML プレゼンテーションを作成し、キーボード操作と発表者モードに対応します。 | 9.5k | 22.6k | 37 | [見る](https://ai-design-skills.linklyai.page/ja/slides/html-ppt) |
| [ppt-generation](https://github.com/bytedance/deer-flow/tree/HEAD/skills/public/ppt-generation) | 各スライドのAI画像を生成し、1つのファイルにまとめてPPTXプレゼンテーションを作成します。 | 86.7k | 5.6k | 34 |  |
| [presentation](https://github.com/iii-hq/iii/tree/HEAD/skills/presentation) | 技術仕様ディレクトリを、段階的に表示できる図と系統マップを備えたインタラクティブなWebデッキに変換し、静的ページとして出力します。 | 19k | 6.4k | 31 |  |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | 編集可能な PPTX のプレゼンテーションやスライドを生成し、ページのビジュアルを再構築し、再利用可能な Brand/Style/Layout/Deck ワークスペースを作成する、AI駆動のプレゼンテーションワークフロー。 | 85.9k |  | 31 | [見る](https://ai-design-skills.linklyai.page/ja/slides/ppt-master) |
| [wecomcli-pptx](https://github.com/wecomteam/wecom-cli/tree/HEAD/skills/wecomcli-pptx) | WeCom のオンラインスライド文書で PPT を生成・編集・インポートし、ローカル書き出しなしでオンラインリンクとして提供します。外部サービスのアカウントが必要です。 | 3.5k | 7.9k | 31 |  |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | reveal.js で HTML スライドを作成し、フラグメントアニメーション、発表者ノート、コードハイライト、テーマ設定を実現します。 | 625 | 22.2k | 30 | [見る](https://ai-design-skills.linklyai.page/ja/slides/html-slides) |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Apple Keynote 品質のスライドを、画面ごとに1枚のカードで表示し、キーボードの左右キーで移動できるようにします。 | 113k | 3.3k | 25 | [見る](https://ai-design-skills.linklyai.page/ja/slides/ppt-keynote) |
| [ppt-visual](https://github.com/claude-office-skills/skills/tree/HEAD/ppt-visual) | PowerPointのスライドについて、レイアウト、視覚的なコンセプト、配色、フォントの仕様を設計し、内容を伝わりやすくします。 | 625 | 13.9k | 23 | [見る](https://ai-design-skills.linklyai.page/ja/slides/ppt-visual) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 単一ファイルの HTML スライドを生成し、WebGL 背景とプレゼンター表示を備えます。スタイルは2種類あり、電子雑誌／電子インク風（セリフ体、暖色調）と Swiss International 風（サンセリフ体、グリッド）から選べます。 | 31.6k |  | 22 | [見る](https://ai-design-skills.linklyai.page/ja/slides/guizang-ppt-skill) |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 一から作成するか、PowerPoint ファイルを変換して、動きに富んだ見栄えの良い HTML プレゼンテーションを作成します。 | 34.8k |  | 17 | [見る](https://ai-design-skills.linklyai.page/ja/slides/frontend-slides) |
| [codex-ppt](https://github.com/ningzimu/codex-ppt-skill/tree/HEAD/skills/codex-ppt) | 文章、報告書、論文、メモ、アウトラインから、視覚的に統一された画像ベースの PPT/PPTX スライドを生成する。 | 8.6k | 5.8k | 16 |  |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | 多様なスタイル、レイアウト、アニメーションに対応した、テンプレート駆動の専門的な静的 HTML プレゼンテーションを作成する。 | 9.5k |  | 12 | [見る](https://ai-design-skills.linklyai.page/ja/slides/html-ppt) |
| [pptx-manipulation](https://github.com/claude-office-skills/skills/tree/HEAD/pptx-manipulation) | python-pptx を使い、PowerPoint(.pptx)プレゼンテーションのテキスト、図形、画像、グラフ、表の作成・編集・抽出を行います。 | 625 | 6.2k | 9 |  |

## 図解とフローチャート

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | アーキテクチャ、シーケンス、ERD、タイムラインなどの図を検証済みの単体 HTML として作成し、リポジトリの結合度も分析します。 | 113k | 208k | 83 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/archify) |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | ブランド仕様のアーキテクチャ図、アーキテクチャ差分図、IT現状図、フローチャート、シーケンス図、状態遷移図、ER／データモデル図、ステップ図、タイムライン、git グラフ、スイムレーン図、象限図を作成する。 | 83.2k | 49.6k | 73 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/diagram-design) |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | JSON Canvas ファイル（.canvas）を作成・編集し、ノード、エッジ、グループ、接続を扱えるようにします。 | 59.4k | 84.7k | 69 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/json-canvas) |
| [anatomy](https://github.com/wheresryan22/anatomy) | 技術的な概念を、実際の機械の動く部品で説明する、詳細でインタラクティブな等角投影 SVG 図を作成します。 | 32.1k | 48.2k | 63 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/anatomy) |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | 自然言語の説明から、フローチャート、マインドマップ、アーキテクチャ図などの Excalidraw 図を生成し、.excalidraw ファイルとして出力します。 | 42.3k | 35.6k | 51 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/excalidraw-diagram-generator) |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | draw.io/diagrams.net の図を作成・編集し、編集可能な `.drawio` ファイルとして出力する。 | 11.4k | 10.1k | 40 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/drawio-skill) |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | 図の生成と編集を、mcp-diagram-generator サーバー経由で行います。 |  | 32.8k (ClawHub) | 35 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/diagram-generator) |
| [azure-resource-visualizer](https://github.com/github/awesome-copilot/tree/HEAD/skills/azure-resource-visualizer) | Azure リソースグループ内の各リソースの関係を示す、詳細な Mermaid アーキテクチャ図と Markdown ドキュメントを生成します。 | 42.3k | 8.9k | 30 |  |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | オフラインで開ける静的な D3 のプルリクエスト解説サイトを生成し、4 つの切り替え可能なキャンバス表示で審査者の理解を助けます。 | 785 | 29.4k | 27 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/pr-walkthrough) |
| [diagramming-code](https://github.com/trailofbits/skills/tree/HEAD/plugins/trailmark/skills/diagramming-code) | Trailmarkのコードグラフから、呼び出しグラフ、クラス階層、モジュール依存関係、データフローのMermaid図を生成します。 | 9.1k | 5.9k | 24 |  |
| [excalidraw-diagram](https://github.com/coleam00/excalidraw-diagram-skill) | ラベル付きの箱だけでなく、関係や流れを視覚的に示す .excalidraw JSON ダイアグラムを生成します。 | 5.5k | 9.5k | 22 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/excalidraw-diagram) |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | 正確な SVG 技術図を作成し、PNG またはオフライン HTML として書き出し、対応する意味的 SVG を GIF にアニメーション化します。 | 12.2k |  | 21 | [見る](https://ai-design-skills.linklyai.page/ja/diagrams/fireworks-tech-graph) |
| [crypto-protocol-diagram](https://github.com/trailofbits/skills/tree/HEAD/plugins/trailmark/skills/crypto-protocol-diagram) | プロトコルのソースコード、仕様書、ProVerif・Tamarinモデルから、暗号学的注釈付きのMermaid時系列図を生成する。 | 9.1k | 5.6k | 16 |  |
| [external-diagram-mermaid-generate](https://github.com/forcedotcom/sf-skills/tree/HEAD/skills/external-diagram-mermaid-generate) | OAuth フロー、ERD、連携シーケンス、Agentforce の構造を対象に、Mermaid 形式の Salesforce アーキテクチャ図と ASCII 代替図を作成します。 | 1.8k | 5.8k | 13 |  |

## 画像・ポスター・ロゴ

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | 書かれたデザイン哲学をもとに、ポスターやビジュアルアートをPNGまたはPDF形式で作成します。 | 210k | 158k | 77 | [見る](https://ai-design-skills.linklyai.page/ja/images/canvas-design) |
| [banner-design](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/banner-design) | SNS、広告、Webサイトのヒーローセクション、印刷物向けのバナーを、複数のアートディレクション案と、提供された素材または生成した素材を用いてデザインします。 | 166k | 72.5k | 73 | [見る](https://ai-design-skills.linklyai.page/ja/images/banner-design) |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | p5.js を使い、シードで再現できる乱数と対話型パラメータによるアルゴリズムアートを作成します。 | 210k | 105k | 71 | [見る](https://ai-design-skills.linklyai.page/ja/images/algorithmic-art) |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Higgsfield の商品撮影プロンプト強化機能を使い、GPT Image 2 / gpt_image_2 でブランド品質の商品画像を生成する。外部サービスのアカウントが必要です。 | 2.2k | 265k | 65 | [見る](https://ai-design-skills.linklyai.page/ja/images/higgsfield-product-photoshoot) |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Higgsfield CLI を使って、クリック率の高い YouTube サムネイルと縦型動画のカバーを作成します。外部サービスのアカウントが必要です。 | 2.2k | 170k | 64 | [見る](https://ai-design-skills.linklyai.page/ja/images/higgsfield-youtube-thumbnail) |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | 21種類のレイアウトと22種類のビジュアルスタイルを使い、専門的なインフォグラフィックを生成します。 | 28.6k | 34.8k | 51 | [見る](https://ai-design-skills.linklyai.page/ja/images/baoyu-infographic) |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | 複数のAIプロバイダーを使って画像を生成し、参考画像、アスペクト比、保存済みプロンプトファイルからの一括生成に対応します。外部サービスのアカウントが必要です。 | 28.6k | 35.4k | 50 | [見る](https://ai-design-skills.linklyai.page/ja/images/baoyu-image-gen) |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | 記事のカバー画像を、種類・配色・描画・文字・雰囲気の5つの次元で生成し、11種のカラーパレットと7種の描画スタイルを組み合わせます。 | 28.6k | 33.6k | 49 | [見る](https://ai-design-skills.linklyai.page/ja/images/baoyu-cover-image) |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | 記事の構造を分析し、視覚的な補助が必要な箇所を特定して、Type × Style × Palette の三次元アプローチでイラストを生成します。 | 28.6k | 33.4k | 48 | [見る](https://ai-design-skills.linklyai.page/ja/images/baoyu-article-illustrator) |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | 書名と筆名を入れ、ジャンルと投稿先サイズに合わせた小説の表紙プロンプトと表紙画像を作成します。 | 9.6k | 20.9k | 48 | [見る](https://ai-design-skills.linklyai.page/ja/images/story-cover) |
| [logo-design](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | ブリーフから制作用SVGファイルまで、ロゴとブランドマークの設計を支援し、テスト、プレゼンボード、検索可能な参考ロゴ集を提供する。 | 9.7k | 6.9k | 34 |  |
| [imagegen](https://github.com/openai/skills/tree/HEAD/skills/.system/imagegen) | 写真、イラスト、テクスチャ、スプライト、透過背景の切り抜きなどのラスター画像を生成または編集します。 | 30.6k | 7.6k | 32 |  |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | 強い視覚的インパクトを持つ、縦長のポスターまたはMoments風のシェア画像。 | 113k | 3.4k | 26 | [見る](https://ai-design-skills.linklyai.page/ja/images/poster-hero) |
| [guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) | 記事、台本、スクリーンショット、ユーザー提供の動画から、Guizang スタイルのソーシャルカードセット、Live Photo 動画カード、WeChat 公式アカウントのカバーペアを作成します。 | 8.6k | 6k | 21 |  |
| [image-generation](https://clawhub.ai/ivangdavila/skills/image-generation) | 適切なモデルの選択、より効果的なプロンプトの作成、スタイル制御により、AI画像の生成と編集を改善します。 |  | 13.8k (ClawHub) | 19 | [見る](https://ai-design-skills.linklyai.page/ja/images/image-generation) |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | ロゴおよびブランドマークのデザイン、ブリーフから制作用ファイルまで。 | 9.7k |  | 15 | [見る](https://ai-design-skills.linklyai.page/ja/images/logo-design-skill) |
| [xrowgmbh-image-generation](https://clawhub.ai/xrowgmbh/skills/xrowgmbh-image-generation) | 要求された形式、鮮明なラスター出力、成果物の検証を伴い、文書、PDF、Web、レビュー用の画像を作成または修正します。 |  | 10.1k (ClawHub) | 6 |  |

## 動画

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | HTML で記述された動画の作成、編集、レンダリングを行い、公開用映像、解説動画、字幕、グラフ、タイトルカードに対応する。 | 111k | 2M | 96 | [見る](https://ai-design-skills.linklyai.page/ja/video/hyperframes) |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | ライブ発表用の HyperFrames スライドショーを作成し、段階的な表示、ホットスポット、発表者モードを提供します。 | 111k | 684k | 94 | [見る](https://ai-design-skills.linklyai.page/ja/video/slideshow) |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | 実績のある HyperFrames スタイルで、コラージュ、金融、科学解説などの新しい動画を作成します。外部サービスのアカウントが必要です。 | 111k | 490k | 92 | [見る](https://ai-design-skills.linklyai.page/ja/video/style-sampling) |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Figma のアセット、ブランドトークン、絵コンテのフレームを HyperFrames の動画に取り込みます。外部サービスのアカウントが必要です。 | 111k | 593k | 92 | [見る](https://ai-design-skills.linklyai.page/ja/video/figma) |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | React で動画を作成するための Remotion スキルの入口です。 | 9.9k | 1.1M | 84 | [見る](https://ai-design-skills.linklyai.page/ja/video/remotion-best-practices) |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Remotion の動画、静止画、または編集可能なタイムラインを書き出します。外部サービスのアカウントが必要です。 | 9.9k | 629k | 82 | [見る](https://ai-design-skills.linklyai.page/ja/video/remotion-render) |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Remotion動画の字幕を文字起こし、表示、アニメーション化します。 | 9.9k | 625k | 82 | [見る](https://ai-design-skills.linklyai.page/ja/video/remotion-captions) |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | 新しい Remotion の動画プロジェクトを開始します。 | 9.9k | 625k | 82 | [見る](https://ai-design-skills.linklyai.page/ja/video/remotion-create) |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Remotion を使い、Stitch プロジェクトから滑らかなトランジション、ズーム、テキストオーバーレイ付きのウォークスルー動画を生成する。 | 18.6k | 48.9k | 63 | [見る](https://ai-design-skills.linklyai.page/ja/video/remotion) |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | AI生成モデル、AIアバター、Remotion や Hyperframes などのプログラム型フレームワークを使ったマーケティング動画の制作を支援します。 |  | 120k (ClawHub) | 45 | [見る](https://ai-design-skills.linklyai.page/ja/video/video) |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Remotion と React でプログラムから動画を作成するためのルールを提供し、アニメーション、レンダリング、字幕、グラフ、メディア処理を扱います。 |  | 24.1k (ClawHub) | 26 | [見る](https://ai-design-skills.linklyai.page/ja/video/remotion-video-toolkit) |
| [web-video-presentation](https://github.com/conardli/garden-skills/tree/HEAD/skills/web-video-presentation) | 記事や口播原稿を、クリックで進む動画風の16:9ウェブプレゼンテーションに変換し、必要に応じてナレーション音声も合成します。 | 17k | 7.2k | 25 |  |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | OpenMotion で動画を作成・編集し、OpenGame でブラウザで遊べるゲームを構築します。外部サービスのアカウントが必要です。 | 20.5k |  | 25 | [見る](https://ai-design-skills.linklyai.page/ja/video/openmotion) |
| [apple-launch-film](https://github.com/charlie947/motion-graphics-skills/tree/HEAD/skills/apple-launch-film) | コードだけでApple風のMac発表映像を作成し、ノッチがウィジェットに広がるグラデーション壁紙の場面を表現する。 | 1.1k | 5.9k | 21 |  |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 美術指導に基づく短編アニメーションと解説動画を作成し、テスト済みの36種類のスタイル、16の転用可能なレシピ、ローカルレンダリングを提供します。 | 8.9k |  | 18 | [見る](https://ai-design-skills.linklyai.page/ja/video/huashu-art-motion) |

## Apple スタイルとモバイル UI

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | Appleのインターフェース設計と、なめらかで物理的なモーションの考え方をWeb向けに翻訳したものです。 | 67k | 393k | 87 | [見る](https://ai-design-skills.linklyai.page/ja/apple/apple-design) |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | iOS および macOS 向け SwiftUI コードの作成、レビュー、リファクタリングを支援し、状態管理、レイアウト、パフォーマンス、アニメーション、API 移行を扱います。 | 4k | 38.9k | 49 | [見る](https://ai-design-skills.linklyai.page/ja/apple/swiftui-expert-skill) |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Apple の Human Interface Guidelines に沿った、SwiftUI によるネイティブ iOS インターフェースの構築を支援します。 | 44k | 26.6k | 47 | [見る](https://ai-design-skills.linklyai.page/ja/apple/mobile-ios-design) |
| [mobile-app-ui-design](https://github.com/ceorkm/mobile-app-ui-design) | 実績のある UI/UX の原則に基づき、タイポグラフィ、余白、配色を整えたモバイルアプリの画面、フロー、コンポーネントの設計を支援します。 | 751 | 16.1k | 33 | [見る](https://ai-design-skills.linklyai.page/ja/apple/mobile-app-ui-design) |
| [ios-hig-design](https://github.com/wondelai/skills/tree/HEAD/ios-hig-design) | Apple Human Interface Guidelines に沿って、レイアウト、ナビゲーション、タイポグラフィ、色、コントロールを整え、ネイティブな iOS 画面を改善します。 | 3.6k | 11.1k | 28 | [見る](https://ai-design-skills.linklyai.page/ja/apple/ios-hig-design) |
| [appllama-app-design-skill](https://github.com/appllama/appllama-skills/tree/HEAD/skills/appllama-app-design-skill) | プラットフォームの慣例、ナビゲーションの規則、モーション設計に沿って、ネイティブらしい Expo および React Native のアプリ画面の構築を支援します。 | 6.3k | 8.2k | 28 | [見る](https://ai-design-skills.linklyai.page/ja/apple/appllama-app-design-skill) |
| [swiftui-liquid-glass](https://github.com/dimillian/skills/tree/HEAD/swiftui-liquid-glass) | iOS 26+ の Liquid Glass API を使った SwiftUI 機能の構築、リファクタリング、レビューを支援し、正しく高性能なガラス表現を実現します。 | 4.1k | 7.3k | 20 |  |

## グラフとデータ可視化

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [data-visualization](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/data-visualization) | グラフの種類の選択、Python による描画コード、デザインとアクセシビリティの実践方法を示し、データ可視化をより分かりやすくします。 | 38.5k | 17.2k | 43 | [見る](https://ai-design-skills.linklyai.page/ja/dataviz/data-visualization) |
| [build-dashboard](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/build-dashboard) | グラフ、フィルター、並べ替え可能な表を備えた自己完結型のインタラクティブな HTML ダッシュボードを作成し、ブラウザで直接開けるようにします。 | 38.5k | 10.6k | 35 | [見る](https://ai-design-skills.linklyai.page/ja/dataviz/build-dashboard) |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | NYT編集局のタイポグラフィ、段階的に現れるアニメーション、編集品質のチャート（折れ線、棒、範囲帯）。 | 113k | 3.1k | 24 | [見る](https://ai-design-skills.linklyai.page/ja/dataviz/frame-data-chart-nyt) |
| [animated-chart](https://github.com/charlie947/motion-graphics-skills/tree/HEAD/skills/animated-chart) | LinkedInやニュースレター向けに、すべての数値を正確に保ったまま繰り返すアニメーションのグラフをコードで作成する。 | 1.1k | 6.2k | 23 |  |
| [chart-designer](https://github.com/claude-office-skills/skills/tree/HEAD/chart-designer) | 適切なグラフの種類を提案し、ECharts や Chart.js の設定を生成して、データの可視化とダッシュボードをわかりやすくします。 | 625 | 6.8k | 13 |  |

## 3D とモデリング

| スキル | できること | スター | インストール | 人気度 | プレビュー |
| --- | --- | ---: | ---: | ---: | --- |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Godot 4.7 の3Dシーンにカメラ、ライト、環境、マテリアル、GridMap を設定し、ヘッドレスで暗い表示や見えないメッシュを確認します。 | 16.9k | 27.5k | 59 | [見る](https://ai-design-skills.linklyai.page/ja/3d/godot-3d-essentials) |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | WebGLまたはWebGPU上のthree.jsシーンに、キーフレーム、スケルタル、モーフターゲットのアニメーション、手続き型モーション、クリップのブレンドを追加します。 | 5.5k | 50.2k | 58 | [見る](https://ai-design-skills.linklyai.page/ja/3d/threejs-animation) |
| [threejs-gltf-loading](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-gltf-loading) | three.js で glTF・GLB モデルを読み込み、DRACO・Meshopt・KTX2 デコーダーを設定して、そのアニメーションを再生します。 | 16.9k | 25.6k | 58 | [見る](https://ai-design-skills.linklyai.page/ja/3d/threejs-gltf-loading) |
| [threejs-scene-setup](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-scene-setup) | 素の three.js r187 シーンを構成し、import map、カメラ、レンダラー、描画ループ、リサイズ、OrbitControls を整え、黒い画面の不具合を直します。 | 16.9k | 25.5k | 58 | [見る](https://ai-design-skills.linklyai.page/ja/3d/threejs-scene-setup) |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | three.js r187 のシーンに標準・物理・アンリット材質、ライト、影、HDR環境光、トーンマッピングを設定し、表面を正しく見せます。 | 16.9k | 25.5k | 58 | [見る](https://ai-design-skills.linklyai.page/ja/3d/threejs-materials-lighting) |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Three.js のシーン構築の基礎を整え、WebGL または WebGPU 上で霧、カメラ、トーンマッピング、アニメーションループ、オブジェクト階層、変換を扱えるようにします。 | 5.5k | 46.7k | 57 | [見る](https://ai-design-skills.linklyai.page/ja/3d/threejs-fundamentals) |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | three.js 向けにカスタム GLSL の頂点・フラグメントシェーダーを作成し、uniform、varying、インスタンシング、WebGPU 上の TSL ノードマテリアルを扱います。 | 5.5k | 44k | 56 | [見る](https://ai-design-skills.linklyai.page/ja/3d/threejs-shaders) |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | three.js のマテリアルの選択と設定を助け、アンリット、PBR、トゥーン、点と線のマテリアルに加え、WebGPU のノードマテリアルと TSL による同等の記述を扱います。 | 5.5k | 43.3k | 56 | [見る](https://ai-design-skills.linklyai.page/ja/3d/threejs-materials) |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | 3D CADの参数化部品、アセンブリ、機構、2D切断プロファイルを設計・編集し、build123d Pythonで記述してtext-to-cadビューアにライブ表示する。 | 29.1k | 16.8k | 49 | [見る](https://ai-design-skills.linklyai.page/ja/3d/cad) |
| [img2threejs](https://github.com/img2threejs/img2threejs) | 参考画像を、ジェネレーター、Blender によるクリーンアップ、ホストモデルとの類似性レビューを経て、テクスチャ付き GLB に変換する。 | 23.5k | 4.1k | 30 | [見る](https://ai-design-skills.linklyai.page/ja/3d/img2threejs) |
| [threejs-3d-generator](https://github.com/majidmanzarpour/threejs-game-skills/tree/HEAD/skills/threejs-3d-generator) | Tripo OpenAPI v3を使い、Three.jsゲーム向けの3Dアセットを生成・テクスチャ付与・リグ付け・アニメーション化・ポリゴン削減・変換する。外部サービスのアカウントが必要です。 | 3.9k | 6.6k | 30 |  |
| [title-sequence-3d](https://github.com/charlie947/motion-graphics-skills/tree/HEAD/skills/title-sequence-3d) | Claude Code と Three.js でコードから 8〜15 秒のシネマティックな 3D タイトルシーケンスを作成し、照明の効いたシーンをカメラが進んでタイトルで締めくくります。 | 1.1k | 6.2k | 23 |  |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | 編集モード、モディファイア、コレクション、精密モデリング、シーン整理に対応する中核的な Blender モデリングの専門スキル。 | 8.8k |  | 11 | [見る](https://ai-design-skills.linklyai.page/ja/3d/blender) |

<sub>スター数とインストール数は毎週更新しています。最終更新：2026-12-21。</sub>
<!-- LIST:END -->

## リストの更新方法

毎週、skills.sh と ClawHub でデザインスキルを検索し、新しく見つかった各スキルの `SKILL.md` を読んで、主な役割が人の目に触れるもの（UI、スライド、図、グラフ、画像、ロゴ、アニメーション、動画、3D、デザインシステム）を作ったり改善したりすることかどうかを確認しています。ツールやライブラリのスキルも、生成するもの自体がビジュアルであれば対象に含めています。オフィスアプリのドキュメントをAPI経由で操作するだけで見た目に関する指針がないスキルや、別アカウントから再公開されたスキルのコピーは除外しています。ホスト型サービスのアカウントが必要なスキルは、注記を付けて掲載しています。また、新しく加わるスキルは手動でも確認し、ルールの判定が適切でない場合は除外したり追加したりしています。

スキルには実際の利用実績も必要です。GitHub上のスキルの場合、リポジトリのスター数が500以上、かつ skills.sh でのインストール数が2,000以上であることが条件です。ClawHubにのみ公開されているスキルの場合は、ダウンロード数が10,000以上であることが条件です。1つのリポジトリから掲載するスキルは最大4件までとし、毎週数十件の新しいスキルを追加しています。

スター数はリポジトリ全体の数値です。インストール数は各レジストリから取得しており、レジストリ間で合算することはありません。各セクション内のスキルは、以下で説明する人気度順に並んでいます。これらの数値は毎週更新しています。[data/skills.json](../data/skills.json) には掲載スキルの全フィールドが保存されており、[data/candidates.json](../data/candidates.json) には確認したものの掲載を見送ったスキルとその理由を記載しています。

## 人気度の計算方法

人気度は0から100までのスコアです。このスコアによって、各セクション内でのスキルの並び順が決まります。各スキルについて4つの数値を取得し、それぞれを同じセクション内のスキル間でのパーセンタイル順位に変換したうえで、以下の重みで合算しています。

```text
人気度 = 100 × (0.45 × インストール数 + 0.20 × 直近1週間のインストール数 + 0.25 × スター数 + 0.10 × 鮮度)
```

- インストール数: skills.sh、ClawHub、または SkillHub におけるスキルのインストール数またはダウンロード数。スキルが複数のレジストリに掲載されている場合は最も高い順位を使用し、異なるレジストリの数値を合算することはありません。
- 直近1週間のインストール数: 過去1週間における skills.sh での新規インストール数。
- スター数: スキルが置かれているリポジトリの GitHub スター数。
- 鮮度: スキルが直近30日以内に更新されていれば1、90日以内なら0.6、180日以内なら0.3、それ以外は0。

各要素はそのセクション内での順位に基づいているため、人気度は同じセクション内のスキル同士でのみ比較してください。

## コントリビュート

新しいスキルを提案する場合は、そのスキルへのリンクを添えて Issue を作成してください。Issue に目を通し、提案されたスキルを審査したうえで、基準に合うものを追加しています。スキルを追加するためのプルリクエストは作成しないでください。

掲載済みスキルの説明文やその他詳細を修正するプルリクエストは歓迎します。一覧表は [data/skills.json](../data/skills.json) から生成されているため、表ではなくそちらを修正してください。説明文は英語で書かれ、その他の言語に翻訳されます。まずは [コントリビューションガイドライン](../CONTRIBUTING.md) をお読みください。

## ライセンス

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

法が許容する最大限の範囲において、コントリビューターは本リストに関する著作権および関連する権利をすべて放棄しています。掲載されている各スキルのライセンスは、それぞれのスキルに従います。

---

エージェントが作ったものを共有リンク付きのWebページとして公開する [Linkly Pages](https://pages.linkly.ai) の開発チームが管理しています。
