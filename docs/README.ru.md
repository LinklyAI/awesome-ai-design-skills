# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Подберите дизайн-скилл для Claude Code, Codex или Cursor. Посмотрите, что он умеет, ещё до установки.

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](../data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](../data/skills.json) [![Updates weekly](https://img.shields.io/badge/updates-weekly-4c6ef5)](#как-поддерживается-список) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](../LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](../CONTRIBUTING.md)

[English](../README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md) | **Русский**

<a href="https://ai-design-skills.linklyai.page/ru"><img src="../assets/hero.webp" alt="Живые демо восьми дизайн-скиллов: 3D-материалы, сайт, слайды, экраны iOS, схема, анимация, график и постеры" width="100%"></a>

Смените стиль [лендинга](https://ai-design-skills.linklyai.page/ru/frontend/frontend-design), полистайте [презентацию](https://ai-design-skills.linklyai.page/ru/slides/frontend-slides) или выберите материал для [3D-модели](https://ai-design-skills.linklyai.page/ru/3d/threejs-materials). В каждой демоверсии есть пример промпта и команда для установки.

Из десятков тысяч скиллов мы выбираем по несколько для каждой категории с помощью автоматических фильтров и ручной проверки. В списке 11 направлений дизайна, от сайтов и презентаций до диаграмм, видео и 3D. Мы обновляем список каждую неделю.

**[Открыть интерактивные примеры](https://ai-design-skills.linklyai.page/ru)**

## Как установить навык

Большинство навыков устанавливается через [skills CLI](https://github.com/vercel-labs/skills), который работает с Claude Code, Codex, Cursor, OpenCode и другими агентами:

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

Также папку с навыком можно скопировать в `~/.claude/skills/` для Claude Code или в каталог навыков вашего агента.

<!-- LIST:START -->
## Содержание

- [Сайты и фронтенд-интерфейсы](#сайты-и-фронтенд-интерфейсы)
- [Ревью и полировка дизайна](#ревью-и-полировка-дизайна)
- [Дизайн-системы и бренд](#дизайн-системы-и-бренд)
- [Анимация и моушн](#анимация-и-моушн)
- [Слайды и документы](#слайды-и-документы)
- [Диаграммы](#диаграммы)
- [Изображения, постеры и логотипы](#изображения-постеры-и-логотипы)
- [Видео](#видео)
- [Стиль Apple и мобильные интерфейсы](#стиль-apple-и-мобильные-интерфейсы)
- [Графики и визуализация данных](#графики-и-визуализация-данных)
- [3D и моделирование](#3d-и-моделирование)

## Сайты и фронтенд-интерфейсы

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | Навык от Anthropic для создания выразительного и продуманного визуального дизайна при разработке или переработке UI. | 208k | 1.2M | 90 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/frontend-design) |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | Даёт агентам для написания кода художественное направление, референсные изображения и проверку в браузере, чтобы сайты перестали выглядеть сгенерированными ИИ. | 129k | 881k | 87 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/taste-skill) |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | Проектирует, критикует, проверяет и доводит до готовности фронтенды, предлагая более 20 команд и проверок на признаки ИИ-дизайна. | 126k | 484k | 87 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/impeccable) |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Поисковая библиотека стилей интерфейса, цветовых палитр, сочетаний шрифтов и UX-правил для веб- и мобильных приложений. | 163k | 511k | 86 | [Открыть](https://ai-design-skills.linklyai.page/ru/apple/ui-ux-pro-max) |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | Философия инженерии дизайна Emil Kowalski для доработки интерфейсов, проектирования компонентов, решений по анимации и незаметных деталей, благодаря которым программа ощущается отличной. | 65.2k | 535k | 85 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/emil-design-eng) |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | Управляет компонентами и проектами shadcn: добавляет, находит, исправляет, отлаживает, стилизует и компонует пользовательский интерфейс, в том числе интерфейсы чата. | 131k | 456k | 72 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/shadcn) |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | Создаёт пользовательские интерфейсы промышленного качества, доступные и адаптивные. | 125k | 95.9k | 71 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/frontend-ui-engineering) |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | Создаёт HTML-артефакты из нескольких компонентов с использованием React, Tailwind и shadcn/ui. | 208k | 131k | 66 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/web-artifacts-builder) |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | Создаёт высокоточные HTML-прототипы, слайды, анимации и визуализации с экспертной проверкой; всегда сначала предлагает три направления дизайна. | 32.2k | 57k | 55 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/huashu-design) |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Учит агентов итеративно создавать веб-сайты с помощью Stitch по автономному циклическому шаблону передачи эстафеты. Нужен аккаунт во внешнем сервисе. | 18k | 63.2k | 52 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/stitch-loop) |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | Экспертные рекомендации по интеграции и созданию приложений с компонентами shadcn/ui, включая поиск компонентов, установку, настройку и лучшие практики. | 18k | 60.6k | 52 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/shadcn-ui) |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | Дорабатывает поверхности и иконки, задавая точные значения радиуса скругления, оптического выравнивания, теней и состояний иконок. | 14.1k | 60.1k | 48 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/better-ui) |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | Задаёт и проверяет отображение текста: от типографической шкалы и интервалов до функций шрифта, переноса строк, усечения и пунктуации. | 14.1k | 55.4k | 47 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/better-typography) |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Создаёт и улучшает пользовательский интерфейс на основе кода и ресурсов вашего проекта с использованием справочных материалов Uizze. | 406 | 409k | 46 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/uizze-ui) |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | Дизайнер лендингов, ориентированный на бренд: проводит интервью по айдентике (цвета, типографика, язык форм), затем создаёт и итеративно дорабатывает аккуратную посадочную страницу через…. | 43.6k | 38.1k | 44 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/brand-landingpage) |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | Воссоздаёт изображение, скриншот или макет в виде UI-реализации 1:1. | 406 | 153k | 42 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/image-to-ui) |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | Генерирует варианты дизайна с помощью ИИ, открывает сравнительную доску, собирает отзывы и выполняет итерации. | 144k |  | 33 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/design-shotgun) |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | Улучшает интерфейсы продуктов — панели мониторинга, административные панели и страницы настроек — за счёт визуальной иерархии, токенов, состояний и согласованности дизайн-системы. | 6.1k | 37.8k | 31 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/interface-design) |
| [antislop](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop) | Правила, которые помогают ИИ-агентам для программирования избегать шаблонных интерфейсов, веб-страниц, текстов и комментариев в коде, требуя обосновать каждое визуальное решение. | 11.4k | 15.8k | 31 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/antislop) |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | Создание красивых и доступных пользовательских интерфейсов с помощью компонентов shadcn/ui (построенных на Radix UI + Tailwind), стилизации Tailwind CSS по принципу утилитарных классов и визуальных эффектов на основе canvas… | 163k |  | 30 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/ui-styling) |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | Создаёт имитации интерфейсов продукта, выглядящие как настоящие, в виде статичных иллюстраций или анимированных демо с курсором для маркетинговых страниц и карточек функций, на React и CSS. | 4.7k | 30.8k | 29 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/stageshow) |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | Навык фронтенда от OpenAI, зеркально перенесённый в Open Design, помогает создавать качественные лендинги и интерфейсы приложений со сдержанной композицией. | 112k | 3.5k | 27 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/frontend-skill) |
| [penpot-uiux-design](https://github.com/github/awesome-copilot/tree/HEAD/skills/penpot-uiux-design) | Руководство по созданию UI/UX-дизайнов в Penpot с помощью инструментов MCP: компоненты, дизайн-токены, доступность и требования платформ. | 42.1k | 13.1k | 26 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/penpot-uiux-design) |
| [antislop-layoutmobile](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-layoutmobile) | Помогает корректно перестраивать макеты от телефона до настольного компьютера, охватывая брейкпоинты, сетки, переполнение и зоны касания. | 11.4k | 12.3k | 24 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/antislop-layoutmobile) |
| [web-design-engineer](https://github.com/conardli/garden-skills/tree/HEAD/skills/web-design-engineer) | Создаёт и переделывает визуальные материалы для браузера на HTML, CSS, JavaScript и React: страницы, дашборды, слайды и визуализации данных. | 16.7k | 11.2k | 21 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/web-design-engineer) |
| [gemini-frontend-design](https://github.com/google-gemini/demolab/tree/HEAD/skills/gemini-frontend-design) | Помогает создавать аккуратные сайты и веб-приложения под конкретную задачу, включая компоновку, цвет, типографику, собственные изображения и анимацию. | 7.6k | 10.7k | 19 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/gemini-frontend-design) |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | Сначала создаёт дизайн веб-сайта в виде изображения, а затем реализует его в коде. | 10.4k |  | 18 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/image-to-code) |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | Полная система создания лендингов с высокой конверсией: вопросы для брифинга, структура страницы, выбор макета, копирайтинг, ориентированный на конверсию, SEO и строгие правила оформления. | 17.6k |  | 17 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/landing-page-design) |
| [refactoring-ui](https://github.com/wondelai/skills/tree/HEAD/refactoring-ui) | Проверяет и исправляет визуальную иерархию, отступы, цвет и глубину веб-интерфейсов с помощью ограниченных шкал и проектирования сначала в оттенках серого. | 3.4k | 12.6k | 15 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/refactoring-ui) |
| [web-typography](https://github.com/wondelai/skills/tree/HEAD/web-typography) | Помогает выбирать, сочетать и внедрять веб-шрифты для улучшения читаемости, включая длину строки, межстрочный интервал, иерархию и загрузку шрифтов. | 3.4k | 11.5k | 14 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/web-typography) |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | Составляет промпты для генерации пользовательского интерфейса, в которых сначала задаются дизайн и спецификация. | 10.4k | 3.1k | 12 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/design-first-ui-prompting) |
| [bencium-innovative-ux-designer](https://github.com/bencium/bencium-marketplace/tree/HEAD/bencium-innovative-ux-designer/skills/bencium-innovative-ux-designer) | Разрабатывает оригинальный визуальный язык на основе типографики для брендов, сайтов и продуктов, а направление выбирает человек. | 511 | 9.1k | 8 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/bencium-innovative-ux-designer) |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | Навык от OpenAI для создания с нуля новых фронтенд-приложений, дашбордов, игр и визуально ориентированного пользовательского интерфейса. | 8.7k | 552 | 7 | [Открыть](https://ai-design-skills.linklyai.page/ru/frontend/frontend-app-builder) |

## Ревью и полировка дизайна

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | Навык от Vercel, который проверяет код пользовательского интерфейса на соответствие его Рекомендациям по веб-интерфейсам, включая доступность. | 35.9k | 979k | 81 | [Открыть](https://ai-design-skills.linklyai.page/ru/review/web-design-guidelines) |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | Проверяет экран, сценарий или интерфейс по доступности, вёрстке, текстам, типографике, цвету, визуальной отделке и анимации и выдаёт один отчёт, отсортированный по важности. | 14.1k | 47.8k | 46 | [Открыть](https://ai-design-skills.linklyai.page/ru/review/better-interface) |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | Принципы инженерии дизайна для придания интерфейсам аккуратного и продуманного вида. | 4.6k | 80.2k | 42 | [Открыть](https://ai-design-skills.linklyai.page/ru/review/make-interfaces-feel-better) |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | Контроль качества глазами дизайнера: находит и исправляет проблемы с визуальным оформлением, интервалами и иерархией; --build проверяет интерфейс во время сборки. | 144k |  | 33 | [Открыть](https://ai-design-skills.linklyai.page/ru/review/design-review) |
| [unslop](https://github.com/heydamir/unslop/tree/HEAD/skills/unslop) | Превращает интерфейс, похожий на сгенерированный ИИ, в продуманный дизайн с собственным характером, исправляя отступы, цвета, иконки, тексты, типографику, верстку и визуальные детали в девять проходов. | 29.9k | 11.3k | 32 | [Открыть](https://ai-design-skills.linklyai.page/ru/review/unslop) |
| [web-design-reviewer](https://github.com/github/awesome-copilot/tree/HEAD/skills/web-design-reviewer) | Визуально проверяет сайты, запущенные локально или удалённо, и исправляет в исходном коде проблемы адаптивного дизайна, доступности и верстки. | 42.1k | 15k | 31 | [Открыть](https://ai-design-skills.linklyai.page/ru/review/web-design-reviewer) |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | Не даёт цветам, компоновке, компонентам и анимации выглядеть типичным образом, характерным для сгенерированного ИИ интерфейса. | 11.4k | 14.2k | 29 | [Открыть](https://ai-design-skills.linklyai.page/ru/review/antislop-ui) |
| [antislop-human](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-human) | Делает интерфейс удобным для людей с разным зрением, моторикой и условиями работы, охватывая контраст, клавиатуру, фокус, состояния и подсказки взаимодействия. | 11.4k | 12.5k | 28 | [Открыть](https://ai-design-skills.linklyai.page/ru/review/antislop-human) |

## Дизайн-системы и бренд

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | Оформляет слайды, документы, отчёты и лендинги готовыми или пользовательскими темами. | 208k | 115k | 66 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/theme-factory) |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | Применяет цвета и типографику бренда к любому артефакту; в комплекте фирменный стиль Anthropic в качестве примера. | 208k | 130k | 65 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/brand-guidelines) |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | Трёхуровневые дизайн-токены, спецификации компонентов и генерация слайдов из проекта UI UX Pro Max. | 163k | 71.9k | 56 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/design-system) |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Создание и расширение полноценных визуальных систем бренда с помощью CLI Higgsfield и встроенных детерминированных локальных инструментов: палитры, SVG-знаки логотипа, типографика, макеты… | 2.2k | 176k | 55 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/higgsfield-brandkit) |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Анализирует проекты Stitch и составляет семантическую дизайн-систему в файлах DESIGN.md. | 18k | 73.1k | 55 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/design-md) |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Создает масштабируемые дизайн-системы с Tailwind CSS v4, дизайн-токенами, библиотеками компонентов и адаптивными паттернами. | 43.6k | 78.9k | 51 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/tailwind-design-system) |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | Создаёт UX-стратегии, наборы фирменного стиля, визуальные направления, дизайн сайтов и аудиты интерфейсов, а также контракты DESIGN.md, EXPERIENCE.md и BRAND.md. | 56.6k | 31.4k | 47 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/bmad-agent-ux-designer) |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | Создаёт и проверяет цветовые системы: генерирует палитры, присваивает имена семантическим токенам, конвертирует форматы и измеряет контрастность. | 14.1k | 51.1k | 46 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/better-colors) |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Файлы DESIGN.md, извлечённые с сайтов известных брендов; достаточно поместить такой файл в проект, чтобы перенять его внешний вид. | 140k |  | 32 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/awesome-design-md) |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Создаёт или расширяет токены дизайна и переиспользуемые компоненты приложения Expo, а также проверяет жёстко заданные цвета, отступы и шрифты. | 4.4k | 27.7k | 31 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/expo-design-system) |
| [design.md](https://github.com/google-labs-code/design.md) | Открытый формат Google для описания визуальной идентичности агентам для программирования, с линтером и экспортом токенов. | 30k |  | 14 | [Открыть](https://ai-design-skills.linklyai.page/ru/design-system/design-md-spec) |

## Анимация и моушн

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Проверяет код анимаций и движения по высокой планке качества, основанной на философии инженерии дизайна Emil Kowalski. | 65.2k | 381k | 81 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/review-animations) |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | Создаёт анимацию с нуля, принимая решения в том порядке, который определяет, будет ли она выглядеть правильно: нужна ли вообще анимация, её цель, инструмент и другие ключевые выборы. | 65.2k | 297k | 80 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/animate) |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | Изучает код анимаций и движения в кодовой базе в роли старшего консультанта по движению, затем формирует приоритизированный аудит и самодостаточные планы реализации для других агентов. | 65.2k | 343k | 80 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/improve-animations) |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Создаёт анимированные GIF, подогнанные по размеру и проверенные для Slack. | 208k | 89.5k | 62 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/slack-gif-creator) |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | Официальный навык GSAP для основного API: gsap.to(), from(), fromTo(), easing, duration, stagger, defaults и gsap.matchMedia() (адаптивность, prefers-reduced-motion). | 19.9k | 115k | 57 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/gsap-core) |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | Официальный навык GSAP для ScrollTrigger: анимации, связанные с прокруткой, закрепление элементов (pinning), scrub и триггеры. | 19.9k | 110k | 55 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/gsap-scrolltrigger) |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | Официальный навык GSAP для временных шкал: gsap.timeline(), параметр position, вложенность и воспроизведение. | 19.9k | 106k | 55 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/gsap-timeline) |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | Помогает писать и проверять код с плагинами GSAP: регистрацию плагинов, прокрутку, Flip, Draggable, SVG, работу с текстом и плагины easing. | 19.9k | 102k | 45 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/gsap-plugins) |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | Применяет принципы моушн-дизайна для создания эмоционально выразительных и технически корректных анимаций и переходов. | 4.5k | 36.1k | 35 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/motion-design) |
| [interaction-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/interaction-design) | Проектирует и реализует микровзаимодействия, анимации, переходы и шаблоны обратной связи, которые делают действия в интерфейсе понятнее и отзывчивее. | 43.6k | 18.5k | 31 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/interaction-design) |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | Создаёт анимации в React Native и Expo, которые выполняются в UI-потоке, включая жесты, шторки, переходы между экранами и тактильную отдачу. | 4.4k | 26.3k | 31 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/expo-animation) |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Готовые к продакшену CSS-переходы для веб-приложений. | 6.9k |  | 16 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/transitions) |
| [design-motion-principles](https://github.com/kylezantos/design-motion-principles/tree/HEAD/skills/design-motion-principles) | Создаёт осмысленные анимации интерфейса и проверяет существующие анимации на шаблонные паттерны, сгенерированные ИИ, с учётом подходов Emil Kowalski, Jakub Krehel и Jhey Tompkins. | 1.7k | 16.7k | 14 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/design-motion-principles) |
| [microinteractions](https://github.com/wondelai/skills/tree/HEAD/microinteractions) | Проектирует мелкие детали взаимодействий, такие как переключатели, состояния загрузки и проверка форм, охватывая триггеры, правила, обратную связь и циклы. | 3.4k | 8.9k | 10 | [Открыть](https://ai-design-skills.linklyai.page/ru/animation/microinteractions) |

## Слайды и документы

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | Создаёт, читает и редактирует файлы PowerPoint, включая макеты, шаблоны и заметки докладчика. | 208k | 278k | 81 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/pptx) |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Создаёт и редактирует презентации Feishu Slides, включая добавление, удаление, чтение и частичную замену страниц. | 18.4k | 461k | 58 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/lark-slides) |
| [ppt](https://clawhub.ai/zhj7860/ppt) | Превращает текст выступления в минималистичную вертикальную HTML-презентацию в одном файле. |  | 10.8k (ClawHub) | 55 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/ppt) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Создаёт редактируемые презентации PPTX, восстанавливает визуал слайдов, заполняет нативные шаблоны и улучшает готовые файлы PPTX. | 84.4k | 27.4k | 47 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/ppt-master) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Создаёт веб-презентации в одном HTML-файле с горизонтальным листанием, фоном на WebGL, режимом докладчика и заметками, в стилях журнала или швейцарском. | 31.3k | 30.3k | 40 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/guizang-ppt-skill) |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | Помогает создавать, проверять и редактировать презентации PowerPoint с надёжной версткой, шаблонами, плейсхолдерами, заметками, диаграммами и визуальной проверкой. |  | 58.9k (ClawHub) | 39 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/powerpoint-pptx) |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | Создаёт и демонстрирует веб-презентации для разработчиков в Slidev с использованием Markdown, компонентов Vue, подсветки кода, анимаций и интерактивных функций. | 49.8k | 14.9k | 38 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/slidev) |
| [nature-paper2ppt](https://github.com/yuan1z0825/nature-skills/tree/HEAD/skills/nature-paper2ppt) | Создаёт или улучшает академический PPTX на китайском по научной статье или конспектам, с исходными рисунками и заметками докладчика. | 57.1k | 19.2k | 35 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/nature-paper2ppt) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Рабочий процесс создания презентаций с помощью ИИ для генерации редактируемых презентаций PPTX и слайдов, воссоздания визуального оформления страниц и создания пригодных для повторного использования рабочих пространств Brand/Style/Layout/Deck. | 84.4k |  | 30 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/ppt-master) |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | Создаёт статические HTML-презентации с 36 темами, макетами и анимациями, с навигацией с клавиатуры и режимом докладчика. | 9.4k | 22.4k | 27 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/html-ppt) |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Слайды уровня Apple Keynote, по одной карточке на экран, с навигацией стрелками влево и вправо на клавиатуре. | 112k | 3.2k | 23 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/ppt-keynote) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Создаёт HTML-презентации в одном файле с фоном на WebGL и режимом докладчика в двух стилях: электронный журнал/электронные чернила (с засечками, тёплые тона) и Swiss International (без засечек, сетка). | 31.3k |  | 21 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/guizang-ppt-skill) |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | Создаёт HTML-презентации на основе reveal.js с пошаговыми анимациями, заметками докладчика, подсветкой кода и темами. | 616 | 21.7k | 17 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/html-slides) |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Создаёт эффектные HTML-презентации с богатой анимацией с нуля или путём конвертации файлов PowerPoint. | 34.4k |  | 15 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/frontend-slides) |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | Создание профессиональных статичных HTML-презентаций во множестве стилей, макетов и анимаций, полностью управляемых шаблонами. | 9.4k |  | 11 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/html-ppt) |
| [ppt-visual](https://github.com/claude-office-skills/skills/tree/HEAD/ppt-visual) | Разрабатывает макеты слайдов, визуальные концепции, цветовые схемы и требования к шрифтам для более понятных презентаций в PowerPoint. | 616 | 13.7k | 11 | [Открыть](https://ai-design-skills.linklyai.page/ru/slides/ppt-visual) |

## Диаграммы

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | Создаёт проверенные диаграммы архитектуры, последовательностей, ERD и временных шкал в виде автономного HTML и анализирует связность модулей репозитория. | 110k | 204k | 67 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/archify) |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | Создаёт и редактирует файлы JSON Canvas (.canvas) с узлами, рёбрами, группами и связями. | 58.6k | 83.6k | 60 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/json-canvas) |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | Создаёт фирменные диаграммы архитектуры, дельта-диаграммы архитектуры, диаграммы текущего состояния ИТ, блок-схемы, диаграммы последовательности, диаграммы состояний, ER-диаграммы и модели данных, диаграммы шагов, временные линии, git-графы, swimlane-диаграммы и квадранты. | 81.9k | 45.3k | 54 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/diagram-design) |
| [anatomy](https://github.com/wheresryan22/anatomy) | Создаёт детализированные интерактивные изометрические SVG-иллюстрации реальных механизмов, которые объясняют техническую идею через работу их деталей. | 31.4k | 46.4k | 46 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/anatomy) |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | Создаёт диаграммы Excalidraw, например блок-схемы, интеллект-карты и схемы архитектуры, по описаниям на естественном языке в виде файлов .excalidraw. | 42.1k | 35.4k | 41 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/excalidraw-diagram-generator) |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | Генерирует и редактирует диаграммы через сервер mcp-diagram-generator. |  | 32.7k (ClawHub) | 35 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/diagram-generator) |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | Создаёт и редактирует диаграммы draw.io/diagrams.net в виде редактируемых файлов `.drawio`. | 11.3k | 9.6k | 23 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/drawio-skill) |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | Создаёт статичный интерактивный обзор pull request на D3 с четырьмя переключаемыми канвас-представлениями для ориентации ревьюера. | 779 | 29.3k | 20 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/pr-walkthrough) |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | Создаёт точные технические диаграммы в SVG, экспортирует их в PNG или автономный HTML и превращает поддерживаемые семантические SVG в анимацию GIF. | 12.2k |  | 19 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/fireworks-tech-graph) |
| [excalidraw-diagram](https://github.com/coleam00/excalidraw-diagram-skill) | Создаёт диаграммы в формате JSON .excalidraw, которые визуально показывают связи и поток, а не просто подписанные блоки. | 5.4k | 9.4k | 10 | [Открыть](https://ai-design-skills.linklyai.page/ru/diagrams/excalidraw-diagram) |

## Изображения, постеры и логотипы

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | Создает плакаты и визуальные работы в формате PNG или PDF на основе письменной дизайн-концепции. | 208k | 153k | 69 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/canvas-design) |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | Создаёт алгоритмическое искусство с помощью p5.js, случайных чисел с заданным зерном и интерактивных параметров. | 208k | 105k | 64 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/algorithmic-art) |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Создаёт изображения товаров брендового качества за счёт улучшения промптов для фотосессии продуктов Higgsfield на GPT Image 2 / gpt_image_2. Нужен аккаунт во внешнем сервисе. | 2.2k | 265k | 56 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/higgsfield-product-photoshoot) |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Создаёт миниатюры YouTube и обложки для вертикальных видео с высокой кликабельностью через Higgsfield CLI. Нужен аккаунт во внешнем сервисе. | 2.2k | 170k | 55 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/higgsfield-youtube-thumbnail) |
| [banner-design](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/banner-design) | Создаёт баннеры для социальных сетей, рекламы, главных экранов сайтов и печати, с несколькими вариантами художественного решения и готовыми или сгенерированными визуалами. | 163k | 67.7k | 55 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/banner-design) |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | Генерирует изображения через несколько провайдеров ИИ, поддерживает референсные изображения, соотношения сторон и пакетную генерацию из сохранённых файлов с промптами. Нужен аккаунт во внешнем сервисе. | 28.4k | 35.2k | 41 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/baoyu-image-gen) |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | Создаёт профессиональные инфографики с 21 типом компоновки и 22 визуальными стилями. | 28.4k | 34.6k | 41 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/baoyu-infographic) |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | Создаёт обложки для статей по пяти параметрам (тип, палитра, стиль отрисовки, текст, настроение), комбинируя 11 цветовых палитр и 7 стилей отрисовки. | 28.4k | 33.5k | 40 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/baoyu-cover-image) |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | Анализирует структуру статьи, определяет места, где нужны иллюстрации, и создаёт их по трёхмерному подходу Type × Style × Palette. | 28.4k | 33.3k | 40 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/baoyu-article-illustrator) |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | Создаёт промпты для обложек романов и генерирует изображения с названием и псевдонимом автора, подобранные под жанр и формат платформы. | 9.4k | 20.2k | 32 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/story-cover) |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | Вертикальный постер или изображение для публикации в стиле Moments с сильным визуальным воздействием. | 112k | 3.3k | 23 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/poster-hero) |
| [image-generation](https://clawhub.ai/ivangdavila/skills/image-generation) | Улучшает генерацию и редактирование изображений с помощью ИИ за счёт выбора подходящей модели, более точных промптов и контроля стиля. |  | 13.7k (ClawHub) | 19 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/image-generation) |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | Профессиональная разработка логотипов и знаков бренда, от брифа до файлов для производства. | 9.3k |  | 13 | [Открыть](https://ai-design-skills.linklyai.page/ru/images/logo-design-skill) |

## Видео

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | Создаёт, редактирует и рендерит видео, написанные на HTML: презентационные ролики, объяснительные видео, субтитры, диаграммы и титульные карточки. | 102k | 1.9M | 96 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/hyperframes) |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | Создаёт слайд-шоу на HyperFrames для живых выступлений с пошаговым появлением элементов, горячими точками и режимом докладчика. | 102k | 661k | 90 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/slideshow) |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | Создаёт новое видео в проверенном стиле HyperFrames, например коллажи, финансовые или научно-популярные объяснения. Нужен аккаунт во внешнем сервисе. | 102k | 427k | 89 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/style-sampling) |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Переносит ресурсы Figma, токены бренда и кадры раскадровки в видео HyperFrames. Нужен аккаунт во внешнем сервисе. | 102k | 568k | 88 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/figma) |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | Точка входа в навыки Remotion для создания видео на React. | 9.3k | 1.1M | 81 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/remotion-best-practices) |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Экспортирует видео, статичное изображение или редактируемую временную шкалу Remotion. Нужен аккаунт во внешнем сервисе. | 9.3k | 579k | 78 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/remotion-render) |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Расшифровывает, выводит и анимирует субтитры в видео Remotion. | 9.3k | 575k | 78 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/remotion-captions) |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | Запускает новый видеопроект на базе Remotion. | 9.3k | 575k | 77 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/remotion-create) |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Создаёт обзорные видео из проектов Stitch с помощью Remotion, с плавными переходами, зумом и наложением текста. | 18k | 47.9k | 49 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/remotion) |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | Помогает создавать маркетинговые видео с помощью моделей генерации ИИ, ИИ-аватаров и программных фреймворков, таких как Remotion и Hyperframes. |  | 109k (ClawHub) | 45 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/video) |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Предоставляет правила создания видео программно с помощью Remotion и React, включая анимацию, рендеринг, субтитры, графики и работу с медиа. |  | 24k (ClawHub) | 26 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/remotion-video-toolkit) |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | Создаёт и редактирует видео с помощью OpenMotion, а также разрабатывает играемые браузерные игры с OpenGame. Нужен аккаунт во внешнем сервисе. | 19.8k |  | 22 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/openmotion) |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Короткие анимации и обучающие ролики, созданные по художественной концепции: 36 проверенных стилей, 16 переносимых рецептов и локальный рендеринг. | 8.7k |  | 16 | [Открыть](https://ai-design-skills.linklyai.page/ru/video/huashu-art-motion) |

## Стиль Apple и мобильные интерфейсы

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | Подход Apple к дизайну интерфейсов и плавной, физически естественной анимации, адаптированный для веба. | 65.2k | 378k | 81 | [Открыть](https://ai-design-skills.linklyai.page/ru/apple/apple-design) |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Помогает создавать нативные интерфейсы iOS на SwiftUI в соответствии с Human Interface Guidelines от Apple. | 43.6k | 26.2k | 34 | [Открыть](https://ai-design-skills.linklyai.page/ru/apple/mobile-ios-design) |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | Помогает писать, проверять и рефакторить код SwiftUI для iOS и macOS, охватывая состояние, компоновку, производительность, анимацию и миграцию API. | 4k | 38.4k | 33 | [Открыть](https://ai-design-skills.linklyai.page/ru/apple/swiftui-expert-skill) |
| [mobile-app-ui-design](https://github.com/ceorkm/mobile-app-ui-design) | Помогает создавать продуманные экраны, сценарии и компоненты мобильных приложений, опираясь на проверенные принципы UI/UX для типографики, отступов и цвета. | 706 | 15.5k | 19 | [Открыть](https://ai-design-skills.linklyai.page/ru/apple/mobile-app-ui-design) |
| [ios-hig-design](https://github.com/wondelai/skills/tree/HEAD/ios-hig-design) | Делает интерфейсы iOS нативными и доступными, применяя Apple Human Interface Guidelines к компоновке, навигации, типографике, цвету и элементам управления. | 3.4k | 10.6k | 12 | [Открыть](https://ai-design-skills.linklyai.page/ru/apple/ios-hig-design) |
| [appllama-app-design-skill](https://github.com/appllama/appllama-skills/tree/HEAD/skills/appllama-app-design-skill) | Помогает создавать экраны мобильных приложений на Expo и React Native с нативным ощущением, следуя правилам платформы, навигации и сдержанной анимации. | 6.1k | 7.9k | 11 | [Открыть](https://ai-design-skills.linklyai.page/ru/apple/appllama-app-design-skill) |

## Графики и визуализация данных

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [data-visualization](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/data-visualization) | Помогает выбирать тип диаграммы, писать код визуализации на Python и применять принципы дизайна и доступности для более понятных графиков данных. | 38k | 16.7k | 29 | [Открыть](https://ai-design-skills.linklyai.page/ru/dataviz/data-visualization) |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | Типографика в стиле редакции NYT, поэтапная анимация появления и графики уровня редакционных материалов (линейные, столбчатые или диапазонные). | 112k | 3k | 22 | [Открыть](https://ai-design-skills.linklyai.page/ru/dataviz/frame-data-chart-nyt) |
| [build-dashboard](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/build-dashboard) | Создаёт самодостаточную интерактивную HTML-панель с графиками, фильтрами и сортируемыми таблицами, которую можно открыть прямо в браузере. | 38k | 10.4k | 22 | [Открыть](https://ai-design-skills.linklyai.page/ru/dataviz/build-dashboard) |

## 3D и моделирование

| Навык | Что делает | Звёзды | Установки | Популярность | Просмотр |
| --- | --- | ---: | ---: | ---: | --- |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Настраивает 3D-сцены Godot 4.7: камеры, освещение, окружение, материалы и GridMap, и проверяет их в безголовом режиме на тёмные или невидимые меши. | 15.1k | 22.5k | 37 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/godot-3d-essentials) |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | Проектирует и редактирует 3D CAD-модели: параметрические детали, сборки, механизмы и 2D-профили сечений, написанные на Python с build123d и отображаемые в реальном времени в просмотрщике text-to-cad. | 28.7k | 16.5k | 36 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/cad) |
| [threejs-gltf-loading](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-gltf-loading) | Загружает модели glTF и GLB в three.js с декодерами DRACO, Meshopt и KTX2 и воспроизводит их анимации. | 15.1k | 20.7k | 36 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/threejs-gltf-loading) |
| [threejs-scene-setup](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-scene-setup) | Настраивает простую сцену three.js r187 (import map, камера, рендерер, цикл отрисовки, изменение размера, OrbitControls) и устраняет чёрный холст. | 15.1k | 20.6k | 36 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/threejs-scene-setup) |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | Добавляет в сцены three.js на WebGL или WebGPU анимацию по ключевым кадрам, скелетную анимацию и анимацию морф-целей, процедурное движение и смешивание клипов. | 5.2k | 44.3k | 35 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/threejs-animation) |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Настраивает сцены Three.js на WebGL или WebGPU: туман, камеры, тональную компрессию, цикл анимации, иерархию объектов и трансформации. | 5.2k | 40.9k | 35 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/threejs-fundamentals) |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | Создаёт пользовательские GLSL-шейдеры вершин и фрагментов для three.js: uniform-переменные, varying, инстансинг и узловые материалы TSL на WebGPU. | 5.2k | 38.2k | 34 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/threejs-shaders) |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | Помогает выбирать и настраивать материалы three.js: от материалов без освещения и PBR до toon, точек и линий, а также их аналоги node-материалов WebGPU и TSL. | 5.2k | 37.5k | 33 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/threejs-materials) |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | Настраивает освещение и тени сцен three.js r187: стандартные, физические и материалы без освещения, HDR-освещение окружения и тональную компрессию. | 15.1k | 20.6k | 31 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/threejs-materials-lighting) |
| [img2threejs](https://github.com/img2threejs/img2threejs) | Преобразует эталонные изображения в текстурированные GLB с помощью генератора, очистки в Blender и проверки сходства с моделью-хостом. | 23.2k | 4k | 26 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/img2threejs) |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | Ключевой специалист по моделированию в Blender: режим редактирования, модификаторы, коллекции, точное моделирование и организация сцены. | 7.5k |  | 9 | [Открыть](https://ai-design-skills.linklyai.page/ru/3d/blender) |

<sub>Звёзды и установки обновляются каждую неделю. Последнее обновление: 2026-12-14.</sub>
<!-- LIST:END -->

## Как поддерживается список

Каждую неделю мы ищем навыки по дизайну на skills.sh и ClawHub, читаем `SKILL.md` каждого нового навыка и проверяем, заключается ли его основная задача в создании или улучшении чего-то, на что смотрят люди: UI, слайдов, диаграмм, графиков, изображений, логотипов, анимации, видео, 3D или дизайн-систем. Навыки для инструментов и библиотек учитываются, если они создают сам визуальный результат. Мы не включаем навыки, которые лишь работают с документами офисных приложений через их API без каких-либо указаний по внешнему виду, а также копии навыков, повторно опубликованные под другими аккаунтами. Навыки, которым нужен аккаунт в стороннем сервисе, указываются с пометкой. Мы также просматриваем новые записи вручную и убираем или добавляем навыки в тех случаях, когда правила срабатывают неточно.

Навык также должен реально использоваться. Для навыка с GitHub это означает не менее 500 звёзд у его репозитория и 2 000 установок на skills.sh. Для навыка, доступного только на ClawHub, это не менее 10 000 скачиваний. Мы добавляем не более 4 навыков из одного репозитория и пополняем список несколькими десятками новых навыков каждую неделю.

Количество звёзд относится к репозиторию. Количество установок берётся из каждого реестра отдельно, и мы никогда не суммируем их между реестрами. Внутри каждого раздела навыки отсортированы по популярности, расчёт которой объяснён ниже. Мы обновляем показатели каждую неделю. Файл [data/skills.json](../data/skills.json) содержит все поля для включённых в список навыков, а в [data/candidates.json](../data/candidates.json) перечислены навыки, которые мы проверили, но не включили, с указанием причины.

## Как рассчитывается популярность

Популярность представляет собой оценку от 0 до 100. Она определяет порядок навыков внутри каждого раздела. Для каждого навыка мы берём четыре показателя, переводим каждый из них в процентильный ранг среди навыков в том же разделе и складываем со следующими весами:

```text
популярность = 100 × (0.45 × установки + 0.20 × установки за прошлую неделю + 0.25 × звёзды + 0.10 × свежесть)
```

- Установки: количество установок или скачиваний навыка на skills.sh, ClawHub или SkillHub. Если навык есть более чем в одном реестре, используется наивысший ранг; показатели из разных реестров никогда не суммируются.
- Установки за прошлую неделю: новые установки на skills.sh за прошедшую неделю.
- Звёзды: звёзды на GitHub у репозитория, в котором находится навык.
- Свежесть: 1, если навык обновлялся за последние 30 дней, 0.6 в пределах 90 дней, 0.3 в пределах 180 дней и 0 в остальных случаях.

Каждая составляющая рассчитывается как ранг внутри своего раздела, поэтому сравнивать популярность следует только между навыками из одного раздела.

## Участие в проекте

Чтобы предложить новый навык, пожалуйста, откройте issue со ссылкой на него. Мы просматриваем issues, проверяем предложенные навыки и добавляем те, которые подходят. Пожалуйста, не открывайте pull request для добавления навыка.

Мы приветствуем pull requests, которые исправляют описание или другие сведения о навыке из списка. Таблицы генерируются из [data/skills.json](../data/skills.json), поэтому вносите изменения туда, а не в сами таблицы. Описания пишутся на английском языке и переводятся на остальные языки. Пожалуйста, сначала прочитайте [руководство по участию в проекте](../CONTRIBUTING.md).

## Лицензия

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

В максимальной степени, допускаемой законом, авторы отказались от всех авторских и смежных прав на эту работу. У каждого навыка из списка сохраняется его собственная лицензия.

---

Список поддерживает команда [Linkly Pages](https://pages.linkly.ai), который публикует результаты работы агентов в виде веб-страницы со ссылкой для общего доступа.
