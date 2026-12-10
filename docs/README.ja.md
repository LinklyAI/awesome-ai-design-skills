# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Claude Code、Codex、CursorなどのAIエージェント向けデザインスキルを、作者を問わずインストール数順にランキングし、毎週更新しています。

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](../data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](../data/skills.json) [![Updates weekly](https://img.shields.io/badge/updates-weekly-4c6ef5)](#リストの更新方法) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](../LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](../CONTRIBUTING.md)

[English](../README.md) | [简体中文](README.zh-CN.md) | **日本語** | [Español](README.es.md) | [Français](README.fr.md) | [Русский](README.ru.md)

放っておくと、エージェントはどのページも同じ見た目にしてしまいます。Inter、紫のグラデーション、中央揃えのヒーロー、横並びの3枚のカードです。デザインスキルとは、エージェントにルールやリファレンス、自身の成果物をチェックする方法を与える`SKILL.md`ファイルです。このリストは、Webサイトやスライドから図表、動画、3Dまで、11種類の分野をカバーしています。各項目にはGitHubのスター数とインストール数が表示されます。新しいスキルの収集と数値の更新は毎週行われます。掲載のルールは以下に記載しており、確認のうえ掲載を見送ったスキルは理由とともに`data/candidates.json`にリストアップしています。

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

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | UI を構築または再設計する際に、個性的で意図の明確な視覚デザインを行うための Anthropic 製スキル。 | 207k | 1.2M |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | コーディングエージェントに、アートディレクション、参考画像、ブラウザでの確認を提供し、ウェブサイトがAIで生成されたように見えなくなるようにします。 | 128k | 881k |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Web とモバイル向けの UI スタイル、カラーパレット、フォントの組み合わせ、UX ルールを検索できるライブラリです。 | 162k | 503k |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | フロントエンドの設計、批評、監査、仕上げを行い、20以上のコマンドとAI設計特有の痕跡を検出するチェックを提供します。 | 125k | 476k |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | UIの仕上げ、コンポーネント設計、アニメーションの判断、そしてソフトウェアを心地よく感じさせる目立たない細部のための、Emil Kowalskiの設計エンジニアリング思想。 | 64.4k | 526k |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | shadcn のコンポーネントとプロジェクトを管理し、追加、検索、修正、デバッグ、スタイリング、UI 構成を行います（チャットインターフェースを含む）。 | 130k | 451k |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | 本番品質でアクセシブルかつレスポンシブなユーザー向けUIを構築する。 | 124k | 95.9k |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | React、Tailwind、shadcn/ui を使って、複数のコンポーネントからなる HTML アーティファクトを構築します。 | 207k | 130k |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | 専門家によるレビュー付きで、HTMLベースの高忠実度プロトタイプ、スライド、アニメーション、可視化を作成し、まず三つのデザイン方向案を提示します。 | 32.1k | 56.7k |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Stitch を使い、自律的なバトンパス型ループパターンで Web サイトを反復的に構築する方法をエージェントに教えます。外部サービスのアカウントが必要です。 | 17.7k | 62.4k |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | shadcn/ui コンポーネントを使ったアプリケーションの統合と構築について、コンポーネントの発見、インストール、カスタマイズ、ベストプラクティスを含む専門的なガイダンスを提供します。 | 17.7k | 59.8k |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Uizzeの参考資料を使い、プロジェクトのコードとアセットでUIを構築・改善します。 | 379 | 409k |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | 角丸の半径、光学的な位置合わせ、影、アイコンの状態に正確な値を用いて、面とアイコンの見た目を整えます。 | 13.9k | 58.7k |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | 文字の描画方法を設定・確認し、文字サイズの体系や字間からフォント機能、折り返し、省略表示、句読点までを扱います。 | 13.9k | 54k |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | 画像、スクリーンショット、モックアップを 1:1 の UI 実装として再現します。 | 379 | 153k |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | ブランド優先のランディングページ設計ツール。ブランドアイデンティティのインタビュー（色、タイポグラフィ、形状の言語）を行い、洗練されたランディングページを生成・反復改善する。経由で…. | 43.4k | 38.1k |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | AIでデザインのバリエーションを生成し、比較ボードを開いて、フィードバックを受けながら反復改良する。 | 143k |  |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | shadcn/ui コンポーネント（Radix UI + Tailwind 上に構築）、Tailwind CSS のユーティリティファーストなスタイリング、canvas ベースの視覚…を用いて、美しくアクセシブルなユーザーインターフェースを作成します。 | 162k |  |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | Open Design にミラーされた OpenAI のフロントエンドスキルで、抑制の利いた構成による質の高いランディングページやアプリ UI を作成できます。 | 112k | 3.5k |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | ダッシュボード、管理画面、設定ページなどのプロダクトUIについて、視覚的階層、デザイントークン、状態表示、デザインシステムの一貫性を改善します。 | 6.1k | 37.3k |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | マーケティングページや機能カード向けに、実際のプロダクトらしく見える疑似UIを静止画またはカーソル付きのアニメーションデモとして作成し、React と CSS で実装します。 | 4.6k | 29.9k |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | まずウェブサイトのデザインを画像として生成し、それからコードで構築します。 | 10k |  |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | 高コンバージョンのランディングページを構築するための完全な体系で、ヒアリング項目、ページ構成、レイアウト選定、コンバージョンを狙うコピーライティング、SEO、そして厳格なビジュアルルールを含みます。 | 17.5k |  |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | デザイン優先かつ仕様駆動の UI 生成用プロンプトを作成します。 | 10k | 3.1k |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | OpenAI による、新規のフロントエンドアプリ、ダッシュボード、ゲーム、視覚主導のUIをゼロから構築するためのスキル。 | 8.6k | 534 |

## デザインレビューと仕上げ

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | UI コードを Web インターフェースガイドラインと照合してレビューする Vercel のスキルで、アクセシビリティも対象に含む。 | 35.8k | 964k |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | 画面、フロー、インターフェース全体を、アクセシビリティ、レイアウト、文章、タイポグラフィ、色、UIの仕上げ、モーションの観点で審査し、優先度順に並べた一つのレポートを返す。 | 13.9k | 46.7k |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | インターフェースを洗練された印象に仕上げるためのデザインエンジニアリングの原則。 | 4.6k | 80.2k |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | デザイナーの目線によるQA：視覚・余白・階層の問題を見つけて修正し、--build を指定するとUIを作成中にチェックします。 | 143k |  |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | 配色、レイアウト、コンポーネント、モーションを、よくある AI 生成の見た目から遠ざけます。 | 11.2k | 13.6k |

## デザインシステムとブランド

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | 既成のテーマまたはカスタムテーマで、スライド、文書、レポート、ランディングページのスタイルを整えます。 | 207k | 113k |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | 任意の成果物にブランドの配色とタイポグラフィを適用し、例として Anthropic 自身のブランドを同梱する。 | 207k | 129k |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Higgsfield CLI と同梱の決定論的なローカルツールを通じて、完全なビジュアルブランドシステムを作成・拡張します：パレット、SVG ロゴマーク、タイポグラフィ、モックアップ… | 2.2k | 172k |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | UI UX Pro Max プロジェクトによる、3層のデザイントークン、コンポーネント仕様、スライド生成。 | 162k | 69.6k |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Stitch プロジェクトを分析し、意味づけされたデザインシステムを DESIGN.md ファイルにまとめます。 | 17.7k | 72.3k |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Tailwind CSS v4、デザイントークン、コンポーネントライブラリ、レスポンシブパターンを使い、拡張しやすいデザインシステムを構築します。 | 43.4k | 78.3k |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | 調色板の生成、セマンティックトークンの命名、形式間の変換、コントラストの測定によって配色システムを構築し、検証します。 | 13.9k | 49.9k |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | UX戦略、ブランドロゴキット、ビジュアルの方向性、ウェブサイトデザイン、UI監査を作成し、DESIGN.md、EXPERIENCE.md、BRAND.md の仕様書を出力します。 | 56.5k | 29.4k |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 有名ブランドのウェブサイトから抽出した DESIGN.md ファイル。プロジェクトに入れるだけで、そのブランドの見た目を借りられます。 | 139k |  |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Expo アプリのデザイントークンと再利用可能なコンポーネントを作成または拡張し、ハードコードされた色、余白、フォントのずれを監査します。 | 4.4k | 27.1k |
| [design.md](https://github.com/google-labs-code/design.md) | コーディングエージェントにビジュアルアイデンティティを記述するための Google のオープンフォーマットで、リンターとトークンのエクスポート機能を備えています。 | 29.9k |  |

## アニメーションとモーション

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Emil Kowalski のデザインエンジニアリング思想に基づく高い品質基準で、アニメーションとモーションのコードをレビューします。 | 64.4k | 373k |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | 上級モーションアドバイザーとしてコードベースのアニメーションとモーションのコードを調査し、優先度付きの監査結果と、他のエージェント向けの自己完結型実装計画を作成します。 | 64.4k | 336k |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | アニメーションを一から構築し、見え方の良し悪しを決める順序で判断を進めます。アニメーション自体の必要性、目的、使用するツール、その他の選択肢などを含みます。 | 64.4k | 288k |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Slack向けにサイズを調整し、検証済みのアニメーションGIFを作成します。 | 207k | 88.5k |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | GSAP公式のコアAPI向けスキルで、gsap.to()、from()、fromTo()、easing、duration、stagger、defaults、gsap.matchMedia()（レスポンシブ、prefers-reduced-motion）を扱います。 | 19.8k | 112k |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | GSAP公式のScrollTriggerスキルで、スクロール連動アニメーション、ピン留め（pinning）、scrub、トリガーを扱います。 | 19.8k | 107k |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | GSAP 公式のタイムライン用スキル。gsap.timeline()、position パラメータ、ネスト、再生制御を扱う。 | 19.8k | 103k |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | GSAP プラグインを使ったコードの作成とレビューを助け、プラグインの登録、スクロール、Flip、Draggable、SVG、テキスト、イージング系プラグインに対応します。 | 19.8k | 99.1k |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | モーションデザインの原則を適用し、感情に訴えかけつつ技術的に確かなアニメーションとトランジションを作成します。 | 4.4k | 34.9k |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | UI スレッドで動く React Native と Expo のアニメーションを構築し、ジェスチャー、シート、画面遷移、触覚フィードバックを扱います。 | 4.4k | 25.7k |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Web アプリ向けの本番対応 CSS トランジション。 | 6.8k |  |

## スライドとドキュメント

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | PowerPoint ファイルを作成、読み取り、編集し、レイアウト、テンプレート、スピーカーノートに対応する。 | 207k | 275k |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Feishu Slidesの資料を作成・編集し、ページの追加、削除、読み取り、部分的な差し替えに対応します。 | 18.4k | 457k |
| [ppt](https://clawhub.ai/zhj7860/ppt) | 講演原稿を、ミニマルな単一ファイルの縦型 HTML プレゼンテーションに変換します。 |  | 10.7k (ClawHub) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | 編集可能なPPTXプレゼンテーションを生成し、スライドの視覚表現を再構築し、ネイティブテンプレートに内容を流し込み、既存のPPTXファイルを強化します。 | 83.7k | 27k |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | PowerPoint プレゼンテーションの作成、確認、編集を支援し、レイアウト、テンプレート、プレースホルダー、ノート、グラフの信頼性と視覚的な品質確認を高めます。 |  | 58.8k (ClawHub) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 単一の HTML ファイルで横スワイプ式スライドを生成し、WebGL 背景、発表者ビュー、スピーカーノートを備えます。雑誌風とスイス風の2種類のスタイルがあります。 | 31.2k | 30.2k |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | 編集可能な PPTX のプレゼンテーションやスライドを生成し、ページのビジュアルを再構築し、再利用可能な Brand/Style/Layout/Deck ワークスペースを作成する、AI駆動のプレゼンテーションワークフロー。 | 83.7k |  |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | 開発者向けに、Slidev を使い、Markdown、Vue コンポーネント、コードハイライト、アニメーション、インタラクティブ機能を備えたWebスライドを作成し、発表する。 | 49.8k | 14.8k |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Apple Keynote 品質のスライドを、画面ごとに1枚のカードで表示し、キーボードの左右キーで移動できるようにします。 | 112k | 3.2k |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | 36 のテーマ、レイアウト、アニメーションを使った静的な HTML プレゼンテーションを作成し、キーボード操作と発表者モードに対応します。 | 9.4k | 22.3k |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 単一ファイルの HTML スライドを生成し、WebGL 背景とプレゼンター表示を備えます。スタイルは2種類あり、電子雑誌／電子インク風（セリフ体、暖色調）と Swiss International 風（サンセリフ体、グリッド）から選べます。 | 31.2k |  |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 一から作成するか、PowerPoint ファイルを変換して、動きに富んだ見栄えの良い HTML プレゼンテーションを作成します。 | 34.3k |  |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | 多様なスタイル、レイアウト、アニメーションに対応した、テンプレート駆動の専門的な静的 HTML プレゼンテーションを作成する。 | 9.4k |  |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | reveal.js で HTML スライドを作成し、フラグメントアニメーション、発表者ノート、コードハイライト、テーマ設定を実現します。 | 611 | 21.3k |

## 図解とフローチャート

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | アーキテクチャ、シーケンス、ERD、タイムラインなどの図を検証済みの単体 HTML として作成し、リポジトリの結合度も分析します。 | 107k | 203k |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | JSON Canvas ファイル（.canvas）を作成・編集し、ノード、エッジ、グループ、接続を扱えるようにします。 | 57.8k | 82.9k |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | ブランド仕様のアーキテクチャ図、アーキテクチャ差分図、IT現状図、フローチャート、シーケンス図、状態遷移図、ER／データモデル図、ステップ図、タイムライン、git グラフ、スイムレーン図、象限図を作成する。 | 81.3k | 43.5k |
| [anatomy](https://github.com/wheresryan22/anatomy) | 技術的な概念を、実際の機械の動く部品で説明する、詳細でインタラクティブな等角投影 SVG 図を作成します。 | 31.1k | 45.3k |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | 自然言語の説明から、フローチャート、マインドマップ、アーキテクチャ図などの Excalidraw 図を生成し、.excalidraw ファイルとして出力します。 | 42k | 35.4k |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | 図の生成と編集を、mcp-diagram-generator サーバー経由で行います。 |  | 32.6k (ClawHub) |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | draw.io/diagrams.net の図を作成・編集し、編集可能な `.drawio` ファイルとして出力する。 | 11.2k | 9.5k |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | 正確な SVG 技術図を作成し、PNG またはオフライン HTML として書き出し、対応する意味的 SVG を GIF にアニメーション化します。 | 12.2k |  |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | オフラインで開ける静的な D3 のプルリクエスト解説サイトを生成し、4 つの切り替え可能なキャンバス表示で審査者の理解を助けます。 | 774 | 29.2k |

## 画像・ポスター・ロゴ

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | 書かれたデザイン哲学をもとに、ポスターやビジュアルアートをPNGまたはPDF形式で作成します。 | 207k | 151k |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | p5.js を使い、シードで再現できる乱数と対話型パラメータによるアルゴリズムアートを作成します。 | 207k | 105k |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Higgsfield の商品撮影プロンプト強化機能を使い、GPT Image 2 / gpt_image_2 でブランド品質の商品画像を生成する。外部サービスのアカウントが必要です。 | 2.2k | 265k |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Higgsfield CLI を使って、クリック率の高い YouTube サムネイルと縦型動画のカバーを作成します。外部サービスのアカウントが必要です。 | 2.2k | 170k |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | 複数のAIプロバイダーを使って画像を生成し、参考画像、アスペクト比、保存済みプロンプトファイルからの一括生成に対応します。外部サービスのアカウントが必要です。 | 28.3k | 35.2k |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | 21種類のレイアウトと22種類のビジュアルスタイルを使い、専門的なインフォグラフィックを生成します。 | 28.3k | 34.5k |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | 記事のカバー画像を、種類・配色・描画・文字・雰囲気の5つの次元で生成し、11種のカラーパレットと7種の描画スタイルを組み合わせます。 | 28.3k | 33.4k |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | 記事の構造を分析し、視覚的な補助が必要な箇所を特定して、Type × Style × Palette の三次元アプローチでイラストを生成します。 | 28.3k | 33.2k |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | 強い視覚的インパクトを持つ、縦長のポスターまたはMoments風のシェア画像。 | 112k | 3.3k |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | 書名と筆名を入れ、ジャンルと投稿先サイズに合わせた小説の表紙プロンプトと表紙画像を作成します。 | 9.3k | 19.9k |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | ロゴおよびブランドマークのデザイン、ブリーフから制作用ファイルまで。 | 9k |  |

## 動画

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | HTML で記述された動画の作成、編集、レンダリングを行い、公開用映像、解説動画、字幕、グラフ、タイトルカードに対応する。 | 98.3k | 1.9M |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | ライブ発表用の HyperFrames スライドショーを作成し、段階的な表示、ホットスポット、発表者モードを提供します。 | 98.3k | 646k |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Figma のアセット、ブランドトークン、絵コンテのフレームを HyperFrames の動画に取り込みます。外部サービスのアカウントが必要です。 | 98.3k | 556k |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | 実績のある HyperFrames スタイルで、コラージュ、金融、科学解説などの新しい動画を作成します。外部サービスのアカウントが必要です。 | 98.3k | 388k |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | React で動画を作成するための Remotion スキルの入口です。 | 9.1k | 1M |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Remotion の動画、静止画、または編集可能なタイムラインを書き出します。外部サービスのアカウントが必要です。 | 9.1k | 554k |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Remotion動画の字幕を文字起こし、表示、アニメーション化します。 | 9.1k | 550k |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | 新しい Remotion の動画プロジェクトを開始します。 | 9.1k | 550k |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | AI生成モデル、AIアバター、Remotion や Hyperframes などのプログラム型フレームワークを使ったマーケティング動画の制作を支援します。 |  | 109k (ClawHub) |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Remotion を使い、Stitch プロジェクトから滑らかなトランジション、ズーム、テキストオーバーレイ付きのウォークスルー動画を生成する。 | 17.7k | 47.2k |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | OpenMotion で動画を作成・編集し、OpenGame でブラウザで遊べるゲームを構築します。外部サービスのアカウントが必要です。 | 19.5k |  |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Remotion と React でプログラムから動画を作成するためのルールを提供し、アニメーション、レンダリング、字幕、グラフ、メディア処理を扱います。 |  | 23.9k (ClawHub) |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 美術指導に基づく短編アニメーションと解説動画を作成し、テスト済みの36種類のスタイル、16の転用可能なレシピ、ローカルレンダリングを提供します。 | 8.5k |  |

## Apple スタイルとモバイル UI

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | Appleのインターフェース設計と、なめらかで物理的なモーションの考え方をWeb向けに翻訳したものです。 | 64.4k | 370k |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | iOS および macOS 向け SwiftUI コードの作成、レビュー、リファクタリングを支援し、状態管理、レイアウト、パフォーマンス、アニメーション、API 移行を扱います。 | 4k | 38.2k |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Apple の Human Interface Guidelines に沿った、SwiftUI によるネイティブ iOS インターフェースの構築を支援します。 | 43.4k | 26.1k |

## グラフとデータ可視化

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | NYT編集局のタイポグラフィ、段階的に現れるアニメーション、編集品質のチャート（折れ線、棒、範囲帯）。 | 112k | 3k |

## 3D とモデリング

| スキル | できること | スター | インストール |
| --- | --- | ---: | ---: |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | 3D CADの参数化部品、アセンブリ、機構、2D切断プロファイルを設計・編集し、build123d Pythonで記述してtext-to-cadビューアにライブ表示する。 | 28.4k | 16.4k |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | WebGLまたはWebGPU上のthree.jsシーンに、キーフレーム、スケルタル、モーフターゲットのアニメーション、手続き型モーション、クリップのブレンドを追加します。 | 5.1k | 41k |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Three.js のシーン構築の基礎を整え、WebGL または WebGPU 上で霧、カメラ、トーンマッピング、アニメーションループ、オブジェクト階層、変換を扱えるようにします。 | 5.1k | 37.6k |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Godot 4.7 の3Dシーンにカメラ、ライト、環境、マテリアル、GridMap を設定し、ヘッドレスで暗い表示や見えないメッシュを確認します。 | 14.3k | 20.9k |
| [img2threejs](https://github.com/img2threejs/img2threejs) | 参考画像を、ジェネレーター、Blender によるクリーンアップ、ホストモデルとの類似性レビューを経て、テクスチャ付き GLB に変換する。 | 23k | 3.9k |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | three.js r187 のシーンに標準・物理・アンリット材質、ライト、影、HDR環境光、トーンマッピングを設定し、表面を正しく見せます。 | 14.3k | 19.2k |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | three.js 向けにカスタム GLSL の頂点・フラグメントシェーダーを作成し、uniform、varying、インスタンシング、WebGPU 上の TSL ノードマテリアルを扱います。 | 5.1k | 35.1k |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | three.js のマテリアルの選択と設定を助け、アンリット、PBR、トゥーン、点と線のマテリアルに加え、WebGPU のノードマテリアルと TSL による同等の記述を扱います。 | 5.1k | 34.4k |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | 編集モード、モディファイア、コレクション、精密モデリング、シーン整理に対応する中核的な Blender モデリングの専門スキル。 | 6.6k |  |

<sub>スター数とインストール数は毎週更新しています。最終更新：2026-12-10。</sub>
<!-- LIST:END -->

## リストの更新方法

毎週の定期ジョブが [skills.sh](https://skills.sh) と [ClawHub](https://clawhub.ai) をデザイン関連のクエリで検索し、新しいスキルの `SKILL.md` を読み込みます。その内容を分類モデルにかけ、主な役割が視覚的な制作物の作成や改善（UI、スライド、図、チャート、画像、ロゴ、アニメーション、動画、3D、デザインシステムなど）にあるかを判定しています。ツールやライブラリを扱うスキルも、出力そのものがビジュアルであれば対象に含めます。一方、見た目に関する指針がなく、API経由でオフィスアプリのドキュメントやスライドを作成・編集するだけのスキルは除外します。別アカウントで再公開されたコピーも対象外です。外部サービスのアカウントが必要なスキルは、注記を付けたうえで掲載しています。

掲載には一定の利用実績も必要です。GitHub上のスキルは、リポジトリのスター数が500以上、かつskills.shでのインストール数が2,000以上であることを条件としています。ClawHubのみに掲載されているスキルは、ダウンロード数が10,000以上必要です。1つのリポジトリから掲載できるスキルは最大4件までで、新しいスキルは毎週数十件ずつ追加されます。

スター数はリポジトリ単位の値です。インストール数は各レジストリの集計値を使っており、レジストリをまたいだ合算は行いません。各セクション内の並び順は、累計インストール数、直近1週間のインストール数、スター数、最終更新の新しさから算出したスコアで決まります。数値は毎週更新されます。掲載スキルの全項目は [data/skills.json](../data/skills.json) に、審査の結果見送られたスキルとその理由は [data/candidates.json](../data/candidates.json) に記録しています。

## コントリビュート

スキルの提案はIssueまたはプルリクエストから行えます。自動収集の条件から漏れたスキルも、メンテナーの判断で追加できます。

マーカーに挟まれたリスト部分は自動生成されるため、その部分を直接編集せず、[data/skills.json](../data/skills.json) を編集するかIssueを立ててください。マーカー外の文章は直接編集できます。各スキルの説明文は英語で記述し、翻訳は自動生成しています。プルリクエストを出す前に [コントリビューションガイド](../CONTRIBUTING.md) を確認してください。

## ライセンス

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

法が許容する最大限の範囲において、コントリビューターは本リストに関する著作権および関連する権利をすべて放棄しています。掲載されている各スキルのライセンスは、それぞれのスキルに従います。

---

エージェントが作ったものを共有リンク付きのWebページとして公開する [Linkly Pages](https://pages.linkly.ai) の開発チームが管理しています。
