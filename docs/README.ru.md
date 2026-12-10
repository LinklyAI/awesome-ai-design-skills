# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Дизайн-скиллы для Claude Code, Codex, Cursor и других ИИ-агентов от любых авторов, отсортированные по числу установок и обновляемые каждую неделю.

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](../data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](../data/skills.json) [![Updates weekly](https://img.shields.io/badge/updates-weekly-4c6ef5)](#как-поддерживается-список) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](../LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](../CONTRIBUTING.md)

[English](../README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md) | **Русский**

Предоставленный самому себе, агент придает каждой странице одинаковый вид: Inter, фиолетовый градиент, выровненный по центру хиро-блок и три карточки в ряд. Дизайн-скилл представляет собой файл `SKILL.md`, который дает агенту правила, референсы и способ проверять свою работу. Этот список охватывает 11 видов задач, от сайтов и слайдов до диаграмм, видео и 3D. Для каждой записи указаны звезды на GitHub и число установок. Новые скиллы собираются, а цифры обновляются каждую неделю. Правила попадания в список описаны ниже, а скиллы, которые мы проверили, но не включили, перечислены с указанием причин в `data/candidates.json`.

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

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | Навык от Anthropic для создания выразительного и продуманного визуального дизайна при разработке или переработке UI. | 207k | 1.2M |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | Даёт агентам для написания кода художественное направление, референсные изображения и проверку в браузере, чтобы сайты перестали выглядеть сгенерированными ИИ. | 128k | 881k |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Поисковая библиотека стилей интерфейса, цветовых палитр, сочетаний шрифтов и UX-правил для веб- и мобильных приложений. | 162k | 503k |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | Проектирует, критикует, проверяет и доводит до готовности фронтенды, предлагая более 20 команд и проверок на признаки ИИ-дизайна. | 125k | 476k |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | Философия инженерии дизайна Emil Kowalski для доработки интерфейсов, проектирования компонентов, решений по анимации и незаметных деталей, благодаря которым программа ощущается отличной. | 64.4k | 526k |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | Управляет компонентами и проектами shadcn: добавляет, находит, исправляет, отлаживает, стилизует и компонует пользовательский интерфейс, в том числе интерфейсы чата. | 130k | 451k |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | Создаёт пользовательские интерфейсы промышленного качества, доступные и адаптивные. | 124k | 95.9k |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | Создаёт HTML-артефакты из нескольких компонентов с использованием React, Tailwind и shadcn/ui. | 207k | 130k |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | Создаёт высокоточные HTML-прототипы, слайды, анимации и визуализации с экспертной проверкой; всегда сначала предлагает три направления дизайна. | 32.1k | 56.7k |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Учит агентов итеративно создавать веб-сайты с помощью Stitch по автономному циклическому шаблону передачи эстафеты. Нужен аккаунт во внешнем сервисе. | 17.7k | 62.4k |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | Экспертные рекомендации по интеграции и созданию приложений с компонентами shadcn/ui, включая поиск компонентов, установку, настройку и лучшие практики. | 17.7k | 59.8k |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Создаёт и улучшает пользовательский интерфейс на основе кода и ресурсов вашего проекта с использованием справочных материалов Uizze. | 379 | 409k |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | Дорабатывает поверхности и иконки, задавая точные значения радиуса скругления, оптического выравнивания, теней и состояний иконок. | 13.9k | 58.7k |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | Задаёт и проверяет отображение текста: от типографической шкалы и интервалов до функций шрифта, переноса строк, усечения и пунктуации. | 13.9k | 54k |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | Воссоздаёт изображение, скриншот или макет в виде UI-реализации 1:1. | 379 | 153k |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | Дизайнер лендингов, ориентированный на бренд: проводит интервью по айдентике (цвета, типографика, язык форм), затем создаёт и итеративно дорабатывает аккуратную посадочную страницу через…. | 43.4k | 38.1k |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | Генерирует варианты дизайна с помощью ИИ, открывает сравнительную доску, собирает отзывы и выполняет итерации. | 143k |  |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | Создание красивых и доступных пользовательских интерфейсов с помощью компонентов shadcn/ui (построенных на Radix UI + Tailwind), стилизации Tailwind CSS по принципу утилитарных классов и визуальных эффектов на основе canvas… | 162k |  |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | Навык фронтенда от OpenAI, зеркально перенесённый в Open Design, помогает создавать качественные лендинги и интерфейсы приложений со сдержанной композицией. | 112k | 3.5k |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | Улучшает интерфейсы продуктов — панели мониторинга, административные панели и страницы настроек — за счёт визуальной иерархии, токенов, состояний и согласованности дизайн-системы. | 6.1k | 37.3k |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | Создаёт имитации интерфейсов продукта, выглядящие как настоящие, в виде статичных иллюстраций или анимированных демо с курсором для маркетинговых страниц и карточек функций, на React и CSS. | 4.6k | 29.9k |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | Сначала создаёт дизайн веб-сайта в виде изображения, а затем реализует его в коде. | 10k |  |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | Полная система создания лендингов с высокой конверсией: вопросы для брифинга, структура страницы, выбор макета, копирайтинг, ориентированный на конверсию, SEO и строгие правила оформления. | 17.5k |  |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | Составляет промпты для генерации пользовательского интерфейса, в которых сначала задаются дизайн и спецификация. | 10k | 3.1k |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | Навык от OpenAI для создания с нуля новых фронтенд-приложений, дашбордов, игр и визуально ориентированного пользовательского интерфейса. | 8.6k | 534 |

## Ревью и полировка дизайна

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | Навык от Vercel, который проверяет код пользовательского интерфейса на соответствие его Рекомендациям по веб-интерфейсам, включая доступность. | 35.8k | 964k |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | Проверяет экран, сценарий или интерфейс по доступности, вёрстке, текстам, типографике, цвету, визуальной отделке и анимации и выдаёт один отчёт, отсортированный по важности. | 13.9k | 46.7k |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | Принципы инженерии дизайна для придания интерфейсам аккуратного и продуманного вида. | 4.6k | 80.2k |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | Контроль качества глазами дизайнера: находит и исправляет проблемы с визуальным оформлением, интервалами и иерархией; --build проверяет интерфейс во время сборки. | 143k |  |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | Не даёт цветам, компоновке, компонентам и анимации выглядеть типичным образом, характерным для сгенерированного ИИ интерфейса. | 11.2k | 13.6k |

## Дизайн-системы и бренд

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | Оформляет слайды, документы, отчёты и лендинги готовыми или пользовательскими темами. | 207k | 113k |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | Применяет цвета и типографику бренда к любому артефакту; в комплекте фирменный стиль Anthropic в качестве примера. | 207k | 129k |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Создание и расширение полноценных визуальных систем бренда с помощью CLI Higgsfield и встроенных детерминированных локальных инструментов: палитры, SVG-знаки логотипа, типографика, макеты… | 2.2k | 172k |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | Трёхуровневые дизайн-токены, спецификации компонентов и генерация слайдов из проекта UI UX Pro Max. | 162k | 69.6k |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Анализирует проекты Stitch и составляет семантическую дизайн-систему в файлах DESIGN.md. | 17.7k | 72.3k |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Создает масштабируемые дизайн-системы с Tailwind CSS v4, дизайн-токенами, библиотеками компонентов и адаптивными паттернами. | 43.4k | 78.3k |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | Создаёт и проверяет цветовые системы: генерирует палитры, присваивает имена семантическим токенам, конвертирует форматы и измеряет контрастность. | 13.9k | 49.9k |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | Создаёт UX-стратегии, наборы фирменного стиля, визуальные направления, дизайн сайтов и аудиты интерфейсов, а также контракты DESIGN.md, EXPERIENCE.md и BRAND.md. | 56.5k | 29.4k |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Файлы DESIGN.md, извлечённые с сайтов известных брендов; достаточно поместить такой файл в проект, чтобы перенять его внешний вид. | 139k |  |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Создаёт или расширяет токены дизайна и переиспользуемые компоненты приложения Expo, а также проверяет жёстко заданные цвета, отступы и шрифты. | 4.4k | 27.1k |
| [design.md](https://github.com/google-labs-code/design.md) | Открытый формат Google для описания визуальной идентичности агентам для программирования, с линтером и экспортом токенов. | 29.9k |  |

## Анимация и моушн

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Проверяет код анимаций и движения по высокой планке качества, основанной на философии инженерии дизайна Emil Kowalski. | 64.4k | 373k |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | Изучает код анимаций и движения в кодовой базе в роли старшего консультанта по движению, затем формирует приоритизированный аудит и самодостаточные планы реализации для других агентов. | 64.4k | 336k |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | Создаёт анимацию с нуля, принимая решения в том порядке, который определяет, будет ли она выглядеть правильно: нужна ли вообще анимация, её цель, инструмент и другие ключевые выборы. | 64.4k | 288k |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Создаёт анимированные GIF, подогнанные по размеру и проверенные для Slack. | 207k | 88.5k |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | Официальный навык GSAP для основного API: gsap.to(), from(), fromTo(), easing, duration, stagger, defaults и gsap.matchMedia() (адаптивность, prefers-reduced-motion). | 19.8k | 112k |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | Официальный навык GSAP для ScrollTrigger: анимации, связанные с прокруткой, закрепление элементов (pinning), scrub и триггеры. | 19.8k | 107k |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | Официальный навык GSAP для временных шкал: gsap.timeline(), параметр position, вложенность и воспроизведение. | 19.8k | 103k |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | Помогает писать и проверять код с плагинами GSAP: регистрацию плагинов, прокрутку, Flip, Draggable, SVG, работу с текстом и плагины easing. | 19.8k | 99.1k |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | Применяет принципы моушн-дизайна для создания эмоционально выразительных и технически корректных анимаций и переходов. | 4.4k | 34.9k |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | Создаёт анимации в React Native и Expo, которые выполняются в UI-потоке, включая жесты, шторки, переходы между экранами и тактильную отдачу. | 4.4k | 25.7k |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Готовые к продакшену CSS-переходы для веб-приложений. | 6.8k |  |

## Слайды и документы

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | Создаёт, читает и редактирует файлы PowerPoint, включая макеты, шаблоны и заметки докладчика. | 207k | 275k |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Создаёт и редактирует презентации Feishu Slides, включая добавление, удаление, чтение и частичную замену страниц. | 18.4k | 457k |
| [ppt](https://clawhub.ai/zhj7860/ppt) | Превращает текст выступления в минималистичную вертикальную HTML-презентацию в одном файле. |  | 10.7k (ClawHub) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Создаёт редактируемые презентации PPTX, восстанавливает визуал слайдов, заполняет нативные шаблоны и улучшает готовые файлы PPTX. | 83.7k | 27k |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | Помогает создавать, проверять и редактировать презентации PowerPoint с надёжной версткой, шаблонами, плейсхолдерами, заметками, диаграммами и визуальной проверкой. |  | 58.8k (ClawHub) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Создаёт веб-презентации в одном HTML-файле с горизонтальным листанием, фоном на WebGL, режимом докладчика и заметками, в стилях журнала или швейцарском. | 31.2k | 30.2k |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Рабочий процесс создания презентаций с помощью ИИ для генерации редактируемых презентаций PPTX и слайдов, воссоздания визуального оформления страниц и создания пригодных для повторного использования рабочих пространств Brand/Style/Layout/Deck. | 83.7k |  |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | Создаёт и демонстрирует веб-презентации для разработчиков в Slidev с использованием Markdown, компонентов Vue, подсветки кода, анимаций и интерактивных функций. | 49.8k | 14.8k |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Слайды уровня Apple Keynote, по одной карточке на экран, с навигацией стрелками влево и вправо на клавиатуре. | 112k | 3.2k |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | Создаёт статические HTML-презентации с 36 темами, макетами и анимациями, с навигацией с клавиатуры и режимом докладчика. | 9.4k | 22.3k |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Создаёт HTML-презентации в одном файле с фоном на WebGL и режимом докладчика в двух стилях: электронный журнал/электронные чернила (с засечками, тёплые тона) и Swiss International (без засечек, сетка). | 31.2k |  |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Создаёт эффектные HTML-презентации с богатой анимацией с нуля или путём конвертации файлов PowerPoint. | 34.3k |  |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | Создание профессиональных статичных HTML-презентаций во множестве стилей, макетов и анимаций, полностью управляемых шаблонами. | 9.4k |  |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | Создаёт HTML-презентации на основе reveal.js с пошаговыми анимациями, заметками докладчика, подсветкой кода и темами. | 611 | 21.3k |

## Диаграммы

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | Создаёт проверенные диаграммы архитектуры, последовательностей, ERD и временных шкал в виде автономного HTML и анализирует связность модулей репозитория. | 107k | 203k |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | Создаёт и редактирует файлы JSON Canvas (.canvas) с узлами, рёбрами, группами и связями. | 57.8k | 82.9k |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | Создаёт фирменные диаграммы архитектуры, дельта-диаграммы архитектуры, диаграммы текущего состояния ИТ, блок-схемы, диаграммы последовательности, диаграммы состояний, ER-диаграммы и модели данных, диаграммы шагов, временные линии, git-графы, swimlane-диаграммы и квадранты. | 81.3k | 43.5k |
| [anatomy](https://github.com/wheresryan22/anatomy) | Создаёт детализированные интерактивные изометрические SVG-иллюстрации реальных механизмов, которые объясняют техническую идею через работу их деталей. | 31.1k | 45.3k |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | Создаёт диаграммы Excalidraw, например блок-схемы, интеллект-карты и схемы архитектуры, по описаниям на естественном языке в виде файлов .excalidraw. | 42k | 35.4k |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | Генерирует и редактирует диаграммы через сервер mcp-diagram-generator. |  | 32.6k (ClawHub) |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | Создаёт и редактирует диаграммы draw.io/diagrams.net в виде редактируемых файлов `.drawio`. | 11.2k | 9.5k |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | Создаёт точные технические диаграммы в SVG, экспортирует их в PNG или автономный HTML и превращает поддерживаемые семантические SVG в анимацию GIF. | 12.2k |  |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | Создаёт статичный интерактивный обзор pull request на D3 с четырьмя переключаемыми канвас-представлениями для ориентации ревьюера. | 774 | 29.2k |

## Изображения, постеры и логотипы

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | Создает плакаты и визуальные работы в формате PNG или PDF на основе письменной дизайн-концепции. | 207k | 151k |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | Создаёт алгоритмическое искусство с помощью p5.js, случайных чисел с заданным зерном и интерактивных параметров. | 207k | 105k |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Создаёт изображения товаров брендового качества за счёт улучшения промптов для фотосессии продуктов Higgsfield на GPT Image 2 / gpt_image_2. Нужен аккаунт во внешнем сервисе. | 2.2k | 265k |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Создаёт миниатюры YouTube и обложки для вертикальных видео с высокой кликабельностью через Higgsfield CLI. Нужен аккаунт во внешнем сервисе. | 2.2k | 170k |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | Генерирует изображения через несколько провайдеров ИИ, поддерживает референсные изображения, соотношения сторон и пакетную генерацию из сохранённых файлов с промптами. Нужен аккаунт во внешнем сервисе. | 28.3k | 35.2k |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | Создаёт профессиональные инфографики с 21 типом компоновки и 22 визуальными стилями. | 28.3k | 34.5k |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | Создаёт обложки для статей по пяти параметрам (тип, палитра, стиль отрисовки, текст, настроение), комбинируя 11 цветовых палитр и 7 стилей отрисовки. | 28.3k | 33.4k |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | Анализирует структуру статьи, определяет места, где нужны иллюстрации, и создаёт их по трёхмерному подходу Type × Style × Palette. | 28.3k | 33.2k |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | Вертикальный постер или изображение для публикации в стиле Moments с сильным визуальным воздействием. | 112k | 3.3k |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | Создаёт промпты для обложек романов и генерирует изображения с названием и псевдонимом автора, подобранные под жанр и формат платформы. | 9.3k | 19.9k |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | Профессиональная разработка логотипов и знаков бренда, от брифа до файлов для производства. | 9k |  |

## Видео

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | Создаёт, редактирует и рендерит видео, написанные на HTML: презентационные ролики, объяснительные видео, субтитры, диаграммы и титульные карточки. | 98.3k | 1.9M |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | Создаёт слайд-шоу на HyperFrames для живых выступлений с пошаговым появлением элементов, горячими точками и режимом докладчика. | 98.3k | 646k |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Переносит ресурсы Figma, токены бренда и кадры раскадровки в видео HyperFrames. Нужен аккаунт во внешнем сервисе. | 98.3k | 556k |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | Создаёт новое видео в проверенном стиле HyperFrames, например коллажи, финансовые или научно-популярные объяснения. Нужен аккаунт во внешнем сервисе. | 98.3k | 388k |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | Точка входа в навыки Remotion для создания видео на React. | 9.1k | 1M |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Экспортирует видео, статичное изображение или редактируемую временную шкалу Remotion. Нужен аккаунт во внешнем сервисе. | 9.1k | 554k |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Расшифровывает, выводит и анимирует субтитры в видео Remotion. | 9.1k | 550k |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | Запускает новый видеопроект на базе Remotion. | 9.1k | 550k |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | Помогает создавать маркетинговые видео с помощью моделей генерации ИИ, ИИ-аватаров и программных фреймворков, таких как Remotion и Hyperframes. |  | 109k (ClawHub) |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Создаёт обзорные видео из проектов Stitch с помощью Remotion, с плавными переходами, зумом и наложением текста. | 17.7k | 47.2k |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | Создаёт и редактирует видео с помощью OpenMotion, а также разрабатывает играемые браузерные игры с OpenGame. Нужен аккаунт во внешнем сервисе. | 19.5k |  |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Предоставляет правила создания видео программно с помощью Remotion и React, включая анимацию, рендеринг, субтитры, графики и работу с медиа. |  | 23.9k (ClawHub) |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Короткие анимации и обучающие ролики, созданные по художественной концепции: 36 проверенных стилей, 16 переносимых рецептов и локальный рендеринг. | 8.5k |  |

## Стиль Apple и мобильные интерфейсы

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | Подход Apple к дизайну интерфейсов и плавной, физически естественной анимации, адаптированный для веба. | 64.4k | 370k |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | Помогает писать, проверять и рефакторить код SwiftUI для iOS и macOS, охватывая состояние, компоновку, производительность, анимацию и миграцию API. | 4k | 38.2k |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Помогает создавать нативные интерфейсы iOS на SwiftUI в соответствии с Human Interface Guidelines от Apple. | 43.4k | 26.1k |

## Графики и визуализация данных

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | Типографика в стиле редакции NYT, поэтапная анимация появления и графики уровня редакционных материалов (линейные, столбчатые или диапазонные). | 112k | 3k |

## 3D и моделирование

| Навык | Что делает | Звёзды | Установки |
| --- | --- | ---: | ---: |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | Проектирует и редактирует 3D CAD-модели: параметрические детали, сборки, механизмы и 2D-профили сечений, написанные на Python с build123d и отображаемые в реальном времени в просмотрщике text-to-cad. | 28.4k | 16.4k |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | Добавляет в сцены three.js на WebGL или WebGPU анимацию по ключевым кадрам, скелетную анимацию и анимацию морф-целей, процедурное движение и смешивание клипов. | 5.1k | 41k |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Настраивает сцены Three.js на WebGL или WebGPU: туман, камеры, тональную компрессию, цикл анимации, иерархию объектов и трансформации. | 5.1k | 37.6k |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Настраивает 3D-сцены Godot 4.7: камеры, освещение, окружение, материалы и GridMap, и проверяет их в безголовом режиме на тёмные или невидимые меши. | 14.3k | 20.9k |
| [img2threejs](https://github.com/img2threejs/img2threejs) | Преобразует эталонные изображения в текстурированные GLB с помощью генератора, очистки в Blender и проверки сходства с моделью-хостом. | 23k | 3.9k |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | Настраивает освещение и тени сцен three.js r187: стандартные, физические и материалы без освещения, HDR-освещение окружения и тональную компрессию. | 14.3k | 19.2k |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | Создаёт пользовательские GLSL-шейдеры вершин и фрагментов для three.js: uniform-переменные, varying, инстансинг и узловые материалы TSL на WebGPU. | 5.1k | 35.1k |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | Помогает выбирать и настраивать материалы three.js: от материалов без освещения и PBR до toon, точек и линий, а также их аналоги node-материалов WebGPU и TSL. | 5.1k | 34.4k |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | Ключевой специалист по моделированию в Blender: режим редактирования, модификаторы, коллекции, точное моделирование и организация сцены. | 6.6k |  |

<sub>Звёзды и установки обновляются каждую неделю. Последнее обновление: 2026-12-10.</sub>
<!-- LIST:END -->

## Как поддерживается список

Раз в неделю скрипт ищет навыки на [skills.sh](https://skills.sh) и [ClawHub](https://clawhub.ai) по запросам, связанным с дизайном, читает файл `SKILL.md` каждого нового навыка и с помощью модели-классификатора проверяет, заключается ли его основная задача в создании или улучшении визуального результата (интерфейсов, слайдов, диаграмм, графиков, изображений, логотипов, анимации, видео, 3D или дизайн-систем). Навыки для инструментов и библиотек учитываются, если на выходе получается сам визуальный результат. Навыки, которые просто работают с документами офисных приложений через API, создавая или редактируя слайды и документы без правил оформления, в список не попадают. Копии навыков, повторно опубликованные под другими аккаунтами, также отсеиваются. Навыки, для которых нужен аккаунт во внешнем сервисе, добавляются в список с отдельной пометкой.

Для попадания в список навыком должны реально пользоваться. Навыку с GitHub нужно минимум 500 звезд у репозитория и 2 000 установок на skills.sh. Навыку, опубликованному только на ClawHub, нужно минимум 10 000 скачиваний. От одного репозитория в список попадает не больше 4 навыков, а еженедельно добавляется по несколько десятков новых позиций.

Число звезд относится к репозиторию целиком. Статистика установок берется из каждого реестра отдельно и между реестрами не суммируется. Внутри каждого раздела навыки отсортированы по оценке, которая учитывает общее число установок, установки за последнюю неделю, звезды и давность последнего обновления. Данные обновляются раз в неделю. В файле [data/skills.json](../data/skills.json) хранятся все поля для включенных навыков, а в [data/candidates.json](../data/candidates.json) перечислены проверенные, но не вошедшие в список навыки с указанием причины.

## Участие в проекте

Предложить навык можно через issue или pull request. Мейнтейнер может добавить навык, который пропустили автоматические правила.

Списки между маркерами генерируются автоматически, поэтому вместо правки сгенерированного блока редактируйте [data/skills.json](../data/skills.json) или откройте issue. Текст за пределами маркеров можно править напрямую. Описания пишутся на английском языке, а переводы генерируются автоматически. Перед открытием pull request прочитайте [руководство по участию](../CONTRIBUTING.md).

## Лицензия

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

В максимальной степени, допускаемой законом, авторы отказались от всех авторских и смежных прав на эту работу. У каждого навыка из списка сохраняется его собственная лицензия.

---

Список поддерживает команда [Linkly Pages](https://pages.linkly.ai), который публикует результаты работы агентов в виде веб-страницы со ссылкой для общего доступа.
