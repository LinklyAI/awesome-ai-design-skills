# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 为 Claude Code、Codex 或 Cursor 挑选设计技能。安装前，先看看它能做出什么。

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](../data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](../data/skills.json) [![Updates weekly](https://img.shields.io/badge/updates-weekly-4c6ef5)](#维护方式) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](../LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](../CONTRIBUTING.md)

[English](../README.md) | **简体中文** | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md) | [Русский](README.ru.md)

<a href="https://ai-design-skills.linklyai.page/zh-cn"><img src="../assets/hero.webp" alt="八个设计技能的在线演示：3D 材质、网站、幻灯片、iOS 界面、结构图、动效、图表和海报" width="100%"></a>

给[落地页](https://ai-design-skills.linklyai.page/zh-cn/frontend/frontend-design)换一种风格，翻看一套[幻灯片](https://ai-design-skills.linklyai.page/zh-cn/slides/frontend-slides)，或给 [3D 模型](https://ai-design-skills.linklyai.page/zh-cn/3d/threejs-materials)换种材质。每个演示都附有示例提示词和安装命令。

数万个技能，怎么挑？我们结合自动筛选和人工评审，为每个类别精选几款值得一试的技能。清单涵盖网站、幻灯片、图表、视频和 3D 等 11 类设计工作，每周更新。

**[查看交互演示](https://ai-design-skills.linklyai.page/zh-cn)**

## 如何安装技能

大多数技能可以通过 [skills CLI](https://github.com/vercel-labs/skills) 安装，支持 Claude Code、Codex、Cursor、OpenCode 等智能体：

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

也可以将技能文件夹直接复制到 Claude Code 的 `~/.claude/skills/` 目录，或复制到所用智能体对应的技能目录中。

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

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | 为编程代理提供艺术指导、参考图片和浏览器检查，使网站不再显得像是由AI生成的。 | 134k | 881k | 96 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/taste-skill) |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | 可搜索的库，收录适用于网页和移动端的界面风格、配色方案、字体搭配和用户体验规则。 | 174k | 537k | 93 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/ui-ux-pro-max) |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | 设计、评审、审计并打磨前端界面，提供20多个命令和检查，用于识别AI设计痕迹。 | 132k | 515k | 92 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/impeccable) |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | Anthropic 推出的技能，用于在构建或重塑 UI 时进行有辨识度、有明确意图的视觉设计。 | 213k | 1.3M | 92 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/frontend-design) |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | 管理 shadcn 组件和项目，涵盖添加、搜索、修复、调试、样式设置以及 UI 组合，包括聊天界面。 | 132k | 474k | 91 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/shadcn) |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | Emil Kowalski的设计工程理念，涵盖UI打磨、组件设计、动画决策，以及让软件体验出色的那些不易察觉的细节。 | 68.8k | 566k | 91 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/emil-design-eng) |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | 构建生产级、无障碍且响应式的面向用户 UI。 | 127k | 95.9k | 83 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/frontend-ui-engineering) |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | 使用 React、Tailwind 和 shadcn/ui 构建由多个组件组成的 HTML 产物。 | 213k | 136k | 76 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/web-artifacts-builder) |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | 以品牌为先的落地页设计师——通过品牌识别访谈（颜色、字体、形状语言）确定风格，然后生成并迭代一个精致的落地页，通过……。 | 44.2k | 40.7k | 69 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/brand-landingpage) |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | 为集成和构建使用 shadcn/ui 组件的应用程序提供专业指导，涵盖组件发现、安装、定制以及最佳实践。 | 19.1k | 62.6k | 68 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/shadcn-ui) |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | 教导智能体借助 Stitch，以自主接力式循环模式迭代构建网站。需要第三方服务的账号。 | 19.1k | 65.2k | 68 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/stitch-loop) |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | 基于 HTML 的高保真原型、幻灯片、动画与可视化，附带专家评审；始终先提供三种设计方向。 | 32.9k | 58.2k | 68 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/huashu-design) |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | 借助 Uizze 参考资料，利用项目现有的代码和素材构建并改进用户界面。 | 441 | 451k | 66 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/uizze-ui) |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | 打磨界面表面与图标，使用精确的圆角半径、光学对齐、阴影和图标状态数值。 | 14.7k | 65.3k | 66 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/better-ui) |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | 设定并审查文本的渲染方式，涵盖字号层级、间距、字体特性、换行、截断与标点。 | 14.7k | 60.6k | 66 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/better-typography) |
| [antislop](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop) | 规则引导 AI 编码代理远离千篇一律的界面、网页、文案和代码注释，要求每个视觉选择都有明确目的。 | 12k | 17.8k | 54 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/antislop) |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | 将图片、截图或设计稿还原为 1:1 的 UI 实现。 | 441 | 153k | 50 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/image-to-ui) |
| [antislop-layoutmobile](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-layoutmobile) | 使布局在从手机到桌面的各种屏幕宽度下正确重排，涵盖断点、网格、溢出和点击目标。 | 12k | 13.8k | 50 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/antislop-layoutmobile) |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | 为营销页面和功能卡片构建看起来像真实产品的仿制界面，可作为静态插图或带光标的动态演示，使用 React 和 CSS 实现。 | 4.8k | 32.5k | 49 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/stageshow) |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | 提升仪表盘、管理后台和设置页等产品界面的视觉层级、设计令牌、状态处理与设计系统一致性。 | 6.3k | 40k | 49 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/interface-design) |
| [gemini-frontend-design](https://github.com/google-gemini/demolab/tree/HEAD/skills/gemini-frontend-design) | 指导根据需求设计和构建精致的网站与 Web 应用，涵盖布局、配色、字体排版、定制图像和动效。 | 11.4k | 13.3k | 48 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/gemini-frontend-design) |
| [refactoring-ui](https://github.com/wondelai/skills/tree/HEAD/refactoring-ui) | 审查并修复网页界面的视觉层级、间距、颜色和层次感，采用受限的设计刻度并先做灰度设计。 | 4.3k | 14k | 45 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/refactoring-ui) |
| [web-typography](https://github.com/wondelai/skills/tree/HEAD/web-typography) | 帮助为网页选择、搭配并实现字体，提升内容可读性，涵盖行长、行高、层级与字体加载。 | 4.3k | 12.4k | 42 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/web-typography) |
| [web-design-engineer](https://github.com/conardli/garden-skills/tree/HEAD/skills/web-design-engineer) | 使用 HTML、CSS、JavaScript 和 React 构建并重新设计基于浏览器的视觉作品，如页面、仪表盘、幻灯片和图表。 | 17.2k | 11.7k | 39 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/web-design-engineer) |
| [penpot-uiux-design](https://github.com/github/awesome-copilot/tree/HEAD/skills/penpot-uiux-design) | 通过 MCP 工具在 Penpot 中创建 UI/UX 设计的指南，涵盖组件、设计令牌、无障碍检查和平台规范。 | 42.5k | 13.1k | 37 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/penpot-uiux-design) |
| [threejs-game-ui-designer](https://github.com/majidmanzarpour/threejs-game-skills/tree/HEAD/skills/threejs-game-ui-designer) | 为 Three.js 游戏设计 HUD、菜单、覆盖层、触控控件和响应式布局，并与游戏状态保持同步。 | 4.1k | 7.6k | 35 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/threejs-game-ui-designer) |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | 创建美观且无障碍的用户界面，使用基于 Radix UI + Tailwind 构建的 shadcn/ui 组件、Tailwind CSS 实用优先样式以及基于 canvas 的视觉… | 174k |  | 34 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/ui-styling) |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | 生成AI设计变体，打开对比看板，收集反馈并持续迭代。 | 146k |  | 33 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/design-shotgun) |
| [figma-generate-design](https://github.com/figma/mcp-server-guide/tree/HEAD/skills/figma-generate-design) | 基于设计系统的组件、变量和样式，构建或更新 Figma 页面与组合视图，而非使用硬编码值。 | 2.7k | 7.6k | 30 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/figma-generate-design) |
| [extract-taste](https://github.com/ibelick/skills/tree/HEAD/skills/extract-taste) | 将任意视觉参考（网站、图片、视频或应用）转换为一张用真实代码呈现其风格的画布，包括配色、字体、字号层级、标志性瞬间和关键元素。 | 3.9k | 4.9k | 29 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/extract-taste) |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | OpenAI 的前端技能，已镜像到 Open Design 中，可用克制的版面构图打造出色的落地页和应用界面。 | 114k | 3.6k | 28 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/frontend-skill) |
| [ui](https://github.com/tw93/waza/tree/HEAD/skills/ui) | 构建具有鲜明风格的生产级页面、组件与排版，并依据截图和渲染结果检查视觉修复。 | 7.8k | 5.3k | 27 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/ui) |
| [bencium-innovative-ux-designer](https://github.com/bencium/bencium-marketplace/tree/HEAD/bencium-innovative-ux-designer/skills/bencium-innovative-ux-designer) | 通过仅用字体排版的十个独立方向，为品牌、网页或产品设计打造原创视觉语言，最终方向由人来决定。 | 517 | 9.4k | 24 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/bencium-innovative-ux-designer) |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | 先生成网站设计图，再将其用代码实现。 | 14.4k |  | 22 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/image-to-code) |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | 用于构建高转化率落地页的完整体系，涵盖需求访谈问题、页面结构、版式选择、转化文案、SEO，以及严格的视觉规则。 | 18k |  | 20 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/landing-page-design) |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | 编写以设计为先、基于规格的 UI 生成提示词。 | 14.4k | 3.2k | 17 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/design-first-ui-prompting) |
| [design-systems-slds-apply](https://github.com/forcedotcom/sf-skills/tree/HEAD/skills/design-systems-slds-apply) | 指导智能体使用正确的蓝图、样式钩子、实用类和图标来构建符合 SLDS 规范的界面。 | 1.8k | 6.4k | 16 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/design-systems-slds-apply) |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | OpenAI 推出的技能，用于从零开始构建新的前端应用、仪表盘、游戏和以视觉为主的用户界面。 | 13.4k | 627 | 13 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/frontend-app-builder) |
| [bencium-controlled-ux-designer](https://github.com/bencium/bencium-marketplace/tree/HEAD/bencium-controlled-ux-designer/skills/bencium-controlled-ux-designer) | 帮助智能体构建无障碍且独特的界面，在修改颜色、字体或布局前先提出设计方案并征求确认。 | 517 | 5.5k | 9 | [查看](https://ai-design-skills.linklyai.page/zh-cn/frontend/bencium-controlled-ux-designer) |

## 设计评审与打磨

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | Vercel 推出的技能，依据其 Web 界面指南审查 UI 代码，并包括无障碍检查。 | 36.4k | 1M | 86 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/web-design-guidelines) |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | 审查屏幕、流程或界面的无障碍、布局、文案、排版、颜色、视觉打磨和动效，并输出一份按严重程度排序的报告。 | 14.7k | 52.2k | 68 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/better-interface) |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | 用于让界面看起来更精致的设计工程原则。 | 4.7k | 80.2k | 63 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/make-interfaces-feel-better) |
| [unslop](https://github.com/heydamir/unslop/tree/HEAD/skills/unslop) | 将看起来像 AI 生成的 vibecoded 界面改造成有自身风格的设计界面，分九个步骤修复间距、配色、图标、文案、字体、布局和视觉细节。 | 34.5k | 16.1k | 61 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/unslop) |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | 让配色、布局、组件和动效远离常见的 AI 生成风格。 | 12k | 16k | 52 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/antislop-ui) |
| [antislop-human](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-human) | 使界面可供视力、双手和使用环境各不相同的人使用，涵盖对比度、键盘操作、焦点、状态和交互提示。 | 12k | 14k | 50 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/antislop-human) |
| [web-design-reviewer](https://github.com/github/awesome-copilot/tree/HEAD/skills/web-design-reviewer) | 通过视觉检查本地或远程运行的网站，并在源代码中修复响应式、无障碍和布局等设计问题。 | 42.5k | 15.2k | 45 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/web-design-reviewer) |
| [design-critique](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/design/skills/design-critique) | 提供关于设计可用性、视觉层级、一致性和无障碍性的结构化反馈。 | 38.7k | 7.7k | 38 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/design-critique) |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | 设计师视角的质检：发现并修复视觉、间距和层级问题；--build 在你构建界面时同步检查。 | 146k |  | 33 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/design-review) |
| [agentation-self-driving](https://github.com/benjitaylor/agentation/tree/HEAD/skills/agentation-self-driving) | 自主为网页添加设计评审批注，通过 Agentation 工具栏在可见浏览器中完成。 | 5.8k | 7.4k | 23 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/agentation-self-driving) |
| [unslop-ui](https://github.com/felipebasurto/unslop-ui/tree/HEAD/skills/unslop-ui) | 移除网页、应用、仪表盘和图表中的 AI 生成痕迹，包括套话文案、装饰元素、视觉噪音以及布局和交互上的惯用做法。 | 1.4k | 4.5k | 15 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/unslop-ui) |
| [ui-audit](https://clawhub.ai/tommygeoco/skills/ui-audit) | 依据久经验证的 UX 原则评估界面的视觉层级、无障碍、认知负荷和导航，基于 Making UX Decisions 一书。 |  | 10.6k (ClawHub) | 13 | [查看](https://ai-design-skills.linklyai.page/zh-cn/review/ui-audit) |

## 设计系统与品牌

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | 三层设计令牌、组件规范与幻灯片生成，来自 UI UX Pro Max 项目。 | 174k | 81k | 76 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/design-system) |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | 将品牌的配色和字体应用于任何成果物；附带 Anthropic 自身的品牌作为示例。 | 213k | 134k | 75 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/brand-guidelines) |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | 为幻灯片、文档、报告和落地页套用现成或自定义的主题样式。 | 213k | 119k | 75 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/theme-factory) |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | 创建用户体验策略、品牌标识套件、视觉方向、网站设计和界面审计，并输出 DESIGN.md、EXPERIENCE.md 和 BRAND.md 约定文件。 | 57.4k | 40.6k | 73 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/bmad-agent-ux-designer) |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | 分析 Stitch 项目，并将其综合为语义化设计系统，输出到 DESIGN.md 文件中。 | 19.1k | 75.5k | 70 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/design-md) |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | 通过生成调色板、命名语义化令牌、在不同格式之间转换以及测量对比度来构建和检查配色系统。 | 14.7k | 55.6k | 69 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/better-colors) |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | 通过 Higgsfield CLI 和随附的确定性本地工具，创建并扩展完整的视觉品牌体系：调色板、SVG 标志图形、字体排印、样机… | 2.3k | 199k | 67 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/higgsfield-brandkit) |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | 使用 Tailwind CSS v4、设计令牌、组件库和响应式模式构建可扩展的设计系统。 | 44.2k | 81.4k | 65 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/tailwind-design-system) |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | 为 Expo 应用创建或扩展设计令牌和可复用组件，并审计硬编码的颜色、间距和字体是否偏离体系。 | 4.5k | 30.3k | 50 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/expo-design-system) |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 从知名品牌网站中提取的 DESIGN.md 文件；将其放入项目中即可借用该品牌的外观。 | 147k |  | 33 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/awesome-design-md) |
| [brand-intake](https://github.com/charlie947/motion-graphics-skills/tree/HEAD/skills/brand-intake) | 通过简短访谈和参考画面，生成 brand.md、MOTION.md 以及 CLAUDE.md 规则，使动效作品遵循你的品牌风格。 | 1.2k | 7k | 26 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/brand-intake) |
| [figma-generate-library](https://github.com/figma/mcp-server-guide/tree/HEAD/skills/figma-generate-library) | 从代码构建或更新 Figma 设计系统，涵盖变量、组件变体、浅色与深色主题以及设计令牌绑定。 | 2.7k | 5.5k | 25 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/figma-generate-library) |
| [figma-designer](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/figma-designer) | 通过绑定变量、文本样式、自动布局和组件，在基于 Tailwind 的固定设计令牌体系中构建 Figma 设计。 | 18k | 5.3k | 25 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/figma-designer) |
| [design.md](https://github.com/google-labs-code/design.md) | Google 推出的开放格式，用于向编码智能体描述视觉识别系统，并提供代码检查工具和令牌导出功能。 | 30.3k |  | 16 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/design-md-spec) |
| [design-tokens](https://github.com/julianoczkowski/designer-skills/tree/HEAD/design-tokens) | 生成一个设计令牌文件，包含语义化颜色、间距、字体、动效以及浅色和深色配色，输出为 CSS 变量或 Tailwind 配置。 | 630 | 6.7k | 14 | [查看](https://ai-design-skills.linklyai.page/zh-cn/design-system/design-tokens) |

## 动画与动效

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | 依据 Emil Kowalski 的设计工程理念所确立的较高工艺标准，审查动画与动效代码。 | 68.8k | 405k | 88 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/review-animations) |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | 以高级动效顾问的视角审查代码库中的动画与运动代码，然后为其他智能体生成按优先级排列的审计报告和可独立执行的实施方案。 | 68.8k | 367k | 88 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/improve-animations) |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | 从零开始构建动画，按决定动效是否自然的先后顺序做出决策，包括是否需要动画、动画的目的、选用哪种工具以及其他关键选择。 | 68.8k | 321k | 87 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/animate) |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | 创建符合 Slack 尺寸要求并通过校验的动画 GIF。 | 213k | 93k | 73 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/slack-gif-creator) |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | GSAP官方核心API技能，涵盖gsap.to()、from()、fromTo()、easing、duration、stagger、defaults以及gsap.matchMedia()（响应式与prefers-reduced-motion）。 | 20.6k | 128k | 69 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/gsap-core) |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | GSAP 官方 ScrollTrigger 技能，涵盖滚动联动动画、固定元素（pinning）、scrub 与触发器。 | 20.6k | 122k | 68 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/gsap-scrolltrigger) |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | GSAP 官方时间线技能，涵盖 gsap.timeline()、position 参数、嵌套与播放控制。 | 20.6k | 119k | 68 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/gsap-timeline) |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | 帮助编写和审查使用 GSAP 插件的代码，涵盖插件注册、滚动、Flip、Draggable、SVG、文本和缓动插件。 | 20.6k | 114k | 67 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/gsap-plugins) |
| [interaction-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/interaction-design) | 设计并实现微交互、动效、过渡和用户反馈模式，使界面操作更清晰、响应更及时。 | 44.2k | 19.1k | 58 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/interaction-design) |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | 应用动效设计原则，创建情感驱动、技术上可靠的动画和过渡效果。 | 5.2k | 40.3k | 55 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/motion-design) |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | 构建运行在 UI 线程上的 React Native 与 Expo 动画，涵盖手势、底部面板、页面转场和触觉反馈。 | 4.5k | 28.9k | 50 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/expo-animation) |
| [microinteractions](https://github.com/wondelai/skills/tree/HEAD/microinteractions) | 设计切换开关、加载状态和表单校验等小型交互细节，涵盖触发方式、规则、反馈与循环模式。 | 4.3k | 9.9k | 41 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/microinteractions) |
| [svg-character-animation](https://github.com/openmontageinc/openmontage/tree/HEAD/.agents/skills/svg-character-animation) | 使用 GSAP 时间线、CSS 变换以及与 Remotion 帧同步的 HyperFrames 预览，为 SVG 角色骨骼制作动画。 | 91.5k | 5k | 33 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/svg-character-animation) |
| [design-motion-principles](https://github.com/kylezantos/design-motion-principles/tree/HEAD/skills/design-motion-principles) | 为界面动效提供目的明确的实现方案，并审查现有动画中的 AI 套路化动效模式，依据 Emil Kowalski、Jakub Krehel 和 Jhey Tompkins 的视角加权评估。 | 1.8k | 17.5k | 32 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/design-motion-principles) |
| [reanimate](https://github.com/niazmorshed2007/reanimate/tree/HEAD/skills/reanimate) | 将网页区块、组件、视频或 canvas 动画逐帧克隆到你的代码库中，并与参考源逐帧比对验证。 | 4.4k | 10.6k | 29 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/reanimate) |
| [swiftui-animation](https://github.com/dpearson2699/swift-ios-skills/tree/HEAD/skills/swiftui-animation) | 编写、诊断和审查 SwiftUI 动画，涵盖显式与隐式动画、弹簧、转场、关键帧，并支持 Reduce Motion 设置。 | 1.4k | 6.4k | 26 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/swiftui-animation) |
| [motion-framer](https://github.com/freshtechbro/claudedesignskills/tree/HEAD/.claude/skills/motion-framer) | 为 React 和 JavaScript 界面添加声明式动画，涵盖手势交互、布局过渡、退出动画、弹簧物理效果和滚动效果。 | 1.6k | 8.1k | 23 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/motion-framer) |
| [cinematic-gsap-lenis-motion-system](https://github.com/mengto/skills/tree/HEAD/agent-skills/web-design/cinematic-gsap-lenis-motion-system) | 使用 GSAP、ScrollTrigger 和 Lenis 构建一套连贯的电影感网页动效系统，涵盖平滑滚动、文字揭示、视差和光标效果。 | 14.4k | 5.3k | 22 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/cinematic-gsap-lenis-motion-system) |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | 面向生产环境的 Web 应用 CSS 过渡效果。 | 8.4k |  | 19 | [查看](https://ai-design-skills.linklyai.page/zh-cn/animation/transitions) |

## 幻灯片与文档

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | 用于创建、读取和编辑 PowerPoint 文件，包括版式、模板和演讲者备注。 | 213k | 286k | 85 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/pptx) |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | 创建和编辑飞书幻灯片演示文稿，支持页面的增删、读取和局部替换。 | 18.5k | 473k | 75 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/lark-slides) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | 生成可编辑的PPTX演示文稿，重建页面视觉效果，填充原生模板，并增强已有的PPTX文件。 | 87.3k | 29.6k | 67 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/ppt-master) |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | 使用 Slidev 通过 Markdown、Vue 组件、代码高亮、动画和交互功能，为开发者创建并演示基于网页的幻灯片。 | 50k | 15.3k | 58 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/slidev) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 生成单文件 HTML 横向翻页幻灯片，含 WebGL 背景、演讲者视图和讲稿备注，提供杂志风与瑞士风两种风格。 | 31.8k | 31k | 55 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/guizang-ppt-skill) |
| [ppt](https://clawhub.ai/zhj7860/ppt) | 将演讲稿转换为极简的单文件竖向 HTML 演示文稿。 |  | 11k (ClawHub) | 55 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/ppt) |
| [nature-paper2ppt](https://github.com/yuan1z0825/nature-skills/tree/HEAD/skills/nature-paper2ppt) | 从科研论文或阅读笔记制作或改进中文学术PPTX，附带原文图表与演讲备注。 | 58.4k | 19.8k | 51 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/nature-paper2ppt) |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | 帮助创建、检查和编辑 PowerPoint 演示文稿，提升版式、模板、占位符、备注、图表和视觉质检的可靠性。 |  | 59.4k (ClawHub) | 45 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/powerpoint-pptx) |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | 用 36 种主题、多种版式和动画生成静态 HTML 演示文稿，支持键盘翻页和演讲者模式。 | 9.6k | 22.8k | 40 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/html-ppt) |
| [ppt-generation](https://github.com/bytedance/deer-flow/tree/HEAD/skills/public/ppt-generation) | 通过为每张幻灯片生成 AI 图片并将其合成为一个文件，制作 PPTX 演示文稿。 | 86.8k | 5.6k | 38 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/ppt-generation) |
| [presentation](https://github.com/iii-hq/iii/tree/HEAD/skills/presentation) | 将技术规格目录转换为交互式网页演示稿，包含可逐步播放的图示和系统地图，并输出为静态页面。 | 19k | 6.8k | 36 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/presentation) |
| [wecomcli-pptx](https://github.com/wecomteam/wecom-cli/tree/HEAD/skills/wecomcli-pptx) | 生成、编辑和导入企业微信在线 PPT 文档，交付为在线文档链接，不提供本地导出。需要第三方服务的账号。 | 3.5k | 8.4k | 34 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/wecomcli-pptx) |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | 生成基于 reveal.js 的 HTML 演示文稿，支持分步动画、演讲者备注、代码高亮和主题设置。 | 630 | 22.5k | 32 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/html-slides) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | 用于生成可编辑 PPTX 演示文稿和幻灯片、重建页面视觉效果，并创建可复用的 Brand/Style/Layout/Deck 工作区的 AI 驱动演示工作流。 | 87.3k |  | 31 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/ppt-master) |
| [ppt-visual](https://github.com/claude-office-skills/skills/tree/HEAD/ppt-visual) | 为PowerPoint幻灯片设计版式、视觉概念、配色和字体规范，使演示内容更加清晰。 | 630 | 14.1k | 26 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/ppt-visual) |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Apple Keynote 品质的幻灯片，每屏一张卡片，并支持用键盘左右键导航。 | 114k | 3.3k | 24 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/ppt-keynote) |
| [codex-ppt](https://github.com/ningzimu/codex-ppt-skill/tree/HEAD/skills/codex-ppt) | 从文章、报告、论文、笔记或大纲生成视觉风格统一的图片式 PPT/PPTX 演示文稿。 | 8.7k | 5.9k | 24 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/codex-ppt) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 生成单文件 HTML 幻灯片，带 WebGL 背景和演讲者视图，提供两种风格：电子杂志/电子墨水风格（衬线体、暖色调）和 Swiss International 风格（无衬线体、网格布局）。 | 31.8k |  | 23 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/guizang-ppt-skill) |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 从零开始或通过转换 PowerPoint 文件，创建极具视觉冲击力、动画丰富的 HTML 演示文稿。 | 35.2k |  | 17 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/frontend-slides) |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | 创建多种风格、版式和动画的专业静态 HTML 演示文稿，全部由模板驱动。 | 9.6k |  | 13 | [查看](https://ai-design-skills.linklyai.page/zh-cn/slides/html-ppt) |

## 图示与流程图

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | 生成经过校验的架构、时序、ERD、时间线等图表，输出为独立 HTML，并可分析代码仓库的耦合与重构范围。 | 115k | 208k | 86 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/archify) |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | 创建带品牌样式的架构图、架构变更图、IT现状图、流程图、时序图、状态机图、ER/数据模型图、步骤图、时间线、git 图、泳道图和象限图。 | 84.4k | 52k | 76 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/diagram-design) |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | 创建和编辑带有节点、边、分组和连接的 JSON Canvas 文件（.canvas）。 | 60.1k | 85.7k | 72 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/json-canvas) |
| [anatomy](https://github.com/wheresryan22/anatomy) | 构建精细的交互式等轴测 SVG 图示，用真实机械的工作部件解释技术概念。 | 33.3k | 49.8k | 66 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/anatomy) |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | 根据自然语言描述生成 Excalidraw 图表，如流程图、思维导图和架构图，并输出为 .excalidraw 文件。 | 42.5k | 35.8k | 53 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/excalidraw-diagram-generator) |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | 创建和编辑 draw.io/diagrams.net 图表，并输出可编辑的 `.drawio` 文件。 | 11.5k | 10.4k | 45 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/drawio-skill) |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | 生成并编辑图表，通过 mcp-diagram-generator 服务器完成。 |  | 32.9k (ClawHub) | 42 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/diagram-generator) |
| [excalidraw-diagram](https://github.com/coleam00/excalidraw-diagram-skill) | 生成 .excalidraw JSON 图表，以视觉方式呈现关系与流程，而不只是带标签的方框。 | 5.5k | 9.6k | 27 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/excalidraw-diagram) |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | 生成可离线打开的静态 D3 拉取请求导览站点，提供四个可切换的画布视图，帮助评审者快速把握变更。 | 793 | 29.4k | 27 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/pr-walkthrough) |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | 创建精确的 SVG 技术图表，导出 PNG 或离线 HTML，并将受支持的语义化 SVG 制作成 GIF 动画。 | 12.3k |  | 18 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/fireworks-tech-graph) |
| [html-diagram](https://github.com/plannotator/effective-html/tree/HEAD/skills/html-diagram) | 构建独立的 HTML 图表，以最贴合主题的形式呈现关系、顺序、状态或层级。 | 4.5k | 4.9k | 15 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/html-diagram) |
| [pretty-mermaid](https://github.com/imxv/pretty-mermaid-skills) | 生成并渲染 Mermaid 图表，输出为带主题的 SVG、PNG 或 ASCII/Unicode 文本，适用于文档、终端和 CI。 | 1.6k | 5k | 12 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/pretty-mermaid) |
| [mermaid-diagrams](https://github.com/softaworks/agent-toolkit/tree/HEAD/skills/mermaid-diagrams) | 指导使用 Mermaid 文本语法创建软件图表，涵盖类图、时序图、流程图、ERD、C4、状态图等多种图表类型。 | 2.8k | 5.4k | 12 | [查看](https://ai-design-skills.linklyai.page/zh-cn/diagrams/mermaid-diagrams) |

## 图片、海报与 Logo

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | 根据书面设计理念创建海报和视觉艺术作品，输出为 PNG 或 PDF 格式。 | 213k | 162k | 78 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/canvas-design) |
| [banner-design](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/banner-design) | 为社交媒体、广告、网站首屏和印刷品设计横幅，提供多种艺术风格方案，可使用提供或生成的视觉素材。 | 174k | 76.3k | 75 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/banner-design) |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | 使用 p5.js 创建算法艺术，包含带种子的随机性和可交互的参数。 | 213k | 105k | 75 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/algorithmic-art) |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | 通过 Higgsfield 产品摄影提示词增强功能，在 GPT Image 2 / gpt_image_2 上生成品牌级产品图片。需要第三方服务的账号。 | 2.3k | 265k | 67 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/higgsfield-product-photoshoot) |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | 通过 Higgsfield CLI 创建高点击率的 YouTube 缩略图和竖版视频封面。需要第三方服务的账号。 | 2.3k | 170k | 66 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/higgsfield-youtube-thumbnail) |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | 生成专业信息图，提供21种布局类型和22种视觉风格。 | 28.8k | 35k | 55 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/baoyu-infographic) |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | 通过多个 AI 服务商生成图片，支持参考图、宽高比，以及基于已保存提示词文件的批量生成。需要第三方服务的账号。 | 28.8k | 35.6k | 55 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/baoyu-image-gen) |
| [story-cover](https://github.com/zenstory-ai/oh-story/tree/HEAD/skills/story-cover) | 构建小说封面提示词，并通过内置生图工具或 GPT-Image-2.6 生成带书名和笔名的封面图。 | 10k | 21.7k | 54 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/story-cover) |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | 生成文章封面图，从类型、配色、渲染、文字和情绪五个维度出发，结合11种配色方案和7种渲染风格。 | 28.8k | 33.8k | 53 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/baoyu-cover-image) |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | 分析文章结构，找出需要配图的位置，并通过 Type × Style × Palette 三维方法生成插图。 | 28.8k | 33.5k | 53 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/baoyu-article-illustrator) |
| [logo-design](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | 为标志与品牌标识设计提供从需求简报到生产用SVG文件的全流程指导，包括测试、演示板和可检索的参考标志库。 | 10.1k | 7.8k | 38 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/logo-design) |
| [imagegen](https://github.com/openai/skills/tree/HEAD/skills/.system/imagegen) | 生成或编辑位图图像，如照片、插图、纹理、精灵图和透明背景抠图，用于项目素材。 | 30.8k | 7.8k | 35 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/imagegen) |
| [guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) | 根据文章、脚本、截图和用户视频，生成 Guizang 风格的社交卡片组、实况照片动态卡片和微信公众号封面组合。 | 8.7k | 6.1k | 26 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/guizang-social-card-skill) |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | 竖版海报或朋友圈风格的分享图片，具有强烈的视觉冲击力。 | 114k | 3.5k | 26 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/poster-hero) |
| [image-generation](https://clawhub.ai/ivangdavila/skills/image-generation) | 通过选择合适的模型、编写更有效的提示词并控制风格，提升 AI 图像的生成与编辑效果。 |  | 13.9k (ClawHub) | 26 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/image-generation) |
| [threejs-image-generator](https://github.com/majidmanzarpour/threejs-game-skills/tree/HEAD/skills/threejs-image-generator) | 为 Three.js 游戏生成并编辑 2D 图像资产，如概念图、纹理、贴花、图标和天空背景板，基于 Gemini 图像 API。需要第三方服务的账号。 | 4.1k | 6.3k | 24 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/threejs-image-generator) |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | 专业的标志与品牌标识设计，从需求简报到生产文件。 | 10.1k |  | 13 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/logo-design-skill) |
| [logo-generator](https://github.com/op7418/logo-generator-skill) | 根据产品信息生成多种SVG标志方案，并使用Nano Banana（Gemini图像生成）制作12种背景风格的展示图。 | 2.5k | 4.7k | 9 | [查看](https://ai-design-skills.linklyai.page/zh-cn/images/logo-generator) |

## 视频

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | 制作、编辑并渲染以 HTML 编写的视频，包括发布影片、解说视频、字幕、图表和片头标题卡。 | 115k | 2M | 97 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/hyperframes) |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | 构建一个用于现场演示的 HyperFrames 幻灯片，包含分步显示、热点区域和演讲者模式。 | 115k | 706k | 95 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/slideshow) |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | 用经过验证的 HyperFrames 风格制作新视频，例如拼贴、金融或科普讲解类视频。需要第三方服务的账号。 | 115k | 546k | 94 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/style-sampling) |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | 将 Figma 素材、品牌设计令牌和分镜画面导入 HyperFrames 视频中。需要第三方服务的账号。 | 115k | 614k | 93 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/figma) |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | Remotion 技能的入口，用于在 React 中构建视频。 | 10.4k | 1.2M | 85 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/remotion-best-practices) |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | 导出 Remotion 视频、静态图片或可编辑的时间线。需要第三方服务的账号。 | 10.4k | 675k | 84 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/remotion-render) |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | 启动一个新的 Remotion 视频项目。 | 10.4k | 671k | 83 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/remotion-create) |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | 转录、显示并为 Remotion 视频中的字幕添加动画。 | 10.4k | 671k | 83 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/remotion-captions) |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | 使用 Remotion 从 Stitch 项目生成演示视频，带有平滑转场、缩放和文字叠加效果。 | 19.1k | 49.9k | 66 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/remotion) |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | 提供使用 Remotion 和 React 以编程方式制作视频的规则，涵盖动画、渲染、字幕、图表和媒体处理。 |  | 24.2k (ClawHub) | 32 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/remotion-video-toolkit) |
| [web-video-presentation](https://github.com/conardli/garden-skills/tree/HEAD/skills/web-video-presentation) | 将文章或口播稿转为点击驱动、类似视频的 16:9 网页演示，并可选合成口播音频。 | 17.2k | 7.3k | 28 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/web-video-presentation) |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | 使用 OpenMotion 创建和编辑视频，并使用 OpenGame 构建可在浏览器中运行的游戏。需要第三方服务的账号。 | 21.2k |  | 25 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/openmotion) |
| [apple-launch-film](https://github.com/charlie947/motion-graphics-skills/tree/HEAD/skills/apple-launch-film) | 用代码完整制作苹果风格的 Mac 发布影片，刘海会展开成小组件，背景为渐变壁纸。 | 1.2k | 6.4k | 22 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/apple-launch-film) |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 由美术指导驱动的短动画与解说影片：提供36种经过测试的风格、16套可复用的配方，并支持本地渲染。 | 9.2k |  | 19 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/huashu-art-motion) |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | 帮助使用 AI 生成模型、AI 数字人以及 Remotion、Hyperframes 等程序化框架制作营销视频。 |  | 470 (ClawHub) | 6 | [查看](https://ai-design-skills.linklyai.page/zh-cn/video/video) |

## Apple 风格与移动端界面

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | 将苹果公司的界面设计与流畅、贴近物理规律的动效方法移植到网页中。 | 68.8k | 405k | 88 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/apple-design) |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | 指导编写、审查和重构 iOS 与 macOS 的 SwiftUI 代码，涵盖状态管理、布局、性能、动画和 API 迁移。 | 4k | 39.2k | 50 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/swiftui-expert-skill) |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | 指导使用 SwiftUI 构建符合 Apple Human Interface Guidelines 的原生 iOS 界面。 | 44.2k | 26.8k | 50 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/mobile-ios-design) |
| [expo-native-ui](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-native-ui) | 构建具有原生质感的 Expo 界面，涵盖 Apple HIG 样式、语义颜色、原生控件、SF Symbols、媒体、视觉效果和响应式布局。 | 4.5k | 49.5k | 43 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/expo-native-ui) |
| [ios-hig-design](https://github.com/wondelai/skills/tree/HEAD/ios-hig-design) | 依据 Apple Human Interface Guidelines 改进原生 iOS 界面，涵盖布局、导航、字体、颜色与控件。 | 4.3k | 11.5k | 42 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/ios-hig-design) |
| [mobile-app-ui-design](https://github.com/ceorkm/mobile-app-ui-design) | 指导设计精良的移动应用界面、流程和组件，运用经过验证的 UI/UX 原则优化排版、间距与配色。 | 782 | 16.6k | 37 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/mobile-app-ui-design) |
| [appllama-app-design-skill](https://github.com/appllama/appllama-skills/tree/HEAD/skills/appllama-app-design-skill) | 指导构建具有原生质感的 Expo 和 React Native 应用界面，涵盖平台规范、导航规则与动效设计。 | 6.5k | 8.5k | 33 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/appllama-app-design-skill) |
| [swiftui-liquid-glass](https://github.com/dimillian/skills/tree/HEAD/swiftui-liquid-glass) | 指导使用 iOS 26+ Liquid Glass API 构建、重构和审查 SwiftUI 功能，使玻璃效果界面正确且性能良好。 | 4.1k | 7.5k | 24 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/swiftui-liquid-glass) |
| [swiftui-layout-components](https://github.com/dpearson2699/swift-ios-skills/tree/HEAD/skills/swiftui-layout-components) | 使用堆栈、网格、列表、滚动视图、表单、搜索和覆盖层构建 SwiftUI 布局，并包含 iOS 27 自适应排列。 | 1.4k | 4.9k | 18 | [查看](https://ai-design-skills.linklyai.page/zh-cn/apple/swiftui-layout-components) |

## 图表与数据可视化

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [data-visualization](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/data-visualization) | 指导图表类型选择、Python 绘图代码以及设计和无障碍实践，使数据可视化更清晰。 | 38.7k | 17.6k | 48 | [查看](https://ai-design-skills.linklyai.page/zh-cn/dataviz/data-visualization) |
| [build-dashboard](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/build-dashboard) | 生成一个自包含的交互式 HTML 仪表板，包含图表、筛选器和可排序表格，可直接在浏览器中打开。 | 38.7k | 10.8k | 40 | [查看](https://ai-design-skills.linklyai.page/zh-cn/dataviz/build-dashboard) |
| [power-bi-report-design-consultation](https://github.com/github/awesome-copilot/tree/HEAD/skills/power-bi-report-design-consultation) | 通过结构化问题指导 Power BI 报表设计，涵盖图表选择、版面布局、无障碍和移动端使用。 | 42.5k | 9.6k | 34 | [查看](https://ai-design-skills.linklyai.page/zh-cn/dataviz/power-bi-report-design-consultation) |
| [create-viz](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/create-viz) | 使用 Python 从数据生成适合发表的图表，选择合适的图表类型并应用清晰的设计规范。 | 38.7k | 5.7k | 27 | [查看](https://ai-design-skills.linklyai.page/zh-cn/dataviz/create-viz) |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | NYT新闻编辑室排版、错落显现动画以及编辑级图表（折线图、柱状图或区间带）。 | 114k | 3.1k | 24 | [查看](https://ai-design-skills.linklyai.page/zh-cn/dataviz/frame-data-chart-nyt) |
| [animated-chart](https://github.com/charlie947/motion-graphics-skills/tree/HEAD/skills/animated-chart) | 用代码制作适用于领英或电子通讯的循环动画图表，所有数值保持原样。 | 1.2k | 6.7k | 23 | [查看](https://ai-design-skills.linklyai.page/zh-cn/dataviz/animated-chart) |
| [chart-designer](https://github.com/claude-office-skills/skills/tree/HEAD/chart-designer) | 推荐合适的图表类型，并生成 ECharts 或 Chart.js 配置，使数据可视化与仪表板更加清晰。 | 630 | 7.1k | 20 | [查看](https://ai-design-skills.linklyai.page/zh-cn/dataviz/chart-designer) |
| [kibana-dashboards](https://github.com/elastic/agent-skills/tree/HEAD/skills/kibana/kibana-dashboards) | 以声明式 JSON 创建和管理 Kibana 仪表板及 Lens 可视化，并改进其布局、控件与图表设计。 | 622 | 5.2k | 18 | [查看](https://ai-design-skills.linklyai.page/zh-cn/dataviz/kibana-dashboards) |
| [swift-charts](https://github.com/dpearson2699/swift-ios-skills/tree/HEAD/skills/swift-charts) | 使用 Swift Charts 构建和审查 Apple 应用中的数据可视化，涵盖二维图表、iOS 26+ 三维图表、选择交互和滚动。 | 1.4k | 4.6k | 18 | [查看](https://ai-design-skills.linklyai.page/zh-cn/dataviz/swift-charts) |

## 3D 与建模

| Skill | 用途 | 星数 | 安装量 | 热度值 | 预览 |
| --- | --- | ---: | ---: | ---: | --- |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | 为 Godot 4.7 三维场景配置摄像机、灯光、环境、材质和 GridMap，并以无头模式检查画面变暗或网格缺失的问题。 | 18.7k | 33.8k | 67 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/godot-3d-essentials) |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | 为 three.js r187 场景设置标准、物理和无光照材质、光源、阴影、HDR 环境光与色调映射，使表面显示正确。 | 18.7k | 31.4k | 66 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/threejs-materials-lighting) |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | 为WebGL或WebGPU上的three.js场景添加关键帧、骨骼与变形目标动画、程序化运动以及动画片段混合功能。 | 5.8k | 54.9k | 65 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/threejs-animation) |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | 帮助选择并配置 three.js 材质，涵盖无光照、PBR、卡通、点和线材质，以及 WebGPU 节点材质与 TSL 的对应写法。 | 5.8k | 48.1k | 64 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/threejs-materials) |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | 为 three.js 编写自定义 GLSL 顶点和片段着色器，涵盖 uniform、varying、实例化以及 WebGPU 上的 TSL 节点材质。 | 5.8k | 48.6k | 64 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/threejs-shaders) |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | 设计并编辑3D CAD模型，包括参数化零件、装配体、机构和2D切割轮廓，以build123d Python代码编写，并在text-to-cad查看器中实时显示。 | 29.4k | 16.9k | 52 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/cad) |
| [threejs-aaa-graphics-builder](https://github.com/majidmanzarpour/threejs-game-skills/tree/HEAD/skills/threejs-aaa-graphics-builder) | 通过美术评审、程序化模型、PBR材质、光照阴影、着色器、LOD与渲染预算以及视觉评分，提升Three.js游戏的画面效果。 | 4.1k | 7.4k | 37 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/threejs-aaa-graphics-builder) |
| [blender-core](https://github.com/el4cteo/blender-skills/tree/HEAD/skills/blender-core) | 为 Blender 5.2 LTS 和 5.3 提供入口，用于检查 .blend 文件、运行无界面工具、修复 bpy API 错误并规划资产项目。 | 7.9k | 5.1k | 36 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/blender-core) |
| [img2threejs](https://github.com/img2threejs/img2threejs) | 将参考图像通过生成器、Blender 清理和宿主模型相似度审查，转换为带纹理的 GLB 模型。 | 24k | 4.3k | 32 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/img2threejs) |
| [threejs-game-director](https://github.com/majidmanzarpour/threejs-game-skills/tree/HEAD/skills/threejs-game-director) | 协调 Three.js 浏览器游戏的构建、升级和交付，并将工作分派给九个相关的 threejs-* 技能。 | 4.1k | 6.8k | 32 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/threejs-game-director) |
| [title-sequence-3d](https://github.com/charlie947/motion-graphics-skills/tree/HEAD/skills/title-sequence-3d) | 使用 Claude Code 和 Three.js 以代码制作一段 8–15 秒的电影感 3D 片头，镜头穿行于灯光场景并以标题收尾。 | 1.2k | 6.7k | 24 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/title-sequence-3d) |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | Blender 核心建模专家，涵盖编辑模式、修改器、集合、精确建模与场景组织。 | 9.9k |  | 13 | [查看](https://ai-design-skills.linklyai.page/zh-cn/3d/blender) |

<sub>星数和安装量每周更新，最近一次：2026-12-28。</sub>
<!-- LIST:END -->

## 维护方式

我们每周都会在 skills.sh 和 ClawHub 上搜索设计类技能，阅读每个新技能的 `SKILL.md`，确认它的主要作用是否是制作或改进供人观看的视觉内容：UI、幻灯片、示意图、图表、图像、Logo、动画、视频、3D 或设计系统。当工具和库类技能产出的就是视觉内容本身时，也会算在内。我们会排除那些仅通过 API 操作办公软件文档、却不包含外观指导的技能，以及在其他账号下重新发布的技能副本。需要使用托管服务账号的技能在列出时会附带说明。我们还会人工审核新条目，并在规则判断有误时移除或补充相应的技能。

技能还需要有实际的使用量。对于 GitHub 技能，这意味着其仓库至少要有 500 个星标，且在 skills.sh 上至少有 2,000 次安装。对于仅在 ClawHub 上发布的技能，则至少需要 10,000 次下载。同一个仓库最多收录 4 个技能，我们每周会新增几十个新技能。

星标数对应的是技能所在的仓库。安装量来自各个平台，我们绝不会跨平台累加。每个分类中的技能按热度值排序，具体说明见下文。我们每周更新一次数据。[data/skills.json](../data/skills.json) 保存了已收录技能的所有字段，[data/candidates.json](../data/candidates.json) 则列出了我们检查过但未收录的技能及原因。

## 热度值的计算方式

热度值是一个 0 到 100 之间的分数。它决定了每个分类内技能的排列顺序。对于每个技能，我们取四个数值，将每个数值换算为其在同分类技能中的百分位排名，然后按以下权重相加：

```text
热度值 = 100 × (0.45 × 安装量 + 0.20 × 上周安装量 + 0.25 × 星标数 + 0.10 × 新鲜度)
```

- 安装量：技能在 skills.sh、ClawHub 或 SkillHub 上的安装次数或下载次数。当一个技能同时上架多个平台时，取其中最高的排名；不同平台的数值绝不会相加。
- 上周安装量：过去一周在 skills.sh 上的新增安装次数。
- 星标数：技能所在仓库的 GitHub 星标数。
- 新鲜度：若技能在最近 30 天内有改动则为 1，90 天内为 0.6，180 天内为 0.3，其余情况为 0。

每一项都是各自所在分类内的排名，因此请仅在同一分类的技能之间比较热度值。

## 参与贡献

如果想推荐新技能，请提交一个附带该技能链接的 issue。我们会查看所有 issue，审核大家推荐的技能，并将符合条件的加入清单。请不要通过提交 pull request 来添加技能。

我们欢迎提交 pull request 来修正已收录技能的描述或其他信息。表格是根据 [data/skills.json](../data/skills.json) 生成的，因此请在该文件中进行修改，而不是直接修改表格。描述均以英文编写，并翻译成其他语言。请先阅读[贡献指南](../CONTRIBUTING.md)。

## 许可证

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允许的范围内，本项目的贡献者放弃本作品的全部著作权及相关权利。列表中收录的各项技能仍沿用其原有许可证。

---

由 [Linkly Pages](https://pages.linkly.ai) 团队维护，该工具可将智能体生成的内容发布为带分享链接的网页。
