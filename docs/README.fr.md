# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Des skills d'agent qui donnent aux pages web, présentations, diagrammes, images et vidéos créés par Claude Code, Codex, Cursor et d'autres agents IA un vrai design, pas un rendu générique.

[English](../README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | **Français** | [Русский](README.ru.md)

Les agents IA écrivent du code frontend qui fonctionne, mais livrés à eux-mêmes ils produisent toujours le même rendu : la police Inter, un dégradé violet, un titre centré et trois cartes alignées. Une skill de design est un fichier `SKILL.md` (souvent accompagné de scripts et de références) qui donne à l'agent du goût, des règles et un moyen de vérifier son propre travail. Cette liste rassemble les skills de design réellement installées, classées selon ce qu'elles vous aident à créer.

## Installer une skill

La plupart des skills s'installent avec la [CLI skills](https://github.com/vercel-labs/skills), open source, compatible avec Claude Code, Codex, Cursor, OpenCode et d'autres agents :

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

Vous pouvez aussi copier le dossier de la skill dans `~/.claude/skills/` (Claude Code) ou dans le dossier de skills de votre agent.

<!-- LIST:START -->
## Sommaire

- [Sites web et interfaces frontend](#sites-web-et-interfaces-frontend)
- [Revue et finition du design](#revue-et-finition-du-design)
- [Systèmes de design et marque](#systèmes-de-design-et-marque)
- [Animation et motion design](#animation-et-motion-design)
- [Présentations et documents](#présentations-et-documents)
- [Diagrammes](#diagrammes)
- [Images, affiches et logos](#images-affiches-et-logos)
- [Vidéo](#vidéo)
- [Style Apple et interfaces mobiles](#style-apple-et-interfaces-mobiles)
- [Graphiques et visualisation de données](#graphiques-et-visualisation-de-données)
- [3D et modélisation](#3d-et-modélisation)

## Sites web et interfaces frontend

- [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) - Anthropic's skill for distinctive, intentional visual design when building or reshaping a UI. 207k étoiles, 1.2M installations.
- [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) - Searchable library of UI styles, color palettes, font pairings and UX rules for web and mobile. 162k étoiles, 499k installations.
- [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) - Gives coding agents art direction, reference images and a browser check so websites stop looking AI-generated. 128k étoiles, 881k installations.
- [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) - Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great. 64.4k étoiles, 521k installations.
- [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) - Designs, critiques, audits and polishes frontends, with 20+ commands and checks for AI design tells. 125k étoiles, 471k installations.
- [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) - Manages shadcn components and projects — adding, searching, fixing, debugging, styling, and composing UI, including chat interfaces. 130k étoiles, 272k installations.
- [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) - Builds production-quality, accessible, responsive user-facing UIs. 124k étoiles, 95.9k installations.
- [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) - Builds multi-component HTML artifacts with React, Tailwind and shadcn/ui. 207k étoiles, 129k installations.
- [higgsfield-websites](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-websites) - Build, edit, and deploy full-stack websites, apps and games via the Higgsfield CLI (`higgsfield website …`). 2.2k étoiles, 203k installations.
- [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) - Builds and improves UI with your project's code and assets, using Uizze references. 369 étoiles, 409k installations.
- [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) - Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based visual… 162k étoiles.
- [huashu-design](https://github.com/alchaincyf/huashu-design) - HTML-based high-fidelity prototypes, slides, animations and visualizations with expert review; always offers three design directions first. 32.1k étoiles, 46.7k installations.
- [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) - Design shotgun: generate AI design variants, open a comparison board, get feedback, iterate. 143k étoiles.
- [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) - Teaches agents to iteratively build websites using Stitch with an autonomous baton-passing loop pattern. 17.7k étoiles, 55.5k installations.
- [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) - Expert guidance for integrating and building applications with shadcn/ui components, including component discovery, installation, customization, and best practices. 17.7k étoiles, 52.6k installations.
- [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) - Recreate an image, screenshot, or mockup as a 1:1 UI implementation. 369 étoiles, 153k installations.
- [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) - Brand-first landing page designer — runs a brand-identity interview (colors, typography, shape language), then generates and iterates on a polished landing page via… 43.4k étoiles, 38.1k installations.
- [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) - OpenAI's frontend skill, mirrored in Open Design: strong landing pages and app UIs with restrained composition. 112k étoiles.
- [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) - Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. 13.9k étoiles.
- [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) - Generates a website design as an image first, then builds it in code. 10k étoiles.
- [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) - Complete system for building high converting landing pages: intake questions, page structure, layout selection, conversion copywriting, SEO, plus strict visual rules… 17.5k étoiles.
- [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) - Writes design-first, spec-driven prompts for UI generation. 10k étoiles.
- [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) - OpenAI's skill for new frontend apps, dashboards, games and visually driven UI built from scratch. 8.6k étoiles.

## Revue et finition du design

- [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) - Vercel's skill that reviews UI code against its Web Interface Guidelines, accessibility included. 35.8k étoiles, 959k installations.
- [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) - Designer's eye QA: finds and fixes visual, spacing, hierarchy issues; --build checks UI while you build it. 143k étoiles.
- [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) - Design engineering principles for making interfaces feel polished. 4.6k étoiles, 80.2k installations.
- [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) - Keeps color, layout, components and motion away from the usual AI-generated look. 11.2k étoiles.

## Systèmes de design et marque

- [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) - Applies a brand's colors and typography to any artifact; ships with Anthropic's own brand as the example. 207k étoiles, 129k installations.
- [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) - Styles slides, docs, reports and landing pages with ready-made or custom themes. 207k étoiles, 113k installations.
- [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) - Create and extend complete visual brand systems through the Higgsfield CLI and bundled deterministic local tooling: palettes, SVG logo marks, typography, mockups… 2.2k étoiles, 170k installations.
- [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) - Build scalable design systems with Tailwind CSS v4, design tokens, component libraries, and responsive patterns. 43.4k étoiles, 74.6k installations.
- [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) - Analyze Stitch projects and synthesize a semantic design system into DESIGN.md files. 17.7k étoiles, 65.8k installations.
- [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) - Three-layer design tokens, component specs and slide generation, from the UI UX Pro Max project. 162k étoiles.
- [brand](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/brand) - Brand voice, visual identity and consistency checks, from the UI UX Pro Max project. 162k étoiles.
- [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) - DESIGN.md files extracted from well-known brands' websites; drop one into a project to borrow its look. 139k étoiles.
- [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) - Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and measuring contrast. 13.9k étoiles.
- [design.md](https://github.com/google-labs-code/design.md) - Google's open format for describing a visual identity to coding agents, with a linter and token export. 29.9k étoiles.

## Animation et motion design

- [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) - Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. 64.4k étoiles, 370k installations.
- [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) - Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other agents… 64.4k étoiles, 332k installations.
- [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) - Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, which tool, which… 64.4k étoiles, 285k installations.
- [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) - Creates animated GIFs sized and validated for Slack. 207k étoiles, 88.1k installations.
- [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) - Official GSAP skill for the core API — gsap.to(), from(), fromTo(), easing, duration, stagger, defaults, gsap.matchMedia() (responsive, prefers-reduced-motion). 19.8k étoiles, 110k installations.
- [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) - Official GSAP skill for ScrollTrigger — scroll-linked animations, pinning, scrub, triggers. 19.8k étoiles, 105k installations.
- [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) - Official GSAP skill for timelines — gsap.timeline(), position parameter, nesting, playback. 19.8k étoiles, 102k installations.
- [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) - Production-ready CSS transitions for web apps. 6.8k étoiles.
- [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) - Applies motion design principles to create emotionally-driven, technically sound animations and transitions. 4.4k étoiles.

## Présentations et documents

- [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) - Creates, reads and edits PowerPoint files, including layouts, templates and speaker notes. 207k étoiles, 274k installations.
- [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) - AI-driven presentation workflow for generating editable PPTX decks and slides, reconstructing page visuals, creating reusable Brand/Style/Layout/Deck workspaces… 83.7k étoiles.
- [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) - Generates single-file HTML slide decks with WebGL backgrounds and presenter view, in two styles: e-magazine/e-ink (serif, warm) and Swiss International (sans, grid). 31.2k étoiles.
- [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) - HTML PPT Studio — author professional static HTML presentations in many styles, layouts, and animations, all driven by templates. 9.4k étoiles.
- [ppt](https://clawhub.ai/zhj7860/ppt) - Turns a talk script into a minimalist, single-file vertical HTML presentation. 6.4k installations sur SkillHub.
- [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) - Create and present web-based slidedecks for developers using Slidev with Markdown, Vue components, code highlighting, animations, and interactive features. 49.8k étoiles.
- [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) - Apple Keynote-quality slides, one card per screen, with keyboard left/right navigation. 112k étoiles.
- [frontend-slides](https://github.com/zarazhangrui/frontend-slides) - Create stunning, animation-rich HTML presentations from scratch or by converting PowerPoint files. 34.3k étoiles.

## Diagrammes

- [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) - Generates and edits diagrams through the mcp-diagram-generator server. 32.6k téléchargements sur ClawHub.
- [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) - Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections. 57.8k étoiles, 82.6k installations.
- [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) - Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data model, steps, timeline, git graph, swimlane, quadrant… 81.3k étoiles.
- [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) - Create precise SVG technical diagrams, export PNG or offline HTML, and animate supported semantic SVGs to GIF. 12.2k étoiles.
- [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) - Create and edit draw.io/diagrams.net diagrams as editable `.drawio` files. 11.2k étoiles.

## Images, affiches et logos

- [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) - Creates posters and visual art as PNG or PDF from a written design philosophy. 207k étoiles, 150k installations.
- [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) - Generate brand-quality product images through Higgsfield product-photoshoot prompt enhancement on GPT Image 2 / gpt_image_2. 2.2k étoiles, 265k installations.
- [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) - Create high-click-through YouTube thumbnails and vertical video covers through the Higgsfield CLI. 2.2k étoiles, 170k installations.
- [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) - Creates algorithmic art with p5.js, seeded randomness and interactive parameters. 207k étoiles, 105k installations.
- [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) - Generates article cover images with 5 dimensions (type, palette, rendering, text, mood) combining 11 color palettes and 7 rendering styles. 28.3k étoiles.
- [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) - Generate professional infographics with 21 layout types and 22 visual styles. 28.3k étoiles.
- [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) - Analyzes article structure, identifies positions requiring visual aids, generates illustrations with Type × Style × Palette three-dimension approach. 28.3k étoiles.
- [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) - Vertical poster or Moments-style share image with strong visual impact. 112k étoiles.
- [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) - Professional logo and brand-mark design, from brief to production files. 9k étoiles.

## Vidéo

- [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) - Makes, edits and renders videos written as HTML: launch films, explainers, captions, charts and title cards. 98.2k étoiles, 1.8M installations.
- [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) - Builds a HyperFrames slideshow to present live, with fragment reveals, hotspots and presenter mode. 98.2k étoiles, 640k installations.
- [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) - Brings Figma assets, brand tokens and storyboard frames into a HyperFrames video. 98.2k étoiles, 550k installations.
- [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) - Entry point to the Remotion skills for building videos in React. 9.1k étoiles, 1M installations.
- [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) - Makes a new video in a proven HyperFrames style, such as collage, finance or science explainers. 98.2k étoiles, 375k installations.
- [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) - Exports a Remotion video, still image or editable timeline. 9.1k étoiles, 543k installations.
- [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) - Starts a new Remotion video project. 9.1k étoiles, 540k installations.
- [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) - Transcribes, displays and animates captions in Remotion videos. 9.1k étoiles, 539k installations.
- [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) - Generate walkthrough videos from Stitch projects using Remotion with smooth transitions, zooming, and text overlays. 17.7k étoiles, 38.9k installations.
- [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) - Creates and edits videos with OpenMotion, and builds playable browser games with OpenGame. 19.5k étoiles.
- [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) - Art-direction-driven short animations and explainer films: 36 tested styles, 16 transferable recipes, local rendering. 8.5k étoiles.

## Style Apple et interfaces mobiles

- [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) - Apple's approach to interface design and fluid, physical motion, translated for the web. 64.4k étoiles, 366k installations.

## Graphiques et visualisation de données

- [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) - NYT-newsroom typography, staggered reveal animation, and editorial-grade charts (line, bar, or range band). 112k étoiles.

## 3D et modélisation

- [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) - Designs and edits 3D CAD - parametric parts, assemblies, mechanisms and 2D cut profiles, written as build123d Python and shown live in the text-to-cad viewer. 28.4k étoiles.
- [img2threejs](https://github.com/img2threejs/img2threejs) - Turn reference images into textured GLBs with a generator, Blender cleanup and host-model likeness review. 23k étoiles.
- [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) - Core Blender modeling specialist for Edit Mode, modifiers, collections, precision modeling, and scene organization. 6.6k étoiles.

<sub>Les étoiles et les installations sont mises à jour chaque semaine. Dernière mise à jour : 2026-12-10.</sub>
<!-- LIST:END -->

## Comment cette liste est tenue à jour

- Une skill est retenue si elle sert surtout à améliorer le rendu visuel et qu'elle est réellement utilisée : installations sur [skills.sh](https://skills.sh), [ClawHub](https://clawhub.ai) ou [SkillHub](https://skillhub.cn), étoiles GitHub et mises à jour récentes.
- Les étoiles sont celles du dépôt qui contient la skill. Les installations proviennent de chaque plateforme et ne sont jamais additionnées entre plateformes.
- Dans chaque section, l'ordre combine installations, installations récentes, étoiles et fraîcheur. Les chiffres sont mis à jour chaque semaine ; [data/skills.json](../data/skills.json) contient tous les champs.

## Contribuer

Les suggestions sont les bienvenues. Lisez d'abord le [guide de contribution](../CONTRIBUTING.md).

## Licence

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

Dans la mesure permise par la loi, les contributeurs renoncent à tous leurs droits d'auteur et droits voisins sur cette œuvre. Chaque skill listée conserve sa propre licence.

---

Maintenue par l'équipe de [Linkly Pages](https://pages.linkly.ai), qui transforme ce que conçoit votre agent en une page web à partager.
