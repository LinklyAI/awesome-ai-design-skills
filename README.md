# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Agent skills that make the web pages, slides, diagrams, images and videos built by Claude Code, Codex, Cursor and other AI agents look designed, not generic.

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](data/skills.json) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

**English** | [简体中文](docs/README.zh-CN.md) | [日本語](docs/README.ja.md) | [Español](docs/README.es.md) | [Français](docs/README.fr.md) | [Русский](docs/README.ru.md)

AI agents write working frontend code, but left alone they reach for the same look every time: Inter, a purple gradient, a centered hero and three cards in a row. A design skill is a `SKILL.md` file (often with scripts and references) that gives the agent taste, rules and a way to check its own work. This list collects the design skills people actually install, grouped by what they help you make.

## How to install a skill

Most skills install with the open [skills CLI](https://github.com/vercel-labs/skills), which works with Claude Code, Codex, Cursor, OpenCode and other agents:

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

You can also copy the skill folder into `~/.claude/skills/` (Claude Code) or your agent's skills directory.

<!-- LIST:START -->
## Contents

- [Websites & Frontend UI](#websites--frontend-ui)
- [Design Review & Polish](#design-review--polish)
- [Design Systems & Brand](#design-systems--brand)
- [Animation & Motion](#animation--motion)
- [Slides & Documents](#slides--documents)
- [Diagrams](#diagrams)
- [Images, Posters & Logos](#images-posters--logos)
- [Video](#video)
- [Apple-Style & Mobile UI](#apple-style--mobile-ui)
- [Charts & Data Visualization](#charts--data-visualization)
- [3D](#3d)

## Websites & Frontend UI

- [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) - Anthropic's skill for distinctive, intentional visual design when building or reshaping a UI. 207k stars, 1.2M installs.
- [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) - Gives coding agents art direction, reference images and a browser check so websites stop looking AI-generated. 128k stars, 881k installs.
- [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) - Searchable library of UI styles, color palettes, font pairings and UX rules for web and mobile. 162k stars, 503k installs.
- [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) - Designs, critiques, audits and polishes frontends, with 20+ commands and checks for AI design tells. 125k stars, 476k installs.
- [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) - Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great. 64.4k stars, 526k installs.
- [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) - Manages shadcn components and projects — adding, searching, fixing, debugging, styling, and composing UI, including chat interfaces. 130k stars, 451k installs.
- [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) - Builds production-quality, accessible, responsive user-facing UIs. 124k stars, 95.9k installs.
- [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) - Builds multi-component HTML artifacts with React, Tailwind and shadcn/ui. 207k stars, 130k installs.
- [huashu-design](https://github.com/alchaincyf/huashu-design) - HTML-based high-fidelity prototypes, slides, animations and visualizations with expert review; always offers three design directions first. 32.1k stars, 56.7k installs.
- [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) - Teaches agents to iteratively build websites using Stitch with an autonomous baton-passing loop pattern. Needs an account with a hosted service. 17.7k stars, 62.4k installs.
- [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) - Expert guidance for integrating and building applications with shadcn/ui components, including component discovery, installation, customization, and best practices. 17.7k stars, 59.8k installs.
- [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) - Builds and improves UI with your project's code and assets, using Uizze references. 379 stars, 409k installs.
- [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) - Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. 13.9k stars, 58.7k installs.
- [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) - Sets and reviews how text renders, from type scale and spacing to font features, wrapping, truncation and punctuation. 13.9k stars, 54k installs.
- [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) - Recreate an image, screenshot, or mockup as a 1:1 UI implementation. 379 stars, 153k installs.
- [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) - Brand-first landing page designer — runs a brand-identity interview (colors, typography, shape language), then generates and iterates on a polished landing page via… 43.4k stars, 38.1k installs.
- [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) - Design shotgun: generate AI design variants, open a comparison board, get feedback, iterate. 143k stars.
- [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) - Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based visual… 162k stars.
- [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) - OpenAI's frontend skill, mirrored in Open Design: strong landing pages and app UIs with restrained composition. 112k stars, 3.5k installs.
- [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) - Improves product UI for dashboards, admin panels, and settings pages through visual hierarchy, tokens, states, and design-system consistency. 6.1k stars, 37.3k installs.
- [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) - Builds faux product UI that reads as real, as still illustrations or cursor-driven animated demos for marketing pages and feature cards, in React and CSS. 4.6k stars, 29.9k installs.
- [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) - Generates a website design as an image first, then builds it in code. 10k stars.
- [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) - Complete system for building high converting landing pages: intake questions, page structure, layout selection, conversion copywriting, SEO, plus strict visual rules… 17.5k stars.
- [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) - Writes design-first, spec-driven prompts for UI generation. 10k stars, 3.1k installs.
- [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) - OpenAI's skill for new frontend apps, dashboards, games and visually driven UI built from scratch. 8.6k stars, 534 installs.

## Design Review & Polish

- [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) - Vercel's skill that reviews UI code against its Web Interface Guidelines, accessibility included. 35.8k stars, 964k installs.
- [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) - Reviews a screen, flow or interface for accessibility, layout, writing, typography, color, polish and motion, returning one ranked report. 13.9k stars, 46.7k installs.
- [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) - Design engineering principles for making interfaces feel polished. 4.6k stars, 80.2k installs.
- [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) - Designer's eye QA: finds and fixes visual, spacing, hierarchy issues; --build checks UI while you build it. 143k stars.
- [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) - Keeps color, layout, components and motion away from the usual AI-generated look. 11.2k stars, 13.6k installs.

## Design Systems & Brand

- [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) - Styles slides, docs, reports and landing pages with ready-made or custom themes. 207k stars, 113k installs.
- [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) - Applies a brand's colors and typography to any artifact; ships with Anthropic's own brand as the example. 207k stars, 129k installs.
- [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) - Create and extend complete visual brand systems through the Higgsfield CLI and bundled deterministic local tooling: palettes, SVG logo marks, typography, mockups… 2.2k stars, 172k installs.
- [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) - Three-layer design tokens, component specs and slide generation, from the UI UX Pro Max project. 162k stars, 69.6k installs.
- [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) - Analyze Stitch projects and synthesize a semantic design system into DESIGN.md files. 17.7k stars, 72.3k installs.
- [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) - Build scalable design systems with Tailwind CSS v4, design tokens, component libraries, and responsive patterns. 43.4k stars, 78.3k installs.
- [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) - Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and measuring contrast. 13.9k stars, 49.9k installs.
- [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) - Creates UX strategy, brand kits, visual directions, website designs, and UI audits, with DESIGN.md, EXPERIENCE.md, and BRAND.md contracts. 56.5k stars, 29.4k installs.
- [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) - DESIGN.md files extracted from well-known brands' websites; drop one into a project to borrow its look. 139k stars.
- [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) - Creates or extends an Expo app's design tokens and reusable components, and audits hardcoded colors, spacing, and fonts for drift. 4.4k stars, 27.1k installs.
- [design.md](https://github.com/google-labs-code/design.md) - Google's open format for describing a visual identity to coding agents, with a linter and token export. 29.9k stars.

## Animation & Motion

- [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) - Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. 64.4k stars, 373k installs.
- [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) - Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other agents… 64.4k stars, 336k installs.
- [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) - Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, which tool, which… 64.4k stars, 288k installs.
- [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) - Creates animated GIFs sized and validated for Slack. 207k stars, 88.5k installs.
- [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) - Official GSAP skill for the core API — gsap.to(), from(), fromTo(), easing, duration, stagger, defaults, gsap.matchMedia() (responsive, prefers-reduced-motion). 19.8k stars, 112k installs.
- [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) - Official GSAP skill for ScrollTrigger — scroll-linked animations, pinning, scrub, triggers. 19.8k stars, 107k installs.
- [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) - Official GSAP skill for timelines — gsap.timeline(), position parameter, nesting, playback. 19.8k stars, 103k installs.
- [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) - Helps write and review code that uses GSAP plugins, covering plugin registration, scrolling, Flip, Draggable, SVG, text and easing plugins. 19.8k stars, 99.1k installs.
- [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) - Applies motion design principles to create emotionally-driven, technically sound animations and transitions. 4.4k stars, 34.9k installs.
- [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) - Builds React Native and Expo animations that run on the UI thread, covering gestures, sheets, screen transitions and haptics. 4.4k stars, 25.7k installs.
- [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) - Production-ready CSS transitions for web apps. 6.8k stars.

## Slides & Documents

- [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) - Creates, reads and edits PowerPoint files, including layouts, templates and speaker notes. 207k stars, 275k installs.
- [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) - Creates and edits Feishu Slides decks, including adding, deleting, reading and partially replacing slide pages. 18.4k stars, 457k installs.
- [ppt](https://clawhub.ai/zhj7860/ppt) - Turns a talk script into a minimalist, single-file vertical HTML presentation. 10.7k ClawHub downloads.
- [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) - Generates editable PPTX decks, reconstructs slide visuals, fills native templates, and enhances existing PPTX files through routed workflows. 83.7k stars, 27k installs.
- [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) - Helps create, inspect, and edit PowerPoint decks with reliable layouts, templates, placeholders, notes, charts, and visual QA. 58.8k ClawHub downloads.
- [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) - Generates single-file HTML slide decks with horizontal swipe, WebGL backgrounds, presenter view and speaker notes, in magazine or Swiss styles. 31.2k stars, 30.2k installs.
- [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) - AI-driven presentation workflow for generating editable PPTX decks and slides, reconstructing page visuals, creating reusable Brand/Style/Layout/Deck workspaces… 83.7k stars.
- [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) - Create and present web-based slidedecks for developers using Slidev with Markdown, Vue components, code highlighting, animations, and interactive features. 49.8k stars, 14.8k installs.
- [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) - Apple Keynote-quality slides, one card per screen, with keyboard left/right navigation. 112k stars, 3.2k installs.
- [html-ppt](https://github.com/lewislulu/html-ppt-skill) - Authors static HTML presentations from 36 themes, layouts, and animations, with keyboard navigation and presenter mode. 9.4k stars, 22.3k installs.
- [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) - Generates single-file HTML slide decks with WebGL backgrounds and presenter view, in two styles: e-magazine/e-ink (serif, warm) and Swiss International (sans, grid). 31.2k stars.
- [frontend-slides](https://github.com/zarazhangrui/frontend-slides) - Create stunning, animation-rich HTML presentations from scratch or by converting PowerPoint files. 34.3k stars.
- [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) - HTML PPT Studio — author professional static HTML presentations in many styles, layouts, and animations, all driven by templates. 9.4k stars.
- [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) - Builds reveal.js HTML presentations with fragment animations, speaker notes, code highlighting and themes. 611 stars, 21.3k installs.

## Diagrams

- [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) - Creates validated diagrams, from architecture and sequence to ERD and timeline, as standalone HTML, and analyzes repository coupling. 107k stars, 203k installs.
- [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) - Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections. 57.8k stars, 82.9k installs.
- [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) - Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data model, steps, timeline, git graph, swimlane, quadrant… 81.3k stars, 43.5k installs.
- [anatomy](https://github.com/wheresryan22/anatomy) - Builds detailed, interactive isometric SVG figures of real machines that explain a technical idea through their working parts. 31.1k stars, 45.3k installs.
- [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) - Generates Excalidraw diagrams such as flowcharts, mind maps and architecture diagrams from plain-language descriptions as .excalidraw files. 42k stars, 35.4k installs.
- [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) - Generates and edits diagrams through the mcp-diagram-generator server. 32.6k ClawHub downloads.
- [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) - Create and edit draw.io/diagrams.net diagrams as editable `.drawio` files. 11.2k stars, 9.5k installs.
- [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) - Create precise SVG technical diagrams, export PNG or offline HTML, and animate supported semantic SVGs to GIF. 12.2k stars.
- [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) - Generates a static, offline D3 walkthrough of a pull request with four toggleable canvas views for reviewer orientation. 774 stars, 29.2k installs.

## Images, Posters & Logos

- [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) - Creates posters and visual art as PNG or PDF from a written design philosophy. 207k stars, 151k installs.
- [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) - Creates algorithmic art with p5.js, seeded randomness and interactive parameters. 207k stars, 105k installs.
- [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) - Generate brand-quality product images through Higgsfield product-photoshoot prompt enhancement on GPT Image 2 / gpt_image_2. Needs an account with a hosted service. 2.2k stars, 265k installs.
- [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) - Create high-click-through YouTube thumbnails and vertical video covers through the Higgsfield CLI. Needs an account with a hosted service. 2.2k stars, 170k installs.
- [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) - Generates images through multiple AI providers, with reference images, aspect ratios, and batch runs from saved prompt files. Needs an account with a hosted service. 28.3k stars, 35.2k installs.
- [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) - Generate professional infographics with 21 layout types and 22 visual styles. 28.3k stars, 34.5k installs.
- [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) - Generates article cover images with 5 dimensions (type, palette, rendering, text, mood) combining 11 color palettes and 7 rendering styles. 28.3k stars, 33.4k installs.
- [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) - Analyzes article structure, identifies positions requiring visual aids, generates illustrations with Type × Style × Palette three-dimension approach. 28.3k stars, 33.2k installs.
- [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) - Vertical poster or Moments-style share image with strong visual impact. 112k stars, 3.3k installs.
- [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) - Builds novel cover prompts and generates cover images with the title and pen name, matched to genre and platform size. 9.3k stars, 19.9k installs.
- [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) - Professional logo and brand-mark design, from brief to production files. 9k stars.

## Video

- [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) - Makes, edits and renders videos written as HTML: launch films, explainers, captions, charts and title cards. 98.3k stars, 1.9M installs.
- [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) - Builds a HyperFrames slideshow to present live, with fragment reveals, hotspots and presenter mode. 98.3k stars, 646k installs.
- [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) - Brings Figma assets, brand tokens and storyboard frames into a HyperFrames video. Needs an account with a hosted service. 98.3k stars, 556k installs.
- [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) - Makes a new video in a proven HyperFrames style, such as collage, finance or science explainers. Needs an account with a hosted service. 98.3k stars, 388k installs.
- [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) - Entry point to the Remotion skills for building videos in React. 9.1k stars, 1M installs.
- [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) - Exports a Remotion video, still image or editable timeline. Needs an account with a hosted service. 9.1k stars, 554k installs.
- [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) - Transcribes, displays and animates captions in Remotion videos. 9.1k stars, 550k installs.
- [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) - Starts a new Remotion video project. 9.1k stars, 550k installs.
- [video](https://clawhub.ai/coreyhaines31/skills/video) - Helps produce marketing videos using AI generation models, AI avatars, and programmatic frameworks such as Remotion and Hyperframes. 109k ClawHub downloads.
- [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) - Generate walkthrough videos from Stitch projects using Remotion with smooth transitions, zooming, and text overlays. 17.7k stars, 47.2k installs.
- [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) - Creates and edits videos with OpenMotion, and builds playable browser games with OpenGame. Needs an account with a hosted service. 19.5k stars.
- [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) - Provides rules for building videos programmatically with Remotion and React, covering animation, rendering, captions, charts and media. 23.9k ClawHub downloads.
- [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) - Art-direction-driven short animations and explainer films: 36 tested styles, 16 transferable recipes, local rendering. 8.5k stars.

## Apple-Style & Mobile UI

- [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) - Apple's approach to interface design and fluid, physical motion, translated for the web. 64.4k stars, 370k installs.
- [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) - Guides writing, reviewing, and refactoring SwiftUI code for iOS and macOS covering state, layout, performance, animation, and API migration. 4k stars, 38.2k installs.
- [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) - Guides building native iOS interfaces in SwiftUI that follow Apple's Human Interface Guidelines. 43.4k stars, 26.1k installs.

## Charts & Data Visualization

- [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) - NYT-newsroom typography, staggered reveal animation, and editorial-grade charts (line, bar, or range band). 112k stars, 3k installs.

## 3D

- [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) - Designs and edits 3D CAD - parametric parts, assemblies, mechanisms and 2D cut profiles, written as build123d Python and shown live in the text-to-cad viewer. 28.4k stars, 16.4k installs.
- [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) - Adds keyframe, skeletal and morph-target animation, procedural motion and clip blending to three.js scenes on WebGL or WebGPU. 5.1k stars, 41k installs.
- [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) - Sets up Three.js scenes on WebGL or WebGPU, covering fog, cameras, tone mapping, the animation loop, object hierarchies and transforms. 5.1k stars, 37.6k installs.
- [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) - Sets up Godot 4.7 3D scenes with cameras, lights, environment, materials and GridMap, checked headlessly for dark or missing meshes. 14.3k stars, 20.9k installs.
- [img2threejs](https://github.com/img2threejs/img2threejs) - Turn reference images into textured GLBs with a generator, Blender cleanup and host-model likeness review. 23k stars, 3.9k installs.
- [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) - Lights and shades three.js r187 scenes with standard, physical and unlit materials, shadows, HDR environment lighting and tone mapping. 14.3k stars, 19.2k installs.
- [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) - Writes custom GLSL vertex and fragment shaders for three.js, covering uniforms, varyings, instancing and TSL node materials on WebGPU. 5.1k stars, 35.1k installs.
- [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) - Helps choose and configure three.js materials, from unlit and PBR to toon, point and line, with WebGPU node-material and TSL equivalents. 5.1k stars, 34.4k installs.
- [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) - Core Blender modeling specialist for Edit Mode, modifiers, collections, precision modeling, and scene organization. 6.6k stars.

<sub>Star and install counts are refreshed every week. Last update: 2026-12-10.</sub>
<!-- LIST:END -->

## How this list is maintained

- Skills are included when they mainly improve visual output and show real use: installs on [skills.sh](https://skills.sh), [ClawHub](https://clawhub.ai) or [SkillHub](https://skillhub.cn), GitHub stars, and recent updates.
- Stars belong to the repository a skill lives in. Install counts come from each registry and are never added across registries.
- Within each section, skills are ordered by a combination of installs, recent installs, stars and freshness. Numbers are refreshed weekly; [data/skills.json](data/skills.json) holds every field.

## Contributing

Suggestions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work. Each listed skill keeps its own license.

---

Maintained by the team behind [Linkly Pages](https://pages.linkly.ai), which turns what your agent designs into a shareable web page.
