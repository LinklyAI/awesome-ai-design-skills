# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Encuentra la skill de diseño que necesitas para Claude Code, Codex o Cursor. Prueba una demo antes de instalarla.

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](../data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](../data/skills.json) [![Updates weekly](https://img.shields.io/badge/updates-weekly-4c6ef5)](#cómo-se-mantiene-esta-lista) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](../LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](../CONTRIBUTING.md)

[English](../README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | **Español** | [Français](README.fr.md) | [Русский](README.ru.md)

Cambia el estilo de una [página de destino](https://ai-design-skills.linklyai.page/frontend/frontend-design), recorre una [presentación](https://ai-design-skills.linklyai.page/slides/frontend-slides) o ajusta el acabado de un [modelo 3D](https://ai-design-skills.linklyai.page/3d/threejs-materials). Cada demo incluye un ejemplo de prompt y el comando de instalación.

Entre decenas de miles de skills, seleccionamos unas pocas por categoría mediante filtros automáticos y revisión humana. La lista abarca 11 categorías de diseño, desde sitios web y presentaciones hasta diagramas, vídeos y 3D. La actualizamos cada semana.

**[Explora las demos interactivas](https://ai-design-skills.linklyai.page/)**

## Cómo instalar una skill

La mayoría se instala con la [CLI de skills](https://github.com/vercel-labs/skills), que funciona con Claude Code, Codex, Cursor, OpenCode y otros agentes:

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

También puedes copiar la carpeta de la skill en `~/.claude/skills/` para Claude Code, o en el directorio de skills de tu agente.

<!-- LIST:START -->
## Contenido

- [Sitios web e interfaces frontend](#sitios-web-e-interfaces-frontend)
- [Revisión y pulido de diseño](#revisión-y-pulido-de-diseño)
- [Sistemas de diseño y marca](#sistemas-de-diseño-y-marca)
- [Animación y movimiento](#animación-y-movimiento)
- [Diapositivas y documentos](#diapositivas-y-documentos)
- [Diagramas](#diagramas)
- [Imágenes, pósteres y logotipos](#imágenes-pósteres-y-logotipos)
- [Vídeo](#vídeo)
- [Estilo Apple e interfaces móviles](#estilo-apple-e-interfaces-móviles)
- [Gráficos y visualización de datos](#gráficos-y-visualización-de-datos)
- [3D y modelado](#3d-y-modelado)

## Sitios web e interfaces frontend

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | Habilidad de Anthropic para un diseño visual distintivo e intencionado al crear o rediseñar una interfaz de usuario. | 208k | 1.2M | 90 | [Ver](https://ai-design-skills.linklyai.page/frontend/frontend-design) |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | Proporciona a los agentes de programación dirección artística, imágenes de referencia y una comprobación en el navegador para que los sitios web dejen de parecer generados por IA. | 129k | 881k | 87 | [Ver](https://ai-design-skills.linklyai.page/frontend/taste-skill) |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | Diseña, critica, audita y pule interfaces frontend, con más de 20 comandos y comprobaciones para detectar rasgos de diseño generados por IA. | 126k | 484k | 87 | [Ver](https://ai-design-skills.linklyai.page/frontend/impeccable) |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Biblioteca consultable de estilos de interfaz, paletas de colores, combinaciones tipográficas y reglas de UX para web y móvil. | 163k | 511k | 86 | [Ver](https://ai-design-skills.linklyai.page/apple/ui-ux-pro-max) |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | Filosofía de ingeniería de diseño de Emil Kowalski para el pulido de interfaces, el diseño de componentes, las decisiones de animación y los detalles invisibles que hacen que el software se sienta excelente. | 65.2k | 535k | 85 | [Ver](https://ai-design-skills.linklyai.page/frontend/emil-design-eng) |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | Gestiona componentes y proyectos de shadcn, incluyendo añadir, buscar, corregir, depurar, dar estilo y componer interfaces de usuario, como las de chat. | 131k | 456k | 72 | [Ver](https://ai-design-skills.linklyai.page/frontend/shadcn) |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | Crea interfaces de usuario de calidad de producción, accesibles y adaptables. | 125k | 95.9k | 71 | [Ver](https://ai-design-skills.linklyai.page/frontend/frontend-ui-engineering) |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | Crea artefactos HTML de varios componentes con React, Tailwind y shadcn/ui. | 208k | 131k | 66 | [Ver](https://ai-design-skills.linklyai.page/frontend/web-artifacts-builder) |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | Crea prototipos de alta fidelidad, diapositivas, animaciones y visualizaciones basados en HTML, con revisión experta; siempre ofrece primero tres direcciones de diseño. | 32.2k | 57k | 55 | [Ver](https://ai-design-skills.linklyai.page/frontend/huashu-design) |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Enseña a los agentes a construir sitios web de forma iterativa con Stitch mediante un patrón de bucle autónomo de paso de testigo. Requiere una cuenta en un servicio externo. | 18k | 63.2k | 52 | [Ver](https://ai-design-skills.linklyai.page/frontend/stitch-loop) |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | Orientación experta para integrar y construir aplicaciones con componentes de shadcn/ui, incluidos el descubrimiento, la instalación, la personalización y las buenas prácticas de los componentes. | 18k | 60.6k | 52 | [Ver](https://ai-design-skills.linklyai.page/frontend/shadcn-ui) |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | Pule las superficies y los iconos con valores exactos de radio de borde, alineación óptica, sombras y estados de los iconos. | 14.1k | 60.1k | 48 | [Ver](https://ai-design-skills.linklyai.page/frontend/better-ui) |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | Define y revisa cómo se renderiza el texto, desde la escala tipográfica y el espaciado hasta las funciones de fuente, el ajuste de línea, el truncado y la puntuación. | 14.1k | 55.4k | 47 | [Ver](https://ai-design-skills.linklyai.page/frontend/better-typography) |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Crea y mejora interfaces de usuario con el código y los recursos de tu proyecto, usando las referencias de Uizze. | 406 | 409k | 46 | [Ver](https://ai-design-skills.linklyai.page/frontend/uizze-ui) |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | Diseñador de landing pages centrado en la marca: realiza una entrevista de identidad de marca (colores, tipografía, lenguaje de formas) y luego genera e itera una landing page pulida mediante…. | 43.6k | 38.1k | 44 | [Ver](https://ai-design-skills.linklyai.page/frontend/brand-landingpage) |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | Recrea una imagen, captura de pantalla o maqueta como implementación de UI 1:1. | 406 | 153k | 42 | [Ver](https://ai-design-skills.linklyai.page/frontend/image-to-ui) |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | Genera variantes de diseño con IA, abre un tablero comparativo, recoge comentarios y itera. | 144k |  | 33 | [Ver](https://ai-design-skills.linklyai.page/frontend/design-shotgun) |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | Mejora la interfaz de productos como paneles, paneles de administración y páginas de ajustes, con jerarquía visual, tokens, estados y coherencia del sistema de diseño. | 6.1k | 37.8k | 31 | [Ver](https://ai-design-skills.linklyai.page/frontend/interface-design) |
| [antislop](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop) | Reglas que alejan a los agentes de programación con IA de interfaces, páginas web, textos y comentarios de código genéricos, exigiendo que cada elección visual tenga un propósito declarado. | 11.4k | 15.8k | 31 | [Ver](https://ai-design-skills.linklyai.page/frontend/antislop) |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | Crea interfaces de usuario bonitas y accesibles con componentes de shadcn/ui (basados en Radix UI + Tailwind), estilos utilitarios primero con Tailwind CSS y efectos visuales basados en canvas… | 163k |  | 30 | [Ver](https://ai-design-skills.linklyai.page/frontend/ui-styling) |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | Crea interfaces de producto simuladas que parecen reales, como ilustraciones fijas o demostraciones animadas con cursor para páginas de marketing y tarjetas de funciones, en React y CSS. | 4.7k | 30.8k | 29 | [Ver](https://ai-design-skills.linklyai.page/frontend/stageshow) |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | La habilidad de frontend de OpenAI, reflejada en Open Design, crea páginas de inicio y interfaces de aplicaciones sólidas con una composición sobria. | 112k | 3.5k | 27 | [Ver](https://ai-design-skills.linklyai.page/frontend/frontend-skill) |
| [penpot-uiux-design](https://github.com/github/awesome-copilot/tree/HEAD/skills/penpot-uiux-design) | Guía para crear diseños UI/UX en Penpot mediante herramientas MCP, con componentes, tokens de diseño, accesibilidad y especificaciones de plataforma. | 42.1k | 13.1k | 26 | [Ver](https://ai-design-skills.linklyai.page/frontend/penpot-uiux-design) |
| [antislop-layoutmobile](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-layoutmobile) | Hace que los diseños se reorganicen correctamente desde el teléfono hasta el escritorio, abarcando puntos de quiebre, cuadrículas, desbordamiento y áreas táctiles. | 11.4k | 12.3k | 24 | [Ver](https://ai-design-skills.linklyai.page/frontend/antislop-layoutmobile) |
| [web-design-engineer](https://github.com/conardli/garden-skills/tree/HEAD/skills/web-design-engineer) | Crea y rediseña artefactos visuales para navegador con HTML, CSS, JavaScript y React, como páginas, paneles, presentaciones y gráficos de datos. | 16.7k | 11.2k | 21 | [Ver](https://ai-design-skills.linklyai.page/frontend/web-design-engineer) |
| [gemini-frontend-design](https://github.com/google-gemini/demolab/tree/HEAD/skills/gemini-frontend-design) | Guía el diseño y la creación de sitios web y aplicaciones web pulidos y adaptados al encargo, abarcando disposición, color, tipografía, imágenes y movimiento. | 7.6k | 10.7k | 19 | [Ver](https://ai-design-skills.linklyai.page/frontend/gemini-frontend-design) |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | Genera primero un diseño de sitio web como imagen y luego lo construye en código. | 10.4k |  | 18 | [Ver](https://ai-design-skills.linklyai.page/frontend/image-to-code) |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | Sistema completo para crear landing pages de alta conversión: preguntas de diagnóstico, estructura de página, selección de diseño, redacción orientada a la conversión, SEO y reglas visuales estrictas. | 17.6k |  | 17 | [Ver](https://ai-design-skills.linklyai.page/frontend/landing-page-design) |
| [refactoring-ui](https://github.com/wondelai/skills/tree/HEAD/refactoring-ui) | Audita y corrige la jerarquía visual, el espaciado, el color y la profundidad en interfaces web, con escalas restringidas y diseño en escala de grises primero. | 3.4k | 12.6k | 15 | [Ver](https://ai-design-skills.linklyai.page/frontend/refactoring-ui) |
| [web-typography](https://github.com/wondelai/skills/tree/HEAD/web-typography) | Ayuda a elegir, combinar e implementar tipografías web para mejorar la legibilidad, con control de la longitud de línea, interlineado, jerarquía y carga de fuentes. | 3.4k | 11.5k | 14 | [Ver](https://ai-design-skills.linklyai.page/frontend/web-typography) |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | Redacta indicaciones para la generación de interfaces de usuario, con el diseño primero y guiadas por especificaciones. | 10.4k | 3.1k | 12 | [Ver](https://ai-design-skills.linklyai.page/frontend/design-first-ui-prompting) |
| [bencium-innovative-ux-designer](https://github.com/bencium/bencium-marketplace/tree/HEAD/bencium-innovative-ux-designer/skills/bencium-innovative-ux-designer) | Desarrolla un lenguaje visual original basado en la tipografía para marcas, webs o productos, con la dirección elegida por la persona. | 511 | 9.1k | 8 | [Ver](https://ai-design-skills.linklyai.page/frontend/bencium-innovative-ux-designer) |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | Habilidad de OpenAI para crear desde cero nuevas aplicaciones frontend, paneles, juegos e interfaces de usuario de carácter visual. | 8.7k | 552 | 7 | [Ver](https://ai-design-skills.linklyai.page/frontend/frontend-app-builder) |

## Revisión y pulido de diseño

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | Habilidad de Vercel que revisa el código de interfaces de usuario según sus Directrices de Interfaz Web, incluida la accesibilidad. | 35.9k | 979k | 81 | [Ver](https://ai-design-skills.linklyai.page/review/web-design-guidelines) |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | Revisa una pantalla, un flujo o una interfaz en accesibilidad, diseño, redacción, tipografía, color, pulido visual y movimiento, y devuelve un único informe ordenado por prioridad. | 14.1k | 47.8k | 46 | [Ver](https://ai-design-skills.linklyai.page/review/better-interface) |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | Principios de ingeniería de diseño para que las interfaces se vean pulidas. | 4.6k | 80.2k | 42 | [Ver](https://ai-design-skills.linklyai.page/review/make-interfaces-feel-better) |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | Control de calidad con mirada de diseñador: encuentra y corrige problemas visuales, de espaciado y de jerarquía; --build revisa la interfaz mientras la construyes. | 144k |  | 33 | [Ver](https://ai-design-skills.linklyai.page/review/design-review) |
| [unslop](https://github.com/heydamir/unslop/tree/HEAD/skills/unslop) | Convierte una interfaz con aspecto generado por IA en una interfaz diseñada con carácter propio, corrigiendo espaciado, color, iconos, textos, tipografía, maquetación y recursos visuales en nueve pasadas. | 29.9k | 11.3k | 32 | [Ver](https://ai-design-skills.linklyai.page/review/unslop) |
| [web-design-reviewer](https://github.com/github/awesome-copilot/tree/HEAD/skills/web-design-reviewer) | Inspecciona visualmente sitios web en ejecución local o remota y corrige en el código fuente problemas de diseño responsivo, accesibilidad y maquetación. | 42.1k | 15k | 31 | [Ver](https://ai-design-skills.linklyai.page/review/web-design-reviewer) |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | Mantiene el color, el diseño, los componentes y el movimiento alejados del aspecto típico generado por IA. | 11.4k | 14.2k | 29 | [Ver](https://ai-design-skills.linklyai.page/review/antislop-ui) |
| [antislop-human](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-human) | Hace que la interfaz sea usable por personas con distinta visión, destreza y equipos, cubriendo contraste, teclado, foco, estados y pistas de interacción. | 11.4k | 12.5k | 28 | [Ver](https://ai-design-skills.linklyai.page/review/antislop-human) |

## Sistemas de diseño y marca

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | Aplica temas prediseñados o personalizados a diapositivas, documentos, informes y páginas de aterrizaje. | 208k | 115k | 66 | [Ver](https://ai-design-skills.linklyai.page/design-system/theme-factory) |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | Aplica los colores y la tipografía de una marca a cualquier artefacto; incluye la marca de Anthropic como ejemplo. | 208k | 130k | 65 | [Ver](https://ai-design-skills.linklyai.page/design-system/brand-guidelines) |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | Tokens de diseño de tres capas, especificaciones de componentes y generación de diapositivas, del proyecto UI UX Pro Max. | 163k | 71.9k | 56 | [Ver](https://ai-design-skills.linklyai.page/design-system/design-system) |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Crea y amplía sistemas visuales de marca completos mediante la CLI de Higgsfield y las herramientas locales deterministas incluidas: paletas, marcas de logotipo en SVG, tipografía, maquetas… | 2.2k | 176k | 55 | [Ver](https://ai-design-skills.linklyai.page/design-system/higgsfield-brandkit) |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Analiza proyectos de Stitch y sintetiza un sistema de diseño semántico en archivos DESIGN.md. | 18k | 73.1k | 55 | [Ver](https://ai-design-skills.linklyai.page/design-system/design-md) |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Crea sistemas de diseño escalables con Tailwind CSS v4, tokens de diseño, bibliotecas de componentes y patrones responsivos. | 43.6k | 78.9k | 51 | [Ver](https://ai-design-skills.linklyai.page/design-system/tailwind-design-system) |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | Crea estrategias de UX, kits de marca, direcciones visuales, diseños de sitios web y auditorías de interfaces, con los contratos DESIGN.md, EXPERIENCE.md y BRAND.md. | 56.6k | 31.4k | 47 | [Ver](https://ai-design-skills.linklyai.page/design-system/bmad-agent-ux-designer) |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | Construye y verifica sistemas de color mediante la generación de paletas, la asignación de nombres a tokens semánticos, la conversión entre formatos y la medición del contraste. | 14.1k | 51.1k | 46 | [Ver](https://ai-design-skills.linklyai.page/design-system/better-colors) |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Archivos DESIGN.md extraídos de los sitios web de marcas conocidas; basta con añadir uno a un proyecto para tomar prestado su aspecto. | 140k |  | 32 | [Ver](https://ai-design-skills.linklyai.page/design-system/awesome-design-md) |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Crea o amplía los tokens de diseño y los componentes reutilizables de una app Expo, y audita colores, espacios y fuentes codificados de forma fija. | 4.4k | 27.7k | 31 | [Ver](https://ai-design-skills.linklyai.page/design-system/expo-design-system) |
| [design.md](https://github.com/google-labs-code/design.md) | Formato abierto de Google para describir una identidad visual a agentes de programación, con un linter y exportación de tokens. | 30k |  | 14 | [Ver](https://ai-design-skills.linklyai.page/design-system/design-md-spec) |

## Animación y movimiento

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Revisa el código de animación y movimiento frente a un listón de calidad exigente derivado de la filosofía de ingeniería de diseño de Emil Kowalski. | 65.2k | 381k | 81 | [Ver](https://ai-design-skills.linklyai.page/animation/review-animations) |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | Crea una animación desde cero, tomando las decisiones en el orden que determina si resulta acertada: si debe animarse, con qué propósito, qué herramienta usar y qué otras opciones elegir. | 65.2k | 297k | 80 | [Ver](https://ai-design-skills.linklyai.page/animation/animate) |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | Analiza el código de animación y movimiento de una base de código como un asesor senior de movimiento y luego produce una auditoría priorizada y planes de implementación autocontenidos para otros agentes. | 65.2k | 343k | 80 | [Ver](https://ai-design-skills.linklyai.page/animation/improve-animations) |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Crea GIF animados con el tamaño adecuado y validados para Slack. | 208k | 89.5k | 62 | [Ver](https://ai-design-skills.linklyai.page/animation/slack-gif-creator) |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | Habilidad oficial de GSAP para la API principal: gsap.to(), from(), fromTo(), easing, duration, stagger, defaults y gsap.matchMedia() (adaptable, prefers-reduced-motion). | 19.9k | 115k | 57 | [Ver](https://ai-design-skills.linklyai.page/animation/gsap-core) |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | Habilidad oficial de GSAP para ScrollTrigger: animaciones vinculadas al desplazamiento, fijación (pinning), scrub y disparadores. | 19.9k | 110k | 55 | [Ver](https://ai-design-skills.linklyai.page/animation/gsap-scrolltrigger) |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | Habilidad oficial de GSAP para líneas de tiempo: gsap.timeline(), parámetro position, anidamiento y reproducción. | 19.9k | 106k | 55 | [Ver](https://ai-design-skills.linklyai.page/animation/gsap-timeline) |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | Ayuda a escribir y revisar código con plugins de GSAP, incluidos el registro de plugins, el desplazamiento, Flip, Draggable, SVG, texto y los plugins de easing. | 19.9k | 102k | 45 | [Ver](https://ai-design-skills.linklyai.page/animation/gsap-plugins) |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | Aplica los principios del diseño de movimiento para crear animaciones y transiciones con carga emocional y sólida base técnica. | 4.5k | 36.1k | 35 | [Ver](https://ai-design-skills.linklyai.page/animation/motion-design) |
| [interaction-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/interaction-design) | Diseña e implementa microinteracciones, animaciones, transiciones y patrones de retroalimentación que hacen las acciones de la interfaz más claras y receptivas. | 43.6k | 18.5k | 31 | [Ver](https://ai-design-skills.linklyai.page/animation/interaction-design) |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | Crea animaciones en React Native y Expo que se ejecutan en el hilo de UI, con gestos, hojas, transiciones de pantalla y retroalimentación háptica. | 4.4k | 26.3k | 31 | [Ver](https://ai-design-skills.linklyai.page/animation/expo-animation) |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Transiciones CSS listas para producción en aplicaciones web. | 6.9k |  | 16 | [Ver](https://ai-design-skills.linklyai.page/animation/transitions) |
| [design-motion-principles](https://github.com/kylezantos/design-motion-principles/tree/HEAD/skills/design-motion-principles) | Crea movimiento de interfaz con propósito y audita animaciones existentes en busca de patrones genéricos de IA, ponderando las perspectivas de Emil Kowalski, Jakub Krehel y Jhey Tompkins. | 1.7k | 16.7k | 14 | [Ver](https://ai-design-skills.linklyai.page/animation/design-motion-principles) |
| [microinteractions](https://github.com/wondelai/skills/tree/HEAD/microinteractions) | Diseña los detalles de las microinteracciones, como interruptores, estados de carga y validación de formularios, abarcando disparadores, reglas, retroalimentación y bucles. | 3.4k | 8.9k | 10 | [Ver](https://ai-design-skills.linklyai.page/animation/microinteractions) |

## Diapositivas y documentos

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | Crea, lee y edita archivos de PowerPoint, incluidos diseños, plantillas y notas del orador. | 208k | 278k | 81 | [Ver](https://ai-design-skills.linklyai.page/slides/pptx) |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Crea y edita presentaciones de Feishu Slides, con gestión de páginas para añadir, eliminar, leer y reemplazar parcialmente su contenido. | 18.4k | 461k | 58 | [Ver](https://ai-design-skills.linklyai.page/slides/lark-slides) |
| [ppt](https://clawhub.ai/zhj7860/ppt) | Convierte un guion de charla en una presentación HTML vertical y minimalista contenida en un único archivo. |  | 10.8k (ClawHub) | 55 | [Ver](https://ai-design-skills.linklyai.page/slides/ppt) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Genera presentaciones PPTX editables, reconstruye el diseño visual de las diapositivas, rellena plantillas nativas y mejora archivos PPTX existentes. | 84.4k | 27.4k | 47 | [Ver](https://ai-design-skills.linklyai.page/slides/ppt-master) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Genera presentaciones web de un solo archivo HTML con desplazamiento horizontal, fondos WebGL, vista del presentador y notas del orador, en estilo revista o suizo. | 31.3k | 30.3k | 40 | [Ver](https://ai-design-skills.linklyai.page/slides/guizang-ppt-skill) |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | Mejora la creación, revisión y edición de presentaciones de PowerPoint con diseños, plantillas, marcadores, notas, gráficos y control visual fiables. |  | 58.9k (ClawHub) | 39 | [Ver](https://ai-design-skills.linklyai.page/slides/powerpoint-pptx) |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | Crea y presenta presentaciones web para desarrolladores con Slidev, usando Markdown, componentes de Vue, resaltado de código, animaciones y funciones interactivas. | 49.8k | 14.9k | 38 | [Ver](https://ai-design-skills.linklyai.page/slides/slidev) |
| [nature-paper2ppt](https://github.com/yuan1z0825/nature-skills/tree/HEAD/skills/nature-paper2ppt) | Crea o mejora un PPTX académico en chino a partir de un artículo científico o notas de lectura, con figuras originales y notas del orador. | 57.1k | 19.2k | 35 | [Ver](https://ai-design-skills.linklyai.page/slides/nature-paper2ppt) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Flujo de trabajo de presentaciones impulsado por IA para generar presentaciones PPTX y diapositivas editables, reconstruir las imágenes de las páginas y crear espacios de trabajo reutilizables Brand/Style/Layout/Deck. | 84.4k |  | 30 | [Ver](https://ai-design-skills.linklyai.page/slides/ppt-master) |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | Crea presentaciones HTML estáticas con 36 temas, diseños y animaciones, con navegación por teclado y modo presentador. | 9.4k | 22.4k | 27 | [Ver](https://ai-design-skills.linklyai.page/slides/html-ppt) |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Diapositivas de calidad Apple Keynote, una tarjeta por pantalla, con navegación por teclado con las flechas izquierda y derecha. | 112k | 3.2k | 23 | [Ver](https://ai-design-skills.linklyai.page/slides/ppt-keynote) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Genera presentaciones HTML de un solo archivo con fondos WebGL y vista del presentador, en dos estilos: revista electrónica/tinta electrónica (serif, cálido) y Swiss International (sans, rejilla). | 31.3k |  | 21 | [Ver](https://ai-design-skills.linklyai.page/slides/guizang-ppt-skill) |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | Crea presentaciones HTML con reveal.js que incluyen animaciones por fragmentos, notas del orador, resaltado de código y temas. | 616 | 21.7k | 17 | [Ver](https://ai-design-skills.linklyai.page/slides/html-slides) |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Crea presentaciones HTML impresionantes y ricas en animaciones, desde cero o convirtiendo archivos de PowerPoint. | 34.4k |  | 15 | [Ver](https://ai-design-skills.linklyai.page/slides/frontend-slides) |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | Crea presentaciones HTML estáticas y profesionales en muchos estilos, diseños y animaciones, todas basadas en plantillas. | 9.4k |  | 11 | [Ver](https://ai-design-skills.linklyai.page/slides/html-ppt) |
| [ppt-visual](https://github.com/claude-office-skills/skills/tree/HEAD/ppt-visual) | Diseña diseños de diapositivas, conceptos visuales, paletas de colores y especificaciones tipográficas para presentaciones de PowerPoint más claras. | 616 | 13.7k | 11 | [Ver](https://ai-design-skills.linklyai.page/slides/ppt-visual) |

## Diagramas

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | Crea diagramas validados de arquitectura, secuencias, ERD y líneas de tiempo como HTML independiente, y analiza el acoplamiento de repositorios. | 110k | 204k | 67 | [Ver](https://ai-design-skills.linklyai.page/diagrams/archify) |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | Crea y edita archivos JSON Canvas (.canvas) con nodos, aristas, grupos y conexiones. | 58.6k | 83.6k | 60 | [Ver](https://ai-design-skills.linklyai.page/diagrams/json-canvas) |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | Crea diagramas con marca de arquitectura, delta de arquitectura, estado actual de TI, de flujo, de secuencia, de máquina de estados, ER/modelo de datos, de pasos, de línea de tiempo, de grafo de git, de carriles (swimlane) y de cuadrantes. | 81.9k | 45.3k | 54 | [Ver](https://ai-design-skills.linklyai.page/diagrams/diagram-design) |
| [anatomy](https://github.com/wheresryan22/anatomy) | Crea figuras SVG isométricas, detalladas e interactivas, de máquinas reales que explican una idea técnica mediante sus piezas en funcionamiento. | 31.4k | 46.4k | 46 | [Ver](https://ai-design-skills.linklyai.page/diagrams/anatomy) |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | Genera diagramas de Excalidraw, como diagramas de flujo, mapas mentales y de arquitectura, a partir de descripciones en lenguaje natural en archivos .excalidraw. | 42.1k | 35.4k | 41 | [Ver](https://ai-design-skills.linklyai.page/diagrams/excalidraw-diagram-generator) |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | Genera y edita diagramas mediante el servidor mcp-diagram-generator. |  | 32.7k (ClawHub) | 35 | [Ver](https://ai-design-skills.linklyai.page/diagrams/diagram-generator) |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | Crea y edita diagramas de draw.io/diagrams.net como archivos `.drawio` editables. | 11.3k | 9.6k | 23 | [Ver](https://ai-design-skills.linklyai.page/diagrams/drawio-skill) |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | Genera un recorrido estático e interactivo con D3 de una pull request, con cuatro vistas de lienzo alternables para orientar al revisor. | 779 | 29.3k | 20 | [Ver](https://ai-design-skills.linklyai.page/diagrams/pr-walkthrough) |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | Crea diagramas técnicos SVG precisos, exporta a PNG o HTML sin conexión y anima los SVG semánticos compatibles a GIF. | 12.2k |  | 19 | [Ver](https://ai-design-skills.linklyai.page/diagrams/fireworks-tech-graph) |
| [excalidraw-diagram](https://github.com/coleam00/excalidraw-diagram-skill) | Genera diagramas JSON .excalidraw que muestran relaciones y flujos de forma visual, en lugar de cajas solo con etiquetas. | 5.4k | 9.4k | 10 | [Ver](https://ai-design-skills.linklyai.page/diagrams/excalidraw-diagram) |

## Imágenes, pósteres y logotipos

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | Crea carteles y obras de arte visuales en PNG o PDF a partir de una filosofía de diseño escrita. | 208k | 153k | 69 | [Ver](https://ai-design-skills.linklyai.page/images/canvas-design) |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | Crea arte algorítmico con p5.js, aleatoriedad con semilla y parámetros interactivos. | 208k | 105k | 64 | [Ver](https://ai-design-skills.linklyai.page/images/algorithmic-art) |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Genera imágenes de producto de calidad de marca mediante la mejora de prompts de sesión fotográfica de producto de Higgsfield con GPT Image 2 / gpt_image_2. Requiere una cuenta en un servicio externo. | 2.2k | 265k | 56 | [Ver](https://ai-design-skills.linklyai.page/images/higgsfield-product-photoshoot) |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Crea miniaturas de YouTube y portadas de vídeo vertical con alta tasa de clics mediante Higgsfield CLI. Requiere una cuenta en un servicio externo. | 2.2k | 170k | 55 | [Ver](https://ai-design-skills.linklyai.page/images/higgsfield-youtube-thumbnail) |
| [banner-design](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/banner-design) | Diseña banners para redes sociales, anuncios, secciones principales de sitios web e impresos, con varias opciones de dirección artística y recursos visuales proporcionados o generados. | 163k | 67.7k | 55 | [Ver](https://ai-design-skills.linklyai.page/images/banner-design) |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | Genera imágenes con varios proveedores de IA, con imágenes de referencia, relaciones de aspecto y lotes a partir de archivos de prompts guardados. Requiere una cuenta en un servicio externo. | 28.4k | 35.2k | 41 | [Ver](https://ai-design-skills.linklyai.page/images/baoyu-image-gen) |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | Genera infografías profesionales con 21 tipos de diseño y 22 estilos visuales. | 28.4k | 34.6k | 41 | [Ver](https://ai-design-skills.linklyai.page/images/baoyu-infographic) |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | Genera imágenes de portada para artículos con 5 dimensiones (tipo, paleta, renderizado, texto y ambiente), combinando 11 paletas de colores y 7 estilos de renderizado. | 28.4k | 33.5k | 40 | [Ver](https://ai-design-skills.linklyai.page/images/baoyu-cover-image) |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | Analiza la estructura del artículo, identifica los puntos que requieren apoyo visual y genera ilustraciones con un enfoque tridimensional de Type × Style × Palette. | 28.4k | 33.3k | 40 | [Ver](https://ai-design-skills.linklyai.page/images/baoyu-article-illustrator) |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | Crea indicaciones de portada para novelas y genera imágenes con el título y el seudónimo, ajustadas al género y la plataforma. | 9.4k | 20.2k | 32 | [Ver](https://ai-design-skills.linklyai.page/images/story-cover) |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | Póster vertical o imagen para compartir de estilo Moments con gran impacto visual. | 112k | 3.3k | 23 | [Ver](https://ai-design-skills.linklyai.page/images/poster-hero) |
| [image-generation](https://clawhub.ai/ivangdavila/skills/image-generation) | Mejora la generación y edición de imágenes con IA al elegir el modelo adecuado, redactar prompts más eficaces y controlar el estilo. |  | 13.7k (ClawHub) | 19 | [Ver](https://ai-design-skills.linklyai.page/images/image-generation) |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | Diseño profesional de logotipos y marcas, desde el brief hasta los archivos de producción. | 9.3k |  | 13 | [Ver](https://ai-design-skills.linklyai.page/images/logo-design-skill) |

## Vídeo

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | Crea, edita y renderiza vídeos escritos en HTML: películas de lanzamiento, explicativos, subtítulos, gráficos y tarjetas de título. | 102k | 1.9M | 96 | [Ver](https://ai-design-skills.linklyai.page/video/hyperframes) |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | Crea una presentación de diapositivas con HyperFrames para exponer en vivo, con revelaciones por fragmentos, puntos interactivos y modo de presentador. | 102k | 661k | 90 | [Ver](https://ai-design-skills.linklyai.page/video/slideshow) |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | Crea un nuevo video con un estilo probado de HyperFrames, como los de collage, finanzas o explicaciones científicas. Requiere una cuenta en un servicio externo. | 102k | 427k | 89 | [Ver](https://ai-design-skills.linklyai.page/video/style-sampling) |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Incorpora recursos de Figma, tokens de marca y fotogramas de guion gráfico en un vídeo de HyperFrames. Requiere una cuenta en un servicio externo. | 102k | 568k | 88 | [Ver](https://ai-design-skills.linklyai.page/video/figma) |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | Punto de entrada a las habilidades de Remotion para crear vídeos en React. | 9.3k | 1.1M | 81 | [Ver](https://ai-design-skills.linklyai.page/video/remotion-best-practices) |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Exporta un vídeo, una imagen fija o una línea de tiempo editable de Remotion. Requiere una cuenta en un servicio externo. | 9.3k | 579k | 78 | [Ver](https://ai-design-skills.linklyai.page/video/remotion-render) |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Transcribe, muestra y anima subtítulos en vídeos de Remotion. | 9.3k | 575k | 78 | [Ver](https://ai-design-skills.linklyai.page/video/remotion-captions) |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | Inicia un nuevo proyecto de vídeo con Remotion. | 9.3k | 575k | 77 | [Ver](https://ai-design-skills.linklyai.page/video/remotion-create) |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Genera vídeos de recorrido a partir de proyectos de Stitch con Remotion, con transiciones suaves, zoom y superposiciones de texto. | 18k | 47.9k | 49 | [Ver](https://ai-design-skills.linklyai.page/video/remotion) |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | Ayuda a producir vídeos de marketing con modelos de generación de IA, avatares de IA y marcos programáticos como Remotion y Hyperframes. |  | 109k (ClawHub) | 45 | [Ver](https://ai-design-skills.linklyai.page/video/video) |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Ofrece reglas para crear vídeos de forma programática con Remotion y React, con animación, renderizado, subtítulos, gráficos y medios. |  | 24k (ClawHub) | 26 | [Ver](https://ai-design-skills.linklyai.page/video/remotion-video-toolkit) |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | Crea y edita vídeos con OpenMotion, y construye juegos jugables en el navegador con OpenGame. Requiere una cuenta en un servicio externo. | 19.8k |  | 22 | [Ver](https://ai-design-skills.linklyai.page/video/openmotion) |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Animaciones cortas y vídeos explicativos guiados por la dirección de arte: 36 estilos probados, 16 recetas reutilizables y renderizado local. | 8.7k |  | 16 | [Ver](https://ai-design-skills.linklyai.page/video/huashu-art-motion) |

## Estilo Apple e interfaces móviles

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | El enfoque de Apple para el diseño de interfaces y el movimiento fluido y físico, adaptado para la web. | 65.2k | 378k | 81 | [Ver](https://ai-design-skills.linklyai.page/apple/apple-design) |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Guía la creación de interfaces nativas para iOS con SwiftUI siguiendo las Human Interface Guidelines de Apple. | 43.6k | 26.2k | 34 | [Ver](https://ai-design-skills.linklyai.page/apple/mobile-ios-design) |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | Orienta la escritura, revisión y refactorización de código SwiftUI para iOS y macOS, incluyendo estado, diseño, rendimiento, animación y migración de API. | 4k | 38.4k | 33 | [Ver](https://ai-design-skills.linklyai.page/apple/swiftui-expert-skill) |
| [mobile-app-ui-design](https://github.com/ceorkm/mobile-app-ui-design) | Guía el diseño de pantallas, flujos y componentes de apps móviles pulidos, aplicando principios probados de UI/UX para tipografía, espaciado y color. | 706 | 15.5k | 19 | [Ver](https://ai-design-skills.linklyai.page/apple/mobile-app-ui-design) |
| [ios-hig-design](https://github.com/wondelai/skills/tree/HEAD/ios-hig-design) | Mejora las interfaces de iOS para que se sientan nativas y accesibles, aplicando las Apple Human Interface Guidelines a disposición, navegación, tipografía, color y controles. | 3.4k | 10.6k | 12 | [Ver](https://ai-design-skills.linklyai.page/apple/ios-hig-design) |
| [appllama-app-design-skill](https://github.com/appllama/appllama-skills/tree/HEAD/skills/appllama-app-design-skill) | Guía la creación de pantallas de apps Expo y React Native con sensación nativa, siguiendo convenciones de plataforma, reglas de navegación y una animación sobria. | 6.1k | 7.9k | 11 | [Ver](https://ai-design-skills.linklyai.page/apple/appllama-app-design-skill) |

## Gráficos y visualización de datos

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [data-visualization](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/data-visualization) | Orienta la elección de gráficos, el código de visualización en Python y las prácticas de diseño y accesibilidad para crear visualizaciones de datos más claras. | 38k | 16.7k | 29 | [Ver](https://ai-design-skills.linklyai.page/dataviz/data-visualization) |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | Tipografía de la redacción de NYT, animación de aparición escalonada y gráficos de calidad editorial (de líneas, barras o bandas de rango). | 112k | 3k | 22 | [Ver](https://ai-design-skills.linklyai.page/dataviz/frame-data-chart-nyt) |
| [build-dashboard](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/build-dashboard) | Crea un panel HTML interactivo y autocontenido con gráficos, filtros y tablas ordenables que se abre directamente en el navegador. | 38k | 10.4k | 22 | [Ver](https://ai-design-skills.linklyai.page/dataviz/build-dashboard) |

## 3D y modelado

| Skill | Qué hace | Estrellas | Instalaciones | Popularidad | Vista previa |
| --- | --- | ---: | ---: | ---: | --- |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Configura escenas 3D de Godot 4.7 con cámaras, luces, entorno, materiales y GridMap, y las comprueba en modo headless para detectar mallas oscuras o invisibles. | 15.1k | 22.5k | 37 | [Ver](https://ai-design-skills.linklyai.page/3d/godot-3d-essentials) |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | Diseña y edita CAD 3D: piezas paramétricas, ensamblajes, mecanismos y perfiles de corte 2D, escritos como Python de build123d y mostrados en vivo en el visor text-to-cad. | 28.7k | 16.5k | 36 | [Ver](https://ai-design-skills.linklyai.page/3d/cad) |
| [threejs-gltf-loading](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-gltf-loading) | Carga modelos glTF y GLB en three.js con decodificadores DRACO, Meshopt y KTX2, y reproduce sus animaciones. | 15.1k | 20.7k | 36 | [Ver](https://ai-design-skills.linklyai.page/3d/threejs-gltf-loading) |
| [threejs-scene-setup](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-scene-setup) | Configura una escena básica de three.js r187 (import map, cámara, renderizador, bucle de renderizado, redimensionado y OrbitControls) y corrige lienzos negros. | 15.1k | 20.6k | 36 | [Ver](https://ai-design-skills.linklyai.page/3d/threejs-scene-setup) |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | Añade a las escenas de three.js sobre WebGL o WebGPU animación por fotogramas clave, esquelética y de morph targets, movimiento procedural y mezcla de clips. | 5.2k | 44.3k | 35 | [Ver](https://ai-design-skills.linklyai.page/3d/threejs-animation) |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Configura escenas de Three.js sobre WebGL o WebGPU, con niebla, cámaras, mapeo de tonos, bucle de animación, jerarquías de objetos y transformaciones. | 5.2k | 40.9k | 35 | [Ver](https://ai-design-skills.linklyai.page/3d/threejs-fundamentals) |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | Escribe shaders GLSL de vértices y fragmentos personalizados para three.js, con uniforms, varyings, instanciación y materiales de nodos TSL en WebGPU. | 5.2k | 38.2k | 34 | [Ver](https://ai-design-skills.linklyai.page/3d/threejs-shaders) |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | Ayuda a elegir y configurar materiales de three.js, desde los sin iluminación y PBR hasta toon, de puntos y de líneas, con sus equivalentes de node materials de WebGPU y TSL. | 5.2k | 37.5k | 33 | [Ver](https://ai-design-skills.linklyai.page/3d/threejs-materials) |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | Ilumina y sombrea escenas de three.js r187 con materiales estándar, físicos y sin iluminación, sombras, iluminación HDR de entorno y mapeo de tonos. | 15.1k | 20.6k | 31 | [Ver](https://ai-design-skills.linklyai.page/3d/threejs-materials-lighting) |
| [img2threejs](https://github.com/img2threejs/img2threejs) | Convierte imágenes de referencia en archivos GLB con texturas mediante un generador, una limpieza en Blender y una revisión de la semejanza con el modelo anfitrión. | 23.2k | 4k | 26 | [Ver](https://ai-design-skills.linklyai.page/3d/img2threejs) |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | Especialista principal en modelado con Blender para el modo de edición, los modificadores, las colecciones, el modelado de precisión y la organización de escenas. | 7.5k |  | 9 | [Ver](https://ai-design-skills.linklyai.page/3d/blender) |

<sub>Las estrellas y las instalaciones se actualizan cada semana. Última actualización: 2026-12-14.</sub>
<!-- LIST:END -->

## Cómo se mantiene esta lista

Cada semana buscamos skills de diseño en skills.sh y ClawHub, leemos el `SKILL.md` de cada nueva skill y comprobamos si su función principal es crear o mejorar algo que la gente ve: UI, presentaciones, diagramas, gráficos, imágenes, logotipos, animación, video, 3D o sistemas de diseño. Las skills de herramientas y bibliotecas cuentan cuando lo que producen es el elemento visual en sí. Dejamos fuera las skills que solo manipulan los documentos de una aplicación ofimática a través de su API sin orientación sobre su aspecto, y las copias de una skill republicadas bajo otras cuentas. Las skills que necesitan una cuenta en un servicio alojado se incluyen con una nota. También revisamos las nuevas entradas a mano, y quitamos o añadimos skills cuando las reglas se equivocan.

Una skill también necesita un uso real. Para una skill de GitHub, eso significa al menos 500 estrellas en su repositorio y 2000 instalaciones en skills.sh. Para una skill que solo está en ClawHub, significa al menos 10 000 descargas. Incluimos como máximo 4 skills de un mismo repositorio y añadimos unas cuantas docenas de skills nuevas cada semana.

Los recuentos de estrellas pertenecen al repositorio. Los recuentos de instalaciones provienen de cada registro y nunca los sumamos entre registros. Las skills dentro de cada sección se ordenan por popularidad, como se explica a continuación. Actualizamos las cifras cada semana. [data/skills.json](../data/skills.json) contiene todos los campos de las skills de la lista, y [data/candidates.json](../data/candidates.json) enumera las skills que revisamos pero no incluimos, con el motivo.

## Cómo se calcula la popularidad

La popularidad es una puntuación de 0 a 100. Define el orden de las skills dentro de cada sección. Para cada skill, tomamos cuatro cifras, convertimos cada una en su rango percentil entre las skills de la misma sección y las sumamos con estos pesos:

```text
popularidad = 100 × (0.45 × instalaciones + 0.20 × instalaciones de la última semana + 0.25 × estrellas + 0.10 × actualización)
```

- Instalaciones: el número de instalaciones o descargas de la skill en skills.sh, ClawHub o SkillHub. Cuando una skill está en más de un registro, se utiliza el rango más alto; nunca se suman los recuentos de distintos registros.
- Instalaciones de la última semana: nuevas instalaciones en skills.sh durante la última semana.
- Estrellas: estrellas de GitHub del repositorio en el que se encuentra la skill.
- Actualización: 1 si la skill cambió en los últimos 30 días, 0.6 en los últimos 90 días, 0.3 en los últimos 180 días y 0 en caso contrario.

Cada parte es un rango dentro de su propia sección, así que compara la popularidad solo entre skills de la misma sección.

## Contribuir

Para sugerir una nueva skill, por favor, abre un issue con un enlace a ella. Revisamos los issues, evaluamos las skills que sugiere la gente y añadimos las que encajan. Por favor, no abras un pull request para añadir una skill.

Los pull requests que corrigen una descripción u otros detalles de una skill de la lista son bienvenidos. Las tablas se construyen a partir de [data/skills.json](../data/skills.json), así que haz el cambio ahí en lugar de en las tablas. Las descripciones se escriben en inglés y se traducen a los demás idiomas. Por favor, lee primero las [pautas de contribución](../CONTRIBUTING.md).

## Licencia

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

En la medida en que lo permita la ley, los colaboradores han renunciado a todos los derechos de autor y derechos conexos sobre esta obra. Cada skill de la lista conserva su propia licencia.

---

Mantenido por el equipo de [Linkly Pages](https://pages.linkly.ai), que publica lo que crea un agente como una página web con un enlace para compartir.
