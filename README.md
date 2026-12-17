# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Find the right design skill for Claude Code, Codex or Cursor. See what it can do before you install it.

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](data/skills.json) [![Updates weekly](https://img.shields.io/badge/updates-weekly-4c6ef5)](#how-this-list-is-maintained) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

**English** | [简体中文](docs/README.zh-CN.md) | [日本語](docs/README.ja.md) | [Español](docs/README.es.md) | [Français](docs/README.fr.md) | [Русский](docs/README.ru.md)

<a href="https://ai-design-skills.linklyai.page/"><img src="assets/hero.webp" alt="Live demos of eight design skills: 3D materials, a website, slides, iOS screens, a diagram, motion, a chart and posters" width="100%"></a>

Try a new look for a [landing page](https://ai-design-skills.linklyai.page/frontend/frontend-design), step through a [slide deck](https://ai-design-skills.linklyai.page/slides/frontend-slides) or change the finish on a [3D model](https://ai-design-skills.linklyai.page/3d/threejs-materials). Each demo includes an example prompt and an install command.

With tens of thousands of skills to choose from, where do you start? We use automated checks and human review to shortlist the standouts in 11 design categories, from websites and slides to diagrams, video and 3D. We update the list every week.

**[Explore the live demos](https://ai-design-skills.linklyai.page/)**

## How to install a skill

Most skills install with the [skills CLI](https://github.com/vercel-labs/skills), which works with Claude Code, Codex, Cursor, OpenCode and other agents:

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

You can also copy the skill folder into `~/.claude/skills/` for Claude Code, or into your agent's skills directory.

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

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | Anthropic's skill for distinctive, intentional visual design when building or reshaping a UI. | 208k | 1.2M | 90 | [View](https://ai-design-skills.linklyai.page/frontend/frontend-design) |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | Gives coding agents art direction, reference images and a browser check so websites stop looking AI-generated. | 129k | 881k | 87 | [View](https://ai-design-skills.linklyai.page/frontend/taste-skill) |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | Designs, critiques, audits and polishes frontends, with 20+ commands and checks for AI design tells. | 126k | 484k | 87 | [View](https://ai-design-skills.linklyai.page/frontend/impeccable) |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Searchable library of UI styles, color palettes, font pairings and UX rules for web and mobile. | 163k | 511k | 86 | [View](https://ai-design-skills.linklyai.page/apple/ui-ux-pro-max) |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great. | 65.2k | 535k | 85 | [View](https://ai-design-skills.linklyai.page/frontend/emil-design-eng) |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | Manages shadcn components and projects — adding, searching, fixing, debugging, styling, and composing UI, including chat interfaces. | 131k | 456k | 72 | [View](https://ai-design-skills.linklyai.page/frontend/shadcn) |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | Builds production-quality, accessible, responsive user-facing UIs. | 125k | 95.9k | 71 | [View](https://ai-design-skills.linklyai.page/frontend/frontend-ui-engineering) |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | Builds multi-component HTML artifacts with React, Tailwind and shadcn/ui. | 208k | 131k | 66 | [View](https://ai-design-skills.linklyai.page/frontend/web-artifacts-builder) |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | HTML-based high-fidelity prototypes, slides, animations and visualizations with expert review; always offers three design directions first. | 32.2k | 57k | 55 | [View](https://ai-design-skills.linklyai.page/frontend/huashu-design) |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Teaches agents to iteratively build websites using Stitch with an autonomous baton-passing loop pattern. Needs an account with a hosted service. | 18k | 63.2k | 52 | [View](https://ai-design-skills.linklyai.page/frontend/stitch-loop) |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | Expert guidance for integrating and building applications with shadcn/ui components, including component discovery, installation, customization, and best practices. | 18k | 60.6k | 52 | [View](https://ai-design-skills.linklyai.page/frontend/shadcn-ui) |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. | 14.1k | 60.1k | 48 | [View](https://ai-design-skills.linklyai.page/frontend/better-ui) |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | Sets and reviews how text renders, from type scale and spacing to font features, wrapping, truncation and punctuation. | 14.1k | 55.4k | 47 | [View](https://ai-design-skills.linklyai.page/frontend/better-typography) |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Builds and improves UI with your project's code and assets, using Uizze references. | 406 | 409k | 46 | [View](https://ai-design-skills.linklyai.page/frontend/uizze-ui) |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | Brand-first landing page designer — runs a brand-identity interview (colors, typography, shape language), then generates and iterates on a polished landing page via… | 43.6k | 38.1k | 44 | [View](https://ai-design-skills.linklyai.page/frontend/brand-landingpage) |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | Recreate an image, screenshot, or mockup as a 1:1 UI implementation. | 406 | 153k | 42 | [View](https://ai-design-skills.linklyai.page/frontend/image-to-ui) |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | Design shotgun: generate AI design variants, open a comparison board, get feedback, iterate. | 144k |  | 33 | [View](https://ai-design-skills.linklyai.page/frontend/design-shotgun) |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | Improves product UI for dashboards, admin panels, and settings pages through visual hierarchy, tokens, states, and design-system consistency. | 6.1k | 37.8k | 31 | [View](https://ai-design-skills.linklyai.page/frontend/interface-design) |
| [antislop](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop) | Rules that steer AI coding agents away from generic UI, web pages, copy, and comments, requiring every visual choice to have a stated purpose. | 11.4k | 15.8k | 31 | [View](https://ai-design-skills.linklyai.page/frontend/antislop) |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based visual… | 163k |  | 30 | [View](https://ai-design-skills.linklyai.page/frontend/ui-styling) |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | Builds faux product UI that reads as real, as still illustrations or cursor-driven animated demos for marketing pages and feature cards, in React and CSS. | 4.7k | 30.8k | 29 | [View](https://ai-design-skills.linklyai.page/frontend/stageshow) |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | OpenAI's frontend skill, mirrored in Open Design: strong landing pages and app UIs with restrained composition. | 112k | 3.5k | 27 | [View](https://ai-design-skills.linklyai.page/frontend/frontend-skill) |
| [penpot-uiux-design](https://github.com/github/awesome-copilot/tree/HEAD/skills/penpot-uiux-design) | Guidance for building UI/UX designs in Penpot via MCP tools, with components, design tokens, accessibility checks and platform specs. | 42.1k | 13.1k | 26 | [View](https://ai-design-skills.linklyai.page/frontend/penpot-uiux-design) |
| [antislop-layoutmobile](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-layoutmobile) | Makes layouts reflow correctly from phone to desktop by covering breakpoints, grids, overflow, and tap targets. | 11.4k | 12.3k | 24 | [View](https://ai-design-skills.linklyai.page/frontend/antislop-layoutmobile) |
| [web-design-engineer](https://github.com/conardli/garden-skills/tree/HEAD/skills/web-design-engineer) | Builds and redesigns browser-based visual artifacts in HTML, CSS, JavaScript and React, such as pages, dashboards, slide decks and charts. | 16.7k | 11.2k | 21 | [View](https://ai-design-skills.linklyai.page/frontend/web-design-engineer) |
| [gemini-frontend-design](https://github.com/google-gemini/demolab/tree/HEAD/skills/gemini-frontend-design) | Guides the design and build of polished websites and web apps tailored to a brief, covering layout, color, typography, imagery, and motion. | 7.6k | 10.7k | 19 | [View](https://ai-design-skills.linklyai.page/frontend/gemini-frontend-design) |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | Generates a website design as an image first, then builds it in code. | 10.4k |  | 18 | [View](https://ai-design-skills.linklyai.page/frontend/image-to-code) |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | Complete system for building high converting landing pages: intake questions, page structure, layout selection, conversion copywriting, SEO, plus strict visual rules… | 17.6k |  | 17 | [View](https://ai-design-skills.linklyai.page/frontend/landing-page-design) |
| [refactoring-ui](https://github.com/wondelai/skills/tree/HEAD/refactoring-ui) | Audits and fixes visual hierarchy, spacing, color, and depth in web UIs using constrained scales and grayscale-first design. | 3.4k | 12.6k | 15 | [View](https://ai-design-skills.linklyai.page/frontend/refactoring-ui) |
| [web-typography](https://github.com/wondelai/skills/tree/HEAD/web-typography) | Helps choose, pair, and implement web typefaces for readable content, covering line length, line height, hierarchy, and font loading. | 3.4k | 11.5k | 14 | [View](https://ai-design-skills.linklyai.page/frontend/web-typography) |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | Writes design-first, spec-driven prompts for UI generation. | 10.4k | 3.1k | 12 | [View](https://ai-design-skills.linklyai.page/frontend/design-first-ui-prompting) |
| [bencium-innovative-ux-designer](https://github.com/bencium/bencium-marketplace/tree/HEAD/bencium-innovative-ux-designer/skills/bencium-innovative-ux-designer) | Develops an original, typography-led visual language for brand, web, or product work, with the human choosing the direction. | 511 | 9.1k | 8 | [View](https://ai-design-skills.linklyai.page/frontend/bencium-innovative-ux-designer) |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | OpenAI's skill for new frontend apps, dashboards, games and visually driven UI built from scratch. | 8.7k | 552 | 7 | [View](https://ai-design-skills.linklyai.page/frontend/frontend-app-builder) |

## Design Review & Polish

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | Vercel's skill that reviews UI code against its Web Interface Guidelines, accessibility included. | 35.9k | 979k | 81 | [View](https://ai-design-skills.linklyai.page/review/web-design-guidelines) |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | Reviews a screen, flow or interface for accessibility, layout, writing, typography, color, polish and motion, returning one ranked report. | 14.1k | 47.8k | 46 | [View](https://ai-design-skills.linklyai.page/review/better-interface) |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | Design engineering principles for making interfaces feel polished. | 4.6k | 80.2k | 42 | [View](https://ai-design-skills.linklyai.page/review/make-interfaces-feel-better) |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | Designer's eye QA: finds and fixes visual, spacing, hierarchy issues; --build checks UI while you build it. | 144k |  | 33 | [View](https://ai-design-skills.linklyai.page/review/design-review) |
| [unslop](https://github.com/heydamir/unslop/tree/HEAD/skills/unslop) | Turns vibecoded, AI-looking UI into a designed interface with its own character, fixing spacing, color, type, copy and visuals in nine passes. | 29.9k | 11.3k | 32 | [View](https://ai-design-skills.linklyai.page/review/unslop) |
| [web-design-reviewer](https://github.com/github/awesome-copilot/tree/HEAD/skills/web-design-reviewer) | Inspects locally or remotely running websites visually and fixes responsive, accessibility, and layout design issues in the source code. | 42.1k | 15k | 31 | [View](https://ai-design-skills.linklyai.page/review/web-design-reviewer) |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | Keeps color, layout, components and motion away from the usual AI-generated look. | 11.4k | 14.2k | 29 | [View](https://ai-design-skills.linklyai.page/review/antislop-ui) |
| [antislop-human](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-human) | Makes UI usable for people with different eyes, hands, and setups, covering contrast, keyboard access, focus, states, and interaction cues. | 11.4k | 12.5k | 28 | [View](https://ai-design-skills.linklyai.page/review/antislop-human) |

## Design Systems & Brand

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | Styles slides, docs, reports and landing pages with ready-made or custom themes. | 208k | 115k | 66 | [View](https://ai-design-skills.linklyai.page/design-system/theme-factory) |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | Applies a brand's colors and typography to any artifact; ships with Anthropic's own brand as the example. | 208k | 130k | 65 | [View](https://ai-design-skills.linklyai.page/design-system/brand-guidelines) |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | Three-layer design tokens, component specs and slide generation, from the UI UX Pro Max project. | 163k | 71.9k | 56 | [View](https://ai-design-skills.linklyai.page/design-system/design-system) |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Create and extend complete visual brand systems through the Higgsfield CLI and bundled deterministic local tooling: palettes, SVG logo marks, typography, mockups… | 2.2k | 176k | 55 | [View](https://ai-design-skills.linklyai.page/design-system/higgsfield-brandkit) |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Analyze Stitch projects and synthesize a semantic design system into DESIGN.md files. | 18k | 73.1k | 55 | [View](https://ai-design-skills.linklyai.page/design-system/design-md) |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Build scalable design systems with Tailwind CSS v4, design tokens, component libraries, and responsive patterns. | 43.6k | 78.9k | 51 | [View](https://ai-design-skills.linklyai.page/design-system/tailwind-design-system) |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | Creates UX strategy, brand kits, visual directions, website designs, and UI audits, with DESIGN.md, EXPERIENCE.md, and BRAND.md contracts. | 56.6k | 31.4k | 47 | [View](https://ai-design-skills.linklyai.page/design-system/bmad-agent-ux-designer) |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and measuring contrast. | 14.1k | 51.1k | 46 | [View](https://ai-design-skills.linklyai.page/design-system/better-colors) |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | DESIGN.md files extracted from well-known brands' websites; drop one into a project to borrow its look. | 140k |  | 32 | [View](https://ai-design-skills.linklyai.page/design-system/awesome-design-md) |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Creates or extends an Expo app's design tokens and reusable components, and audits hardcoded colors, spacing, and fonts for drift. | 4.4k | 27.7k | 31 | [View](https://ai-design-skills.linklyai.page/design-system/expo-design-system) |
| [design.md](https://github.com/google-labs-code/design.md) | Google's open format for describing a visual identity to coding agents, with a linter and token export. | 30k |  | 14 | [View](https://ai-design-skills.linklyai.page/design-system/design-md-spec) |

## Animation & Motion

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. | 65.2k | 381k | 81 | [View](https://ai-design-skills.linklyai.page/animation/review-animations) |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, which tool, which… | 65.2k | 297k | 80 | [View](https://ai-design-skills.linklyai.page/animation/animate) |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other agents… | 65.2k | 343k | 80 | [View](https://ai-design-skills.linklyai.page/animation/improve-animations) |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Creates animated GIFs sized and validated for Slack. | 208k | 89.5k | 62 | [View](https://ai-design-skills.linklyai.page/animation/slack-gif-creator) |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | Official GSAP skill for the core API — gsap.to(), from(), fromTo(), easing, duration, stagger, defaults, gsap.matchMedia() (responsive, prefers-reduced-motion). | 19.9k | 115k | 57 | [View](https://ai-design-skills.linklyai.page/animation/gsap-core) |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | Official GSAP skill for ScrollTrigger — scroll-linked animations, pinning, scrub, triggers. | 19.9k | 110k | 55 | [View](https://ai-design-skills.linklyai.page/animation/gsap-scrolltrigger) |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | Official GSAP skill for timelines — gsap.timeline(), position parameter, nesting, playback. | 19.9k | 106k | 55 | [View](https://ai-design-skills.linklyai.page/animation/gsap-timeline) |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | Helps write and review code that uses GSAP plugins, covering plugin registration, scrolling, Flip, Draggable, SVG, text and easing plugins. | 19.9k | 102k | 45 | [View](https://ai-design-skills.linklyai.page/animation/gsap-plugins) |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | Applies motion design principles to create emotionally-driven, technically sound animations and transitions. | 4.5k | 36.1k | 35 | [View](https://ai-design-skills.linklyai.page/animation/motion-design) |
| [interaction-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/interaction-design) | Designs and implements microinteractions, motion, transitions, and feedback patterns that make UI actions clearer and more responsive. | 43.6k | 18.5k | 31 | [View](https://ai-design-skills.linklyai.page/animation/interaction-design) |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | Builds React Native and Expo animations that run on the UI thread, covering gestures, sheets, screen transitions and haptics. | 4.4k | 26.3k | 31 | [View](https://ai-design-skills.linklyai.page/animation/expo-animation) |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Production-ready CSS transitions for web apps. | 6.9k |  | 16 | [View](https://ai-design-skills.linklyai.page/animation/transitions) |
| [design-motion-principles](https://github.com/kylezantos/design-motion-principles/tree/HEAD/skills/design-motion-principles) | Builds purposeful UI motion and audits existing animations for AI-slop patterns, weighted by Emil Kowalski, Jakub Krehel and Jhey Tompkins lenses. | 1.7k | 16.7k | 14 | [View](https://ai-design-skills.linklyai.page/animation/design-motion-principles) |
| [microinteractions](https://github.com/wondelai/skills/tree/HEAD/microinteractions) | Designs the small details of interactions like toggles, loading states and form validation, covering triggers, rules, feedback and loops. | 3.4k | 8.9k | 10 | [View](https://ai-design-skills.linklyai.page/animation/microinteractions) |

## Slides & Documents

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | Creates, reads and edits PowerPoint files, including layouts, templates and speaker notes. | 208k | 278k | 81 | [View](https://ai-design-skills.linklyai.page/slides/pptx) |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Creates and edits Feishu Slides decks, including adding, deleting, reading and partially replacing slide pages. | 18.4k | 461k | 58 | [View](https://ai-design-skills.linklyai.page/slides/lark-slides) |
| [ppt](https://clawhub.ai/zhj7860/ppt) | Turns a talk script into a minimalist, single-file vertical HTML presentation. |  | 10.8k (ClawHub) | 55 | [View](https://ai-design-skills.linklyai.page/slides/ppt) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Generates editable PPTX decks, reconstructs slide visuals, fills native templates, and enhances existing PPTX files through routed workflows. | 84.4k | 27.4k | 47 | [View](https://ai-design-skills.linklyai.page/slides/ppt-master) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Generates single-file HTML slide decks with horizontal swipe, WebGL backgrounds, presenter view and speaker notes, in magazine or Swiss styles. | 31.3k | 30.3k | 40 | [View](https://ai-design-skills.linklyai.page/slides/guizang-ppt-skill) |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | Helps create, inspect, and edit PowerPoint decks with reliable layouts, templates, placeholders, notes, charts, and visual QA. |  | 58.9k (ClawHub) | 39 | [View](https://ai-design-skills.linklyai.page/slides/powerpoint-pptx) |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | Create and present web-based slidedecks for developers using Slidev with Markdown, Vue components, code highlighting, animations, and interactive features. | 49.8k | 14.9k | 38 | [View](https://ai-design-skills.linklyai.page/slides/slidev) |
| [nature-paper2ppt](https://github.com/yuan1z0825/nature-skills/tree/HEAD/skills/nature-paper2ppt) | Creates or improves a Chinese academic PPTX from a scientific paper or reading notes, with source figures and speaker notes. | 57.1k | 19.2k | 35 | [View](https://ai-design-skills.linklyai.page/slides/nature-paper2ppt) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | AI-driven presentation workflow for generating editable PPTX decks and slides, reconstructing page visuals, creating reusable Brand/Style/Layout/Deck workspaces… | 84.4k |  | 30 | [View](https://ai-design-skills.linklyai.page/slides/ppt-master) |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | Authors static HTML presentations from 36 themes, layouts, and animations, with keyboard navigation and presenter mode. | 9.4k | 22.4k | 27 | [View](https://ai-design-skills.linklyai.page/slides/html-ppt) |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Apple Keynote-quality slides, one card per screen, with keyboard left/right navigation. | 112k | 3.2k | 23 | [View](https://ai-design-skills.linklyai.page/slides/ppt-keynote) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Generates single-file HTML slide decks with WebGL backgrounds and presenter view, in two styles: e-magazine/e-ink (serif, warm) and Swiss International (sans, grid). | 31.3k |  | 21 | [View](https://ai-design-skills.linklyai.page/slides/guizang-ppt-skill) |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | Builds reveal.js HTML presentations with fragment animations, speaker notes, code highlighting and themes. | 616 | 21.7k | 17 | [View](https://ai-design-skills.linklyai.page/slides/html-slides) |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Create stunning, animation-rich HTML presentations from scratch or by converting PowerPoint files. | 34.4k |  | 15 | [View](https://ai-design-skills.linklyai.page/slides/frontend-slides) |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | HTML PPT Studio — author professional static HTML presentations in many styles, layouts, and animations, all driven by templates. | 9.4k |  | 11 | [View](https://ai-design-skills.linklyai.page/slides/html-ppt) |
| [ppt-visual](https://github.com/claude-office-skills/skills/tree/HEAD/ppt-visual) | Designs slide layouts, visual concepts, color schemes and typography specs for clearer PowerPoint presentations. | 616 | 13.7k | 11 | [View](https://ai-design-skills.linklyai.page/slides/ppt-visual) |

## Diagrams

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | Creates validated diagrams, from architecture and sequence to ERD and timeline, as standalone HTML, and analyzes repository coupling. | 110k | 204k | 67 | [View](https://ai-design-skills.linklyai.page/diagrams/archify) |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections. | 58.6k | 83.6k | 60 | [View](https://ai-design-skills.linklyai.page/diagrams/json-canvas) |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data model, steps, timeline, git graph, swimlane, quadrant… | 81.9k | 45.3k | 54 | [View](https://ai-design-skills.linklyai.page/diagrams/diagram-design) |
| [anatomy](https://github.com/wheresryan22/anatomy) | Builds detailed, interactive isometric SVG figures of real machines that explain a technical idea through their working parts. | 31.4k | 46.4k | 46 | [View](https://ai-design-skills.linklyai.page/diagrams/anatomy) |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | Generates Excalidraw diagrams such as flowcharts, mind maps and architecture diagrams from plain-language descriptions as .excalidraw files. | 42.1k | 35.4k | 41 | [View](https://ai-design-skills.linklyai.page/diagrams/excalidraw-diagram-generator) |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | Generates and edits diagrams through the mcp-diagram-generator server. |  | 32.7k (ClawHub) | 35 | [View](https://ai-design-skills.linklyai.page/diagrams/diagram-generator) |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | Create and edit draw.io/diagrams.net diagrams as editable `.drawio` files. | 11.3k | 9.6k | 23 | [View](https://ai-design-skills.linklyai.page/diagrams/drawio-skill) |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | Generates a static, offline D3 walkthrough of a pull request with four toggleable canvas views for reviewer orientation. | 779 | 29.3k | 20 | [View](https://ai-design-skills.linklyai.page/diagrams/pr-walkthrough) |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | Create precise SVG technical diagrams, export PNG or offline HTML, and animate supported semantic SVGs to GIF. | 12.2k |  | 19 | [View](https://ai-design-skills.linklyai.page/diagrams/fireworks-tech-graph) |
| [excalidraw-diagram](https://github.com/coleam00/excalidraw-diagram-skill) | Generates .excalidraw JSON diagrams that show relationships and flow visually, rather than just labeled boxes. | 5.4k | 9.4k | 10 | [View](https://ai-design-skills.linklyai.page/diagrams/excalidraw-diagram) |

## Images, Posters & Logos

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | Creates posters and visual art as PNG or PDF from a written design philosophy. | 208k | 153k | 69 | [View](https://ai-design-skills.linklyai.page/images/canvas-design) |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | Creates algorithmic art with p5.js, seeded randomness and interactive parameters. | 208k | 105k | 64 | [View](https://ai-design-skills.linklyai.page/images/algorithmic-art) |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Generate brand-quality product images through Higgsfield product-photoshoot prompt enhancement on GPT Image 2 / gpt_image_2. Needs an account with a hosted service. | 2.2k | 265k | 56 | [View](https://ai-design-skills.linklyai.page/images/higgsfield-product-photoshoot) |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Create high-click-through YouTube thumbnails and vertical video covers through the Higgsfield CLI. Needs an account with a hosted service. | 2.2k | 170k | 55 | [View](https://ai-design-skills.linklyai.page/images/higgsfield-youtube-thumbnail) |
| [banner-design](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/banner-design) | Designs banners for social media, ads, website heroes, and print, with several art direction options and supplied or generated visuals. | 163k | 67.7k | 55 | [View](https://ai-design-skills.linklyai.page/images/banner-design) |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | Generates images through multiple AI providers, with reference images, aspect ratios, and batch runs from saved prompt files. Needs an account with a hosted service. | 28.4k | 35.2k | 41 | [View](https://ai-design-skills.linklyai.page/images/baoyu-image-gen) |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | Generate professional infographics with 21 layout types and 22 visual styles. | 28.4k | 34.6k | 41 | [View](https://ai-design-skills.linklyai.page/images/baoyu-infographic) |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | Generates article cover images with 5 dimensions (type, palette, rendering, text, mood) combining 11 color palettes and 7 rendering styles. | 28.4k | 33.5k | 40 | [View](https://ai-design-skills.linklyai.page/images/baoyu-cover-image) |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | Analyzes article structure, identifies positions requiring visual aids, generates illustrations with Type × Style × Palette three-dimension approach. | 28.4k | 33.3k | 40 | [View](https://ai-design-skills.linklyai.page/images/baoyu-article-illustrator) |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | Builds novel cover prompts and generates cover images with the title and pen name, matched to genre and platform size. | 9.4k | 20.2k | 32 | [View](https://ai-design-skills.linklyai.page/images/story-cover) |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | Vertical poster or Moments-style share image with strong visual impact. | 112k | 3.3k | 23 | [View](https://ai-design-skills.linklyai.page/images/poster-hero) |
| [image-generation](https://clawhub.ai/ivangdavila/skills/image-generation) | Improves AI image generation and editing by choosing suitable models, writing stronger prompts, and controlling style. |  | 13.7k (ClawHub) | 19 | [View](https://ai-design-skills.linklyai.page/images/image-generation) |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | Professional logo and brand-mark design, from brief to production files. | 9.3k |  | 13 | [View](https://ai-design-skills.linklyai.page/images/logo-design-skill) |

## Video

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | Makes, edits and renders videos written as HTML: launch films, explainers, captions, charts and title cards. | 102k | 1.9M | 96 | [View](https://ai-design-skills.linklyai.page/video/hyperframes) |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | Builds a HyperFrames slideshow to present live, with fragment reveals, hotspots and presenter mode. | 102k | 661k | 90 | [View](https://ai-design-skills.linklyai.page/video/slideshow) |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | Makes a new video in a proven HyperFrames style, such as collage, finance or science explainers. Needs an account with a hosted service. | 102k | 427k | 89 | [View](https://ai-design-skills.linklyai.page/video/style-sampling) |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Brings Figma assets, brand tokens and storyboard frames into a HyperFrames video. Needs an account with a hosted service. | 102k | 568k | 88 | [View](https://ai-design-skills.linklyai.page/video/figma) |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | Entry point to the Remotion skills for building videos in React. | 9.3k | 1.1M | 81 | [View](https://ai-design-skills.linklyai.page/video/remotion-best-practices) |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Exports a Remotion video, still image or editable timeline. Needs an account with a hosted service. | 9.3k | 579k | 78 | [View](https://ai-design-skills.linklyai.page/video/remotion-render) |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Transcribes, displays and animates captions in Remotion videos. | 9.3k | 575k | 78 | [View](https://ai-design-skills.linklyai.page/video/remotion-captions) |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | Starts a new Remotion video project. | 9.3k | 575k | 77 | [View](https://ai-design-skills.linklyai.page/video/remotion-create) |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Generate walkthrough videos from Stitch projects using Remotion with smooth transitions, zooming, and text overlays. | 18k | 47.9k | 49 | [View](https://ai-design-skills.linklyai.page/video/remotion) |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | Helps produce marketing videos using AI generation models, AI avatars, and programmatic frameworks such as Remotion and Hyperframes. |  | 109k (ClawHub) | 45 | [View](https://ai-design-skills.linklyai.page/video/video) |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Provides rules for building videos programmatically with Remotion and React, covering animation, rendering, captions, charts and media. |  | 24k (ClawHub) | 26 | [View](https://ai-design-skills.linklyai.page/video/remotion-video-toolkit) |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | Creates and edits videos with OpenMotion, and builds playable browser games with OpenGame. Needs an account with a hosted service. | 19.8k |  | 22 | [View](https://ai-design-skills.linklyai.page/video/openmotion) |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Art-direction-driven short animations and explainer films: 36 tested styles, 16 transferable recipes, local rendering. | 8.7k |  | 16 | [View](https://ai-design-skills.linklyai.page/video/huashu-art-motion) |

## Apple-Style & Mobile UI

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | Apple's approach to interface design and fluid, physical motion, translated for the web. | 65.2k | 378k | 81 | [View](https://ai-design-skills.linklyai.page/apple/apple-design) |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Guides building native iOS interfaces in SwiftUI that follow Apple's Human Interface Guidelines. | 43.6k | 26.2k | 34 | [View](https://ai-design-skills.linklyai.page/apple/mobile-ios-design) |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | Guides writing, reviewing, and refactoring SwiftUI code for iOS and macOS covering state, layout, performance, animation, and API migration. | 4k | 38.4k | 33 | [View](https://ai-design-skills.linklyai.page/apple/swiftui-expert-skill) |
| [mobile-app-ui-design](https://github.com/ceorkm/mobile-app-ui-design) | Guides the design of polished mobile app screens, flows, and components using proven UI/UX principles for typography, spacing, and color. | 706 | 15.5k | 19 | [View](https://ai-design-skills.linklyai.page/apple/mobile-app-ui-design) |
| [ios-hig-design](https://github.com/wondelai/skills/tree/HEAD/ios-hig-design) | Makes iOS interfaces feel native and accessible by applying Apple Human Interface Guidelines to layout, navigation, typography, color and controls. | 3.4k | 10.6k | 12 | [View](https://ai-design-skills.linklyai.page/apple/ios-hig-design) |
| [appllama-app-design-skill](https://github.com/appllama/appllama-skills/tree/HEAD/skills/appllama-app-design-skill) | Guides the building of native-feeling Expo and React Native app screens through platform conventions, navigation rules, and motion discipline. | 6.1k | 7.9k | 11 | [View](https://ai-design-skills.linklyai.page/apple/appllama-app-design-skill) |

## Charts & Data Visualization

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [data-visualization](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/data-visualization) | Guides chart selection, Python plotting code, and design and accessibility practices for clearer data visualizations. | 38k | 16.7k | 29 | [View](https://ai-design-skills.linklyai.page/dataviz/data-visualization) |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | NYT-newsroom typography, staggered reveal animation, and editorial-grade charts (line, bar, or range band). | 112k | 3k | 22 | [View](https://ai-design-skills.linklyai.page/dataviz/frame-data-chart-nyt) |
| [build-dashboard](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/build-dashboard) | Builds a self-contained interactive HTML dashboard with charts, filters, and sortable tables that opens in any browser. | 38k | 10.4k | 22 | [View](https://ai-design-skills.linklyai.page/dataviz/build-dashboard) |

## 3D

| Skill | What it does | Stars | Installs | Popularity | Preview |
| --- | --- | ---: | ---: | ---: | --- |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Sets up Godot 4.7 3D scenes with cameras, lights, environment, materials and GridMap, checked headlessly for dark or missing meshes. | 15.1k | 22.5k | 37 | [View](https://ai-design-skills.linklyai.page/3d/godot-3d-essentials) |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | Designs and edits 3D CAD - parametric parts, assemblies, mechanisms and 2D cut profiles, written as build123d Python and shown live in the text-to-cad viewer. | 28.7k | 16.5k | 36 | [View](https://ai-design-skills.linklyai.page/3d/cad) |
| [threejs-gltf-loading](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-gltf-loading) | Loads glTF and GLB models into three.js with DRACO, Meshopt and KTX2 decoders, and plays their animation clips. | 15.1k | 20.7k | 36 | [View](https://ai-design-skills.linklyai.page/3d/threejs-gltf-loading) |
| [threejs-scene-setup](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-scene-setup) | Sets up a plain three.js r187 scene (import map, camera, renderer, render loop, resize, OrbitControls) and fixes black canvases. | 15.1k | 20.6k | 36 | [View](https://ai-design-skills.linklyai.page/3d/threejs-scene-setup) |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | Adds keyframe, skeletal and morph-target animation, procedural motion and clip blending to three.js scenes on WebGL or WebGPU. | 5.2k | 44.3k | 35 | [View](https://ai-design-skills.linklyai.page/3d/threejs-animation) |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Sets up Three.js scenes on WebGL or WebGPU, covering fog, cameras, tone mapping, the animation loop, object hierarchies and transforms. | 5.2k | 40.9k | 35 | [View](https://ai-design-skills.linklyai.page/3d/threejs-fundamentals) |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | Writes custom GLSL vertex and fragment shaders for three.js, covering uniforms, varyings, instancing and TSL node materials on WebGPU. | 5.2k | 38.2k | 34 | [View](https://ai-design-skills.linklyai.page/3d/threejs-shaders) |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | Helps choose and configure three.js materials, from unlit and PBR to toon, point and line, with WebGPU node-material and TSL equivalents. | 5.2k | 37.5k | 33 | [View](https://ai-design-skills.linklyai.page/3d/threejs-materials) |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | Lights and shades three.js r187 scenes with standard, physical and unlit materials, shadows, HDR environment lighting and tone mapping. | 15.1k | 20.6k | 31 | [View](https://ai-design-skills.linklyai.page/3d/threejs-materials-lighting) |
| [img2threejs](https://github.com/img2threejs/img2threejs) | Turn reference images into textured GLBs with a generator, Blender cleanup and host-model likeness review. | 23.2k | 4k | 26 | [View](https://ai-design-skills.linklyai.page/3d/img2threejs) |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | Core Blender modeling specialist for Edit Mode, modifiers, collections, precision modeling, and scene organization. | 7.5k |  | 9 | [View](https://ai-design-skills.linklyai.page/3d/blender) |

<sub>Star and install counts are refreshed every week. Last update: 2026-12-14.</sub>
<!-- LIST:END -->

## How this list is maintained

Every week we search skills.sh and ClawHub for design skills, read the `SKILL.md` of each new one, and check whether its main job is making or improving something people look at: UI, slides, diagrams, charts, images, logos, animation, video, 3D, or design systems. Tool and library skills count when what they produce is the visual itself. We leave out skills that only manipulate an office app's documents through its API with no guidance on how they look, and copies of a skill republished under other accounts. Skills that need an account with a hosted service are listed with a note. We also review new entries by hand, and take out or add skills where the rules get it wrong.

A skill also needs real use. For a GitHub skill, that means at least 500 stars on its repository and 2,000 installs on skills.sh. For a skill only on ClawHub, it means at least 10,000 downloads. We list at most 4 skills from one repository and add a few dozen new skills each week.

Star counts belong to the repository. Install counts come from each registry, and we never add them up across registries. Skills inside each section are ordered by popularity, explained below. We refresh the numbers every week. [data/skills.json](data/skills.json) holds every field for the listed skills, and [data/candidates.json](data/candidates.json) lists the skills we checked but did not include, with the reason.

## How popularity is calculated

Popularity is a score from 0 to 100. It sets the order of skills inside each section. For each skill, we take four numbers, turn each into its percentile rank among the skills in the same section, and add them up with these weights:

```text
popularity = 100 × (0.45 × installs + 0.20 × installs last week + 0.25 × stars + 0.10 × freshness)
```

- Installs: the skill's install or download count on skills.sh, ClawHub, or SkillHub. When a skill is on more than one registry, the highest rank is used; counts from different registries are never added together.
- Installs last week: new installs on skills.sh over the past week.
- Stars: GitHub stars of the repository the skill lives in.
- Freshness: 1 if the skill changed in the last 30 days, 0.6 within 90 days, 0.3 within 180 days, and 0 otherwise.

Each part is a rank within its own section, so compare popularity only between skills in the same section.

## Contributing

To suggest a new skill, please open an issue with a link to it. We go through the issues, review the skills people suggest, and add the ones that fit. Please don't open a pull request to add a skill.

Pull requests that fix a description or other details of a listed skill are welcome. The tables are built from [data/skills.json](data/skills.json), so make the change there rather than in the tables. Descriptions are written in English and translated into the other languages. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work. Each listed skill keeps its own license.

---

Maintained by the team behind [Linkly Pages](https://pages.linkly.ai), which publishes what an agent makes as a web page with a link to share.
