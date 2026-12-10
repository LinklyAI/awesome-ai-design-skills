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

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | Навык от Anthropic для создания выразительного и продуманного визуального дизайна при разработке или переработке UI. | 207k | 1.2M | 90 |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | Даёт агентам для написания кода художественное направление, референсные изображения и проверку в браузере, чтобы сайты перестали выглядеть сгенерированными ИИ. | 128k | 881k | 86 |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Поисковая библиотека стилей интерфейса, цветовых палитр, сочетаний шрифтов и UX-правил для веб- и мобильных приложений. | 162k | 503k | 85 |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | Проектирует, критикует, проверяет и доводит до готовности фронтенды, предлагая более 20 команд и проверок на признаки ИИ-дизайна. | 125k | 476k | 85 |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | Философия инженерии дизайна Emil Kowalski для доработки интерфейсов, проектирования компонентов, решений по анимации и незаметных деталей, благодаря которым программа ощущается отличной. | 64.4k | 526k | 83 |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | Управляет компонентами и проектами shadcn: добавляет, находит, исправляет, отлаживает, стилизует и компонует пользовательский интерфейс, в том числе интерфейсы чата. | 130k | 451k | 70 |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | Создаёт пользовательские интерфейсы промышленного качества, доступные и адаптивные. | 124k | 95.9k | 65 |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | Создаёт HTML-артефакты из нескольких компонентов с использованием React, Tailwind и shadcn/ui. | 207k | 130k | 63 |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | Создаёт высокоточные HTML-прототипы, слайды, анимации и визуализации с экспертной проверкой; всегда сначала предлагает три направления дизайна. | 32.1k | 56.7k | 49 |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Учит агентов итеративно создавать веб-сайты с помощью Stitch по автономному циклическому шаблону передачи эстафеты. Нужен аккаунт во внешнем сервисе. | 17.7k | 62.4k | 46 |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | Экспертные рекомендации по интеграции и созданию приложений с компонентами shadcn/ui, включая поиск компонентов, установку, настройку и лучшие практики. | 17.7k | 59.8k | 45 |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Создаёт и улучшает пользовательский интерфейс на основе кода и ресурсов вашего проекта с использованием справочных материалов Uizze. | 379 | 409k | 45 |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | Дорабатывает поверхности и иконки, задавая точные значения радиуса скругления, оптического выравнивания, теней и состояний иконок. | 13.9k | 58.7k | 41 |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | Задаёт и проверяет отображение текста: от типографической шкалы и интервалов до функций шрифта, переноса строк, усечения и пунктуации. | 13.9k | 54k | 40 |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | Воссоздаёт изображение, скриншот или макет в виде UI-реализации 1:1. | 379 | 153k | 39 |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | Дизайнер лендингов, ориентированный на бренд: проводит интервью по айдентике (цвета, типографика, язык форм), затем создаёт и итеративно дорабатывает аккуратную посадочную страницу через…. | 43.4k | 38.1k | 37 |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | Генерирует варианты дизайна с помощью ИИ, открывает сравнительную доску, собирает отзывы и выполняет итерации. | 143k |  | 32 |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | Создание красивых и доступных пользовательских интерфейсов с помощью компонентов shadcn/ui (построенных на Radix UI + Tailwind), стилизации Tailwind CSS по принципу утилитарных классов и визуальных эффектов на основе canvas… | 162k |  | 29 |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | Навык фронтенда от OpenAI, зеркально перенесённый в Open Design, помогает создавать качественные лендинги и интерфейсы приложений со сдержанной композицией. | 112k | 3.5k | 27 |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | Улучшает интерфейсы продуктов — панели мониторинга, административные панели и страницы настроек — за счёт визуальной иерархии, токенов, состояний и согласованности дизайн-системы. | 6.1k | 37.3k | 24 |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | Создаёт имитации интерфейсов продукта, выглядящие как настоящие, в виде статичных иллюстраций или анимированных демо с курсором для маркетинговых страниц и карточек функций, на React и CSS. | 4.6k | 29.9k | 21 |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | Сначала создаёт дизайн веб-сайта в виде изображения, а затем реализует его в коде. | 10k |  | 18 |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | Полная система создания лендингов с высокой конверсией: вопросы для брифинга, структура страницы, выбор макета, копирайтинг, ориентированный на конверсию, SEO и строгие правила оформления. | 17.5k |  | 16 |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | Составляет промпты для генерации пользовательского интерфейса, в которых сначала задаются дизайн и спецификация. | 10k | 3.1k | 12 |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | Навык от OpenAI для создания с нуля новых фронтенд-приложений, дашбордов, игр и визуально ориентированного пользовательского интерфейса. | 8.6k | 534 | 6 |

