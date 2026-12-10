# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 让 Claude Code、Codex、Cursor 等 AI Agent 做出来的网页、幻灯片、图示、图片和视频更有设计感、不再千篇一律的 Agent Skill 合集。

[English](../README.md) | **简体中文** | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md) | [Русский](README.ru.md)

AI Agent 写得出能跑的前端代码，但放任不管时，它每次都会做出同一个样子：Inter 字体、紫色渐变、居中的大标题、一排三张卡片。设计类 skill 是一个 `SKILL.md` 文件（常附带脚本和参考资料），给 Agent 审美、规则，以及检查自己作品的方法。这份清单收录大家真正在装的设计类 skill，按它们帮你做的东西分类。

## 怎么安装 skill

大多数 skill 可以用开源的 [skills 命令行工具](https://github.com/vercel-labs/skills) 安装，支持 Claude Code、Codex、Cursor、OpenCode 等 Agent：

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

也可以把 skill 文件夹复制到 `~/.claude/skills/`（Claude Code）或你所用 Agent 的 skills 目录。

<!-- LIST:START -->
## 目录

- [网站与前端界面](#网站与前端界面)
- [设计评审与打磨](#设计评审与打磨)
- [设计系统与品牌](#设计系统与品牌)
- [动画与动效](#动画与动效)
- [幻灯片与文档](#幻灯片与文档)
- [图示与流程图](#图示与流程图)
- [图片、海报与 Logo](#图片海报与-logo)
- [视频](#视频)
- [Apple 风格与移动端界面](#apple-风格与移动端界面)
- [图表与数据可视化](#图表与数据可视化)
- [3D 与建模](#3d-与建模)

## 网站与前端界面

- [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) - Anthropic's skill for distinctive, intentional visual design when building or reshaping a UI. ★ 207k，安装 1.2M。
- [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) - Searchable library of UI styles, color palettes, font pairings and UX rules for web and mobile. ★ 162k，安装 499k。
- [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) - Gives coding agents art direction, reference images and a browser check so websites stop looking AI-generated. ★ 128k，安装 881k。
- [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) - Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great. ★ 64.4k，安装 521k。
- [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) - Designs, critiques, audits and polishes frontends, with 20+ commands and checks for AI design tells. ★ 125k，安装 471k。
- [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) - Manages shadcn components and projects — adding, searching, fixing, debugging, styling, and composing UI, including chat interfaces. ★ 130k，安装 272k。
- [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) - Builds production-quality, accessible, responsive user-facing UIs. ★ 124k，安装 95.9k。
- [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) - Builds multi-component HTML artifacts with React, Tailwind and shadcn/ui. ★ 207k，安装 129k。
- [higgsfield-websites](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-websites) - Build, edit, and deploy full-stack websites, apps and games via the Higgsfield CLI (`higgsfield website …`). ★ 2.2k，安装 203k。
- [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) - Builds and improves UI with your project's code and assets, using Uizze references. ★ 369，安装 409k。
- [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) - Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based visual… ★ 162k。
- [huashu-design](https://github.com/alchaincyf/huashu-design) - HTML-based high-fidelity prototypes, slides, animations and visualizations with expert review; always offers three design directions first. ★ 32.1k，安装 46.7k。
- [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) - Design shotgun: generate AI design variants, open a comparison board, get feedback, iterate. ★ 143k。
- [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) - Teaches agents to iteratively build websites using Stitch with an autonomous baton-passing loop pattern. ★ 17.7k，安装 55.5k。
- [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) - Expert guidance for integrating and building applications with shadcn/ui components, including component discovery, installation, customization, and best practices. ★ 17.7k，安装 52.6k。
- [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) - Recreate an image, screenshot, or mockup as a 1:1 UI implementation. ★ 369，安装 153k。
- [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) - Brand-first landing page designer — runs a brand-identity interview (colors, typography, shape language), then generates and iterates on a polished landing page via… ★ 43.4k，安装 38.1k。
- [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) - OpenAI's frontend skill, mirrored in Open Design: strong landing pages and app UIs with restrained composition. ★ 112k。
- [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) - Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. ★ 13.9k。
- [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) - Generates a website design as an image first, then builds it in code. ★ 10k。
- [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) - Complete system for building high converting landing pages: intake questions, page structure, layout selection, conversion copywriting, SEO, plus strict visual rules… ★ 17.5k。
- [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) - Writes design-first, spec-driven prompts for UI generation. ★ 10k。
- [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) - OpenAI's skill for new frontend apps, dashboards, games and visually driven UI built from scratch. ★ 8.6k。

## 设计评审与打磨

- [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) - Vercel's skill that reviews UI code against its Web Interface Guidelines, accessibility included. ★ 35.8k，安装 959k。
- [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) - Designer's eye QA: finds and fixes visual, spacing, hierarchy issues; --build checks UI while you build it. ★ 143k。
- [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) - Design engineering principles for making interfaces feel polished. ★ 4.6k，安装 80.2k。
- [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) - Keeps color, layout, components and motion away from the usual AI-generated look. ★ 11.2k。

## 设计系统与品牌

- [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) - Applies a brand's colors and typography to any artifact; ships with Anthropic's own brand as the example. ★ 207k，安装 129k。
- [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) - Styles slides, docs, reports and landing pages with ready-made or custom themes. ★ 207k，安装 113k。
- [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) - Create and extend complete visual brand systems through the Higgsfield CLI and bundled deterministic local tooling: palettes, SVG logo marks, typography, mockups… ★ 2.2k，安装 170k。
- [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) - Build scalable design systems with Tailwind CSS v4, design tokens, component libraries, and responsive patterns. ★ 43.4k，安装 74.6k。
- [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) - Analyze Stitch projects and synthesize a semantic design system into DESIGN.md files. ★ 17.7k，安装 65.8k。
- [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) - Three-layer design tokens, component specs and slide generation, from the UI UX Pro Max project. ★ 162k。
- [brand](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/brand) - Brand voice, visual identity and consistency checks, from the UI UX Pro Max project. ★ 162k。
- [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) - DESIGN.md files extracted from well-known brands' websites; drop one into a project to borrow its look. ★ 139k。
- [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) - Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and measuring contrast. ★ 13.9k。
- [design.md](https://github.com/google-labs-code/design.md) - Google's open format for describing a visual identity to coding agents, with a linter and token export. ★ 29.9k。

## 动画与动效

- [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) - Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. ★ 64.4k，安装 370k。
- [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) - Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other agents… ★ 64.4k，安装 332k。
- [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) - Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, which tool, which… ★ 64.4k，安装 285k。
- [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) - Creates animated GIFs sized and validated for Slack. ★ 207k，安装 88.1k。
- [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) - Official GSAP skill for the core API — gsap.to(), from(), fromTo(), easing, duration, stagger, defaults, gsap.matchMedia() (responsive, prefers-reduced-motion). ★ 19.8k，安装 110k。
- [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) - Official GSAP skill for ScrollTrigger — scroll-linked animations, pinning, scrub, triggers. ★ 19.8k，安装 105k。
- [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) - Official GSAP skill for timelines — gsap.timeline(), position parameter, nesting, playback. ★ 19.8k，安装 102k。
- [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) - Production-ready CSS transitions for web apps. ★ 6.8k。
- [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) - Applies motion design principles to create emotionally-driven, technically sound animations and transitions. ★ 4.4k。

## 幻灯片与文档

- [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) - Creates, reads and edits PowerPoint files, including layouts, templates and speaker notes. ★ 207k，安装 274k。
- [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) - AI-driven presentation workflow for generating editable PPTX decks and slides, reconstructing page visuals, creating reusable Brand/Style/Layout/Deck workspaces… ★ 83.7k。
- [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) - Generates single-file HTML slide decks with WebGL backgrounds and presenter view, in two styles: e-magazine/e-ink (serif, warm) and Swiss International (sans, grid). ★ 31.2k。
- [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) - HTML PPT Studio — author professional static HTML presentations in many styles, layouts, and animations, all driven by templates. ★ 9.4k。
- [ppt](https://clawhub.ai/zhj7860/ppt) - Turns a talk script into a minimalist, single-file vertical HTML presentation. SkillHub 安装 6.4k。
- [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) - Create and present web-based slidedecks for developers using Slidev with Markdown, Vue components, code highlighting, animations, and interactive features. ★ 49.8k。
- [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) - Apple Keynote-quality slides, one card per screen, with keyboard left/right navigation. ★ 112k。
- [frontend-slides](https://github.com/zarazhangrui/frontend-slides) - Create stunning, animation-rich HTML presentations from scratch or by converting PowerPoint files. ★ 34.3k。

## 图示与流程图

- [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) - Generates and edits diagrams through the mcp-diagram-generator server. ClawHub 下载 32.6k。
- [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) - Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections. ★ 57.8k，安装 82.6k。
- [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) - Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data model, steps, timeline, git graph, swimlane, quadrant… ★ 81.3k。
- [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) - Create precise SVG technical diagrams, export PNG or offline HTML, and animate supported semantic SVGs to GIF. ★ 12.2k。
- [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) - Create and edit draw.io/diagrams.net diagrams as editable `.drawio` files. ★ 11.2k。

## 图片、海报与 Logo

- [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) - Creates posters and visual art as PNG or PDF from a written design philosophy. ★ 207k，安装 150k。
- [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) - Generate brand-quality product images through Higgsfield product-photoshoot prompt enhancement on GPT Image 2 / gpt_image_2. ★ 2.2k，安装 265k。
- [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) - Create high-click-through YouTube thumbnails and vertical video covers through the Higgsfield CLI. ★ 2.2k，安装 170k。
- [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) - Creates algorithmic art with p5.js, seeded randomness and interactive parameters. ★ 207k，安装 105k。
- [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) - Generates article cover images with 5 dimensions (type, palette, rendering, text, mood) combining 11 color palettes and 7 rendering styles. ★ 28.3k。
- [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) - Generate professional infographics with 21 layout types and 22 visual styles. ★ 28.3k。
- [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) - Analyzes article structure, identifies positions requiring visual aids, generates illustrations with Type × Style × Palette three-dimension approach. ★ 28.3k。
- [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) - Vertical poster or Moments-style share image with strong visual impact. ★ 112k。
- [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) - Professional logo and brand-mark design, from brief to production files. ★ 9k。

## 视频

- [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) - Makes, edits and renders videos written as HTML: launch films, explainers, captions, charts and title cards. ★ 98.2k，安装 1.8M。
- [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) - Builds a HyperFrames slideshow to present live, with fragment reveals, hotspots and presenter mode. ★ 98.2k，安装 640k。
- [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) - Brings Figma assets, brand tokens and storyboard frames into a HyperFrames video. ★ 98.2k，安装 550k。
- [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) - Entry point to the Remotion skills for building videos in React. ★ 9.1k，安装 1M。
- [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) - Makes a new video in a proven HyperFrames style, such as collage, finance or science explainers. ★ 98.2k，安装 375k。
- [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) - Exports a Remotion video, still image or editable timeline. ★ 9.1k，安装 543k。
- [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) - Starts a new Remotion video project. ★ 9.1k，安装 540k。
- [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) - Transcribes, displays and animates captions in Remotion videos. ★ 9.1k，安装 539k。
- [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) - Generate walkthrough videos from Stitch projects using Remotion with smooth transitions, zooming, and text overlays. ★ 17.7k，安装 38.9k。
- [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) - Creates and edits videos with OpenMotion, and builds playable browser games with OpenGame. ★ 19.5k。
- [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) - Art-direction-driven short animations and explainer films: 36 tested styles, 16 transferable recipes, local rendering. ★ 8.5k。

## Apple 风格与移动端界面

- [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) - Apple's approach to interface design and fluid, physical motion, translated for the web. ★ 64.4k，安装 366k。

## 图表与数据可视化

- [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) - NYT-newsroom typography, staggered reveal animation, and editorial-grade charts (line, bar, or range band). ★ 112k。

## 3D 与建模

- [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) - Designs and edits 3D CAD - parametric parts, assemblies, mechanisms and 2D cut profiles, written as build123d Python and shown live in the text-to-cad viewer. ★ 28.4k。
- [img2threejs](https://github.com/img2threejs/img2threejs) - Turn reference images into textured GLBs with a generator, Blender cleanup and host-model likeness review. ★ 23k。
- [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) - Core Blender modeling specialist for Edit Mode, modifiers, collections, precision modeling, and scene organization. ★ 6.6k。

<sub>星数和安装量每周更新，最近一次：2026-12-10。</sub>
<!-- LIST:END -->

## 这份清单怎么维护

- 收录标准：主要作用是改善视觉产出，并且确实有人在用，看 [skills.sh](https://skills.sh)、[ClawHub](https://clawhub.ai)、[SkillHub](https://skillhub.cn) 的安装量、GitHub 星数和最近更新。
- 星数是 skill 所在仓库的星数。安装量取自各个平台，不同平台的数字不相加。
- 每个分类内按安装量、近期安装量、星数和更新时间综合排序。数字每周更新，完整字段见 [data/skills.json](../data/skills.json)。

## 参与贡献

欢迎推荐。提交前请先看[贡献指南](../CONTRIBUTING.md)。

## 许可

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允许的范围内，贡献者放弃本清单的全部著作权及相关权利。清单中的每个 skill 仍适用其自身的许可。

---

由 [Linkly Pages](https://pages.linkly.ai) 团队维护。Linkly Pages 能把你的 Agent 设计出来的东西变成可以分享的网页。