## Ревью и полировка дизайна

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | Навык от Vercel, который проверяет код пользовательского интерфейса на соответствие его Рекомендациям по веб-интерфейсам, включая доступность. | 35.8k | 964k | 80 |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | Проверяет экран, сценарий или интерфейс по доступности, вёрстке, текстам, типографике, цвету, визуальной отделке и анимации и выдаёт один отчёт, отсортированный по важности. | 13.9k | 46.7k | 39 |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | Принципы инженерии дизайна для придания интерфейсам аккуратного и продуманного вида. | 4.6k | 80.2k | 36 |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | Контроль качества глазами дизайнера: находит и исправляет проблемы с визуальным оформлением, интервалами и иерархией; --build проверяет интерфейс во время сборки. | 143k |  | 32 |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | Не даёт цветам, компоновке, компонентам и анимации выглядеть типичным образом, характерным для сгенерированного ИИ интерфейса. | 11.2k | 13.6k | 22 |

## Дизайн-системы и бренд

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | Оформляет слайды, документы, отчёты и лендинги готовыми или пользовательскими темами. | 207k | 113k | 62 |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | Применяет цвета и типографику бренда к любому артефакту; в комплекте фирменный стиль Anthropic в качестве примера. | 207k | 129k | 61 |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Создание и расширение полноценных визуальных систем бренда с помощью CLI Higgsfield и встроенных детерминированных локальных инструментов: палитры, SVG-знаки логотипа, типографика, макеты… | 2.2k | 172k | 51 |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | Трёхуровневые дизайн-токены, спецификации компонентов и генерация слайдов из проекта UI UX Pro Max. | 162k | 69.6k | 50 |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Анализирует проекты Stitch и составляет семантическую дизайн-систему в файлах DESIGN.md. | 17.7k | 72.3k | 48 |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Создает масштабируемые дизайн-системы с Tailwind CSS v4, дизайн-токенами, библиотеками компонентов и адаптивными паттернами. | 43.4k | 78.3k | 45 |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | Создаёт и проверяет цветовые системы: генерирует палитры, присваивает имена семантическим токенам, конвертирует форматы и измеряет контрастность. | 13.9k | 49.9k | 40 |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | Создаёт UX-стратегии, наборы фирменного стиля, визуальные направления, дизайн сайтов и аудиты интерфейсов, а также контракты DESIGN.md, EXPERIENCE.md и BRAND.md. | 56.5k | 29.4k | 37 |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Файлы DESIGN.md, извлечённые с сайтов известных брендов; достаточно поместить такой файл в проект, чтобы перенять его внешний вид. | 139k |  | 32 |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Создаёт или расширяет токены дизайна и переиспользуемые компоненты приложения Expo, а также проверяет жёстко заданные цвета, отступы и шрифты. | 4.4k | 27.1k | 22 |
| [design.md](https://github.com/google-labs-code/design.md) | Открытый формат Google для описания визуальной идентичности агентам для программирования, с линтером и экспортом токенов. | 29.9k |  | 14 |

## Анимация и моушн

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Проверяет код анимаций и движения по высокой планке качества, основанной на философии инженерии дизайна Emil Kowalski. | 64.4k | 373k | 78 |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | Изучает код анимаций и движения в кодовой базе в роли старшего консультанта по движению, затем формирует приоритизированный аудит и самодостаточные планы реализации для других агентов. | 64.4k | 336k | 76 |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | Создаёт анимацию с нуля, принимая решения в том порядке, который определяет, будет ли она выглядеть правильно: нужна ли вообще анимация, её цель, инструмент и другие ключевые выборы. | 64.4k | 288k | 76 |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Создаёт анимированные GIF, подогнанные по размеру и проверенные для Slack. | 207k | 88.5k | 57 |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | Официальный навык GSAP для основного API: gsap.to(), from(), fromTo(), easing, duration, stagger, defaults и gsap.matchMedia() (адаптивность, prefers-reduced-motion). | 19.8k | 112k | 51 |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | Официальный навык GSAP для ScrollTrigger: анимации, связанные с прокруткой, закрепление элементов (pinning), scrub и триггеры. | 19.8k | 107k | 50 |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | Официальный навык GSAP для временных шкал: gsap.timeline(), параметр position, вложенность и воспроизведение. | 19.8k | 103k | 49 |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | Помогает писать и проверять код с плагинами GSAP: регистрацию плагинов, прокрутку, Flip, Draggable, SVG, работу с текстом и плагины easing. | 19.8k | 99.1k | 39 |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | Применяет принципы моушн-дизайна для создания эмоционально выразительных и технически корректных анимаций и переходов. | 4.4k | 34.9k | 27 |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | Создаёт анимации в React Native и Expo, которые выполняются в UI-потоке, включая жесты, шторки, переходы между экранами и тактильную отдачу. | 4.4k | 25.7k | 21 |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Готовые к продакшену CSS-переходы для веб-приложений. | 6.8k |  | 15 |

## Слайды и документы

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | Создаёт, читает и редактирует файлы PowerPoint, включая макеты, шаблоны и заметки докладчика. | 207k | 275k | 78 |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Создаёт и редактирует презентации Feishu Slides, включая добавление, удаление, чтение и частичную замену страниц. | 18.4k | 457k | 56 |
| [ppt](https://clawhub.ai/zhj7860/ppt) | Превращает текст выступления в минималистичную вертикальную HTML-презентацию в одном файле. |  | 10.7k (ClawHub) | 55 |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Создаёт редактируемые презентации PPTX, восстанавливает визуал слайдов, заполняет нативные шаблоны и улучшает готовые файлы PPTX. | 83.7k | 27k | 38 |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | Помогает создавать, проверять и редактировать презентации PowerPoint с надёжной версткой, шаблонами, плейсхолдерами, заметками, диаграммами и визуальной проверкой. |  | 58.8k (ClawHub) | 36 |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Создаёт веб-презентации в одном HTML-файле с горизонтальным листанием, фоном на WebGL, режимом докладчика и заметками, в стилях журнала или швейцарском. | 31.2k | 30.2k | 32 |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Рабочий процесс создания презентаций с помощью ИИ для генерации редактируемых презентаций PPTX и слайдов, воссоздания визуального оформления страниц и создания пригодных для повторного использования рабочих пространств Brand/Style/Layout/Deck. | 83.7k |  | 29 |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | Создаёт и демонстрирует веб-презентации для разработчиков в Slidev с использованием Markdown, компонентов Vue, подсветки кода, анимаций и интерактивных функций. | 49.8k | 14.8k | 27 |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Слайды уровня Apple Keynote, по одной карточке на экран, с навигацией стрелками влево и вправо на клавиатуре. | 112k | 3.2k | 23 |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | Создаёт статические HTML-презентации с 36 темами, макетами и анимациями, с навигацией с клавиатуры и режимом докладчика. | 9.4k | 22.3k | 21 |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Создаёт HTML-презентации в одном файле с фоном на WebGL и режимом докладчика в двух стилях: электронный журнал/электронные чернила (с засечками, тёплые тона) и Swiss International (без засечек, сетка). | 31.2k |  | 20 |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Создаёт эффектные HTML-презентации с богатой анимацией с нуля или путём конвертации файлов PowerPoint. | 34.3k |  | 15 |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | Создание профессиональных статичных HTML-презентаций во множестве стилей, макетов и анимаций, полностью управляемых шаблонами. | 9.4k |  | 13 |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | Создаёт HTML-презентации на основе reveal.js с пошаговыми анимациями, заметками докладчика, подсветкой кода и темами. | 611 | 21.3k | 8 |

## Диаграммы

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | Создаёт проверенные диаграммы архитектуры, последовательностей, ERD и временных шкал в виде автономного HTML и анализирует связность модулей репозитория. | 107k | 203k | 63 |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | Создаёт и редактирует файлы JSON Canvas (.canvas) с узлами, рёбрами, группами и связями. | 57.8k | 82.9k | 54 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | Создаёт фирменные диаграммы архитектуры, дельта-диаграммы архитектуры, диаграммы текущего состояния ИТ, блок-схемы, диаграммы последовательности, диаграммы состояний, ER-диаграммы и модели данных, диаграммы шагов, временные линии, git-графы, swimlane-диаграммы и квадранты. | 81.3k | 43.5k | 47 |
| [anatomy](https://github.com/wheresryan22/anatomy) | Создаёт детализированные интерактивные изометрические SVG-иллюстрации реальных механизмов, которые объясняют техническую идею через работу их деталей. | 31.1k | 45.3k | 39 |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | Создаёт диаграммы Excalidraw, например блок-схемы, интеллект-карты и схемы архитектуры, по описаниям на естественном языке в виде файлов .excalidraw. | 42k | 35.4k | 34 |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | Генерирует и редактирует диаграммы через сервер mcp-diagram-generator. |  | 32.6k (ClawHub) | 30 |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | Создаёт и редактирует диаграммы draw.io/diagrams.net в виде редактируемых файлов `.drawio`. | 11.2k | 9.5k | 22 |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | Создаёт точные технические диаграммы в SVG, экспортирует их в PNG или автономный HTML и превращает поддерживаемые семантические SVG в анимацию GIF. | 12.2k |  | 18 |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | Создаёт статичный интерактивный обзор pull request на D3 с четырьмя переключаемыми канвас-представлениями для ориентации ревьюера. | 774 | 29.2k | 11 |

## Изображения, постеры и логотипы

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | Создает плакаты и визуальные работы в формате PNG или PDF на основе письменной дизайн-концепции. | 207k | 151k | 64 |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | Создаёт алгоритмическое искусство с помощью p5.js, случайных чисел с заданным зерном и интерактивных параметров. | 207k | 105k | 60 |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Создаёт изображения товаров брендового качества за счёт улучшения промптов для фотосессии продуктов Higgsfield на GPT Image 2 / gpt_image_2. Нужен аккаунт во внешнем сервисе. | 2.2k | 265k | 53 |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Создаёт миниатюры YouTube и обложки для вертикальных видео с высокой кликабельностью через Higgsfield CLI. Нужен аккаунт во внешнем сервисе. | 2.2k | 170k | 52 |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | Генерирует изображения через несколько провайдеров ИИ, поддерживает референсные изображения, соотношения сторон и пакетную генерацию из сохранённых файлов с промптами. Нужен аккаунт во внешнем сервисе. | 28.3k | 35.2k | 35 |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | Создаёт профессиональные инфографики с 21 типом компоновки и 22 визуальными стилями. | 28.3k | 34.5k | 33 |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | Создаёт обложки для статей по пяти параметрам (тип, палитра, стиль отрисовки, текст, настроение), комбинируя 11 цветовых палитр и 7 стилей отрисовки. | 28.3k | 33.4k | 32 |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | Анализирует структуру статьи, определяет места, где нужны иллюстрации, и создаёт их по трёхмерному подходу Type × Style × Palette. | 28.3k | 33.2k | 32 |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | Вертикальный постер или изображение для публикации в стиле Moments с сильным визуальным воздействием. | 112k | 3.3k | 23 |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | Создаёт промпты для обложек романов и генерирует изображения с названием и псевдонимом автора, подобранные под жанр и формат платформы. | 9.3k | 19.9k | 23 |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | Профессиональная разработка логотипов и знаков бренда, от брифа до файлов для производства. | 9k |  | 12 |

## Видео

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | Создаёт, редактирует и рендерит видео, написанные на HTML: презентационные ролики, объяснительные видео, субтитры, диаграммы и титульные карточки. | 98.3k | 1.9M | 95 |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | Создаёт слайд-шоу на HyperFrames для живых выступлений с пошаговым появлением элементов, горячими точками и режимом докладчика. | 98.3k | 646k | 89 |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Переносит ресурсы Figma, токены бренда и кадры раскадровки в видео HyperFrames. Нужен аккаунт во внешнем сервисе. | 98.3k | 556k | 88 |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | Создаёт новое видео в проверенном стиле HyperFrames, например коллажи, финансовые или научно-популярные объяснения. Нужен аккаунт во внешнем сервисе. | 98.3k | 388k | 86 |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | Точка входа в навыки Remotion для создания видео на React. | 9.1k | 1M | 80 |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Экспортирует видео, статичное изображение или редактируемую временную шкалу Remotion. Нужен аккаунт во внешнем сервисе. | 9.1k | 554k | 76 |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Расшифровывает, выводит и анимирует субтитры в видео Remotion. | 9.1k | 550k | 76 |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | Запускает новый видеопроект на базе Remotion. | 9.1k | 550k | 75 |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | Помогает создавать маркетинговые видео с помощью моделей генерации ИИ, ИИ-аватаров и программных фреймворков, таких как Remotion и Hyperframes. |  | 109k (ClawHub) | 45 |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Создаёт обзорные видео из проектов Stitch с помощью Remotion, с плавными переходами, зумом и наложением текста. | 17.7k | 47.2k | 42 |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | Создаёт и редактирует видео с помощью OpenMotion, а также разрабатывает играемые браузерные игры с OpenGame. Нужен аккаунт во внешнем сервисе. | 19.5k |  | 21 |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Предоставляет правила создания видео программно с помощью Remotion и React, включая анимацию, рендеринг, субтитры, графики и работу с медиа. |  | 23.9k (ClawHub) | 18 |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Короткие анимации и обучающие ролики, созданные по художественной концепции: 36 проверенных стилей, 16 переносимых рецептов и локальный рендеринг. | 8.5k |  | 15 |

## Стиль Apple и мобильные интерфейсы

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | Подход Apple к дизайну интерфейсов и плавной, физически естественной анимации, адаптированный для веба. | 64.4k | 370k | 78 |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | Помогает писать, проверять и рефакторить код SwiftUI для iOS и macOS, охватывая состояние, компоновку, производительность, анимацию и миграцию API. | 4k | 38.2k | 26 |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Помогает создавать нативные интерфейсы iOS на SwiftUI в соответствии с Human Interface Guidelines от Apple. | 43.4k | 26.1k | 25 |

## Графики и визуализация данных

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | Типографика в стиле редакции NYT, поэтапная анимация появления и графики уровня редакционных материалов (линейные, столбчатые или диапазонные). | 112k | 3k | 22 |

## 3D и моделирование

| Навык | Что делает | Звёзды | Установки | Популярность |
| --- | --- | ---: | ---: | ---: |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | Проектирует и редактирует 3D CAD-модели: параметрические детали, сборки, механизмы и 2D-профили сечений, написанные на Python с build123d и отображаемые в реальном времени в просмотрщике text-to-cad. | 28.4k | 16.4k | 29 |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | Добавляет в сцены three.js на WebGL или WebGPU анимацию по ключевым кадрам, скелетную анимацию и анимацию морф-целей, процедурное движение и смешивание клипов. | 5.1k | 41k | 28 |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Настраивает сцены Three.js на WebGL или WebGPU: туман, камеры, тональную компрессию, цикл анимации, иерархию объектов и трансформации. | 5.1k | 37.6k | 27 |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Настраивает 3D-сцены Godot 4.7: камеры, освещение, окружение, материалы и GridMap, и проверяет их в безголовом режиме на тёмные или невидимые меши. | 14.3k | 20.9k | 27 |
| [img2threejs](https://github.com/img2threejs/img2threejs) | Преобразует эталонные изображения в текстурированные GLB с помощью генератора, очистки в Blender и проверки сходства с моделью-хостом. | 23k | 3.9k | 26 |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | Настраивает освещение и тени сцен three.js r187: стандартные, физические и материалы без освещения, HDR-освещение окружения и тональную компрессию. | 14.3k | 19.2k | 26 |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | Создаёт пользовательские GLSL-шейдеры вершин и фрагментов для three.js: uniform-переменные, varying, инстансинг и узловые материалы TSL на WebGPU. | 5.1k | 35.1k | 25 |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | Помогает выбирать и настраивать материалы three.js: от материалов без освещения и PBR до toon, точек и линий, а также их аналоги node-материалов WebGPU и TSL. | 5.1k | 34.4k | 24 |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | Ключевой специалист по моделированию в Blender: режим редактирования, модификаторы, коллекции, точное моделирование и организация сцены. | 6.6k |  | 8 |

<sub>Звёзды и установки обновляются каждую неделю. Последнее обновление: 2026-12-10.</sub>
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
