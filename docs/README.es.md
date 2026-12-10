# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Skills de diseño para Claude Code, Codex, Cursor y otros agentes de IA, de cualquier autor, ordenadas según cuántas personas las instalan y actualizadas cada semana.

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](../data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](../data/skills.json) [![Updates weekly](https://img.shields.io/badge/updates-weekly-4c6ef5)](#cómo-se-mantiene-esta-lista) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](../LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](../CONTRIBUTING.md)

[English](../README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | **Español** | [Français](README.fr.md) | [Русский](README.ru.md)

Por su cuenta, un agente le da a cada página el mismo aspecto: Inter, un degradado morado, un hero centrado y tres tarjetas en fila. Una skill de diseño es un archivo `SKILL.md` que le da al agente reglas, referencias y una forma de revisar su propio trabajo. Esta lista cubre 11 tipos de trabajo, desde sitios web y presentaciones hasta diagramas, video y 3D. Cada entrada muestra sus estrellas de GitHub y su número de instalaciones. Se recopilan nuevas skills y se actualizan los números cada semana. Las reglas sobre qué entra están escritas más abajo, y las skills que revisamos pero dejamos fuera están listadas con los motivos en `data/candidates.json`.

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

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | Habilidad de Anthropic para un diseño visual distintivo e intencionado al crear o rediseñar una interfaz de usuario. | 207k | 1.2M |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | Proporciona a los agentes de programación dirección artística, imágenes de referencia y una comprobación en el navegador para que los sitios web dejen de parecer generados por IA. | 128k | 881k |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Biblioteca consultable de estilos de interfaz, paletas de colores, combinaciones tipográficas y reglas de UX para web y móvil. | 162k | 503k |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | Diseña, critica, audita y pule interfaces frontend, con más de 20 comandos y comprobaciones para detectar rasgos de diseño generados por IA. | 125k | 476k |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | Filosofía de ingeniería de diseño de Emil Kowalski para el pulido de interfaces, el diseño de componentes, las decisiones de animación y los detalles invisibles que hacen que el software se sienta excelente. | 64.4k | 526k |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | Gestiona componentes y proyectos de shadcn, incluyendo añadir, buscar, corregir, depurar, dar estilo y componer interfaces de usuario, como las de chat. | 130k | 451k |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | Crea interfaces de usuario de calidad de producción, accesibles y adaptables. | 124k | 95.9k |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | Crea artefactos HTML de varios componentes con React, Tailwind y shadcn/ui. | 207k | 130k |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | Crea prototipos de alta fidelidad, diapositivas, animaciones y visualizaciones basados en HTML, con revisión experta; siempre ofrece primero tres direcciones de diseño. | 32.1k | 56.7k |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Enseña a los agentes a construir sitios web de forma iterativa con Stitch mediante un patrón de bucle autónomo de paso de testigo. Requiere una cuenta en un servicio externo. | 17.7k | 62.4k |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | Orientación experta para integrar y construir aplicaciones con componentes de shadcn/ui, incluidos el descubrimiento, la instalación, la personalización y las buenas prácticas de los componentes. | 17.7k | 59.8k |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Crea y mejora interfaces de usuario con el código y los recursos de tu proyecto, usando las referencias de Uizze. | 379 | 409k |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | Pule las superficies y los iconos con valores exactos de radio de borde, alineación óptica, sombras y estados de los iconos. | 13.9k | 58.7k |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | Define y revisa cómo se renderiza el texto, desde la escala tipográfica y el espaciado hasta las funciones de fuente, el ajuste de línea, el truncado y la puntuación. | 13.9k | 54k |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | Recrea una imagen, captura de pantalla o maqueta como implementación de UI 1:1. | 379 | 153k |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | Diseñador de landing pages centrado en la marca: realiza una entrevista de identidad de marca (colores, tipografía, lenguaje de formas) y luego genera e itera una landing page pulida mediante…. | 43.4k | 38.1k |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | Genera variantes de diseño con IA, abre un tablero comparativo, recoge comentarios y itera. | 143k |  |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | Crea interfaces de usuario bonitas y accesibles con componentes de shadcn/ui (basados en Radix UI + Tailwind), estilos utilitarios primero con Tailwind CSS y efectos visuales basados en canvas… | 162k |  |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | La habilidad de frontend de OpenAI, reflejada en Open Design, crea páginas de inicio y interfaces de aplicaciones sólidas con una composición sobria. | 112k | 3.5k |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | Mejora la interfaz de productos como paneles, paneles de administración y páginas de ajustes, con jerarquía visual, tokens, estados y coherencia del sistema de diseño. | 6.1k | 37.3k |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | Crea interfaces de producto simuladas que parecen reales, como ilustraciones fijas o demostraciones animadas con cursor para páginas de marketing y tarjetas de funciones, en React y CSS. | 4.6k | 29.9k |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | Genera primero un diseño de sitio web como imagen y luego lo construye en código. | 10k |  |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | Sistema completo para crear landing pages de alta conversión: preguntas de diagnóstico, estructura de página, selección de diseño, redacción orientada a la conversión, SEO y reglas visuales estrictas. | 17.5k |  |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | Redacta indicaciones para la generación de interfaces de usuario, con el diseño primero y guiadas por especificaciones. | 10k | 3.1k |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | Habilidad de OpenAI para crear desde cero nuevas aplicaciones frontend, paneles, juegos e interfaces de usuario de carácter visual. | 8.6k | 534 |

## Revisión y pulido de diseño

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | Habilidad de Vercel que revisa el código de interfaces de usuario según sus Directrices de Interfaz Web, incluida la accesibilidad. | 35.8k | 964k |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | Revisa una pantalla, un flujo o una interfaz en accesibilidad, diseño, redacción, tipografía, color, pulido visual y movimiento, y devuelve un único informe ordenado por prioridad. | 13.9k | 46.7k |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | Principios de ingeniería de diseño para que las interfaces se vean pulidas. | 4.6k | 80.2k |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | Control de calidad con mirada de diseñador: encuentra y corrige problemas visuales, de espaciado y de jerarquía; --build revisa la interfaz mientras la construyes. | 143k |  |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | Mantiene el color, el diseño, los componentes y el movimiento alejados del aspecto típico generado por IA. | 11.2k | 13.6k |

## Sistemas de diseño y marca

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | Aplica temas prediseñados o personalizados a diapositivas, documentos, informes y páginas de aterrizaje. | 207k | 113k |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | Aplica los colores y la tipografía de una marca a cualquier artefacto; incluye la marca de Anthropic como ejemplo. | 207k | 129k |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Crea y amplía sistemas visuales de marca completos mediante la CLI de Higgsfield y las herramientas locales deterministas incluidas: paletas, marcas de logotipo en SVG, tipografía, maquetas… | 2.2k | 172k |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | Tokens de diseño de tres capas, especificaciones de componentes y generación de diapositivas, del proyecto UI UX Pro Max. | 162k | 69.6k |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Analiza proyectos de Stitch y sintetiza un sistema de diseño semántico en archivos DESIGN.md. | 17.7k | 72.3k |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Crea sistemas de diseño escalables con Tailwind CSS v4, tokens de diseño, bibliotecas de componentes y patrones responsivos. | 43.4k | 78.3k |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | Construye y verifica sistemas de color mediante la generación de paletas, la asignación de nombres a tokens semánticos, la conversión entre formatos y la medición del contraste. | 13.9k | 49.9k |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | Crea estrategias de UX, kits de marca, direcciones visuales, diseños de sitios web y auditorías de interfaces, con los contratos DESIGN.md, EXPERIENCE.md y BRAND.md. | 56.5k | 29.4k |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Archivos DESIGN.md extraídos de los sitios web de marcas conocidas; basta con añadir uno a un proyecto para tomar prestado su aspecto. | 139k |  |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Crea o amplía los tokens de diseño y los componentes reutilizables de una app Expo, y audita colores, espacios y fuentes codificados de forma fija. | 4.4k | 27.1k |
| [design.md](https://github.com/google-labs-code/design.md) | Formato abierto de Google para describir una identidad visual a agentes de programación, con un linter y exportación de tokens. | 29.9k |  |

## Animación y movimiento

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Revisa el código de animación y movimiento frente a un listón de calidad exigente derivado de la filosofía de ingeniería de diseño de Emil Kowalski. | 64.4k | 373k |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | Analiza el código de animación y movimiento de una base de código como un asesor senior de movimiento y luego produce una auditoría priorizada y planes de implementación autocontenidos para otros agentes. | 64.4k | 336k |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | Crea una animación desde cero, tomando las decisiones en el orden que determina si resulta acertada: si debe animarse, con qué propósito, qué herramienta usar y qué otras opciones elegir. | 64.4k | 288k |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Crea GIF animados con el tamaño adecuado y validados para Slack. | 207k | 88.5k |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | Habilidad oficial de GSAP para la API principal: gsap.to(), from(), fromTo(), easing, duration, stagger, defaults y gsap.matchMedia() (adaptable, prefers-reduced-motion). | 19.8k | 112k |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | Habilidad oficial de GSAP para ScrollTrigger: animaciones vinculadas al desplazamiento, fijación (pinning), scrub y disparadores. | 19.8k | 107k |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | Habilidad oficial de GSAP para líneas de tiempo: gsap.timeline(), parámetro position, anidamiento y reproducción. | 19.8k | 103k |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | Ayuda a escribir y revisar código con plugins de GSAP, incluidos el registro de plugins, el desplazamiento, Flip, Draggable, SVG, texto y los plugins de easing. | 19.8k | 99.1k |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | Aplica los principios del diseño de movimiento para crear animaciones y transiciones con carga emocional y sólida base técnica. | 4.4k | 34.9k |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | Crea animaciones en React Native y Expo que se ejecutan en el hilo de UI, con gestos, hojas, transiciones de pantalla y retroalimentación háptica. | 4.4k | 25.7k |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Transiciones CSS listas para producción en aplicaciones web. | 6.8k |  |

## Diapositivas y documentos

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | Crea, lee y edita archivos de PowerPoint, incluidos diseños, plantillas y notas del orador. | 207k | 275k |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Crea y edita presentaciones de Feishu Slides, con gestión de páginas para añadir, eliminar, leer y reemplazar parcialmente su contenido. | 18.4k | 457k |
| [ppt](https://clawhub.ai/zhj7860/ppt) | Convierte un guion de charla en una presentación HTML vertical y minimalista contenida en un único archivo. |  | 10.7k (ClawHub) |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Genera presentaciones PPTX editables, reconstruye el diseño visual de las diapositivas, rellena plantillas nativas y mejora archivos PPTX existentes. | 83.7k | 27k |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | Mejora la creación, revisión y edición de presentaciones de PowerPoint con diseños, plantillas, marcadores, notas, gráficos y control visual fiables. |  | 58.8k (ClawHub) |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Genera presentaciones web de un solo archivo HTML con desplazamiento horizontal, fondos WebGL, vista del presentador y notas del orador, en estilo revista o suizo. | 31.2k | 30.2k |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Flujo de trabajo de presentaciones impulsado por IA para generar presentaciones PPTX y diapositivas editables, reconstruir las imágenes de las páginas y crear espacios de trabajo reutilizables Brand/Style/Layout/Deck. | 83.7k |  |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | Crea y presenta presentaciones web para desarrolladores con Slidev, usando Markdown, componentes de Vue, resaltado de código, animaciones y funciones interactivas. | 49.8k | 14.8k |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Diapositivas de calidad Apple Keynote, una tarjeta por pantalla, con navegación por teclado con las flechas izquierda y derecha. | 112k | 3.2k |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | Crea presentaciones HTML estáticas con 36 temas, diseños y animaciones, con navegación por teclado y modo presentador. | 9.4k | 22.3k |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Genera presentaciones HTML de un solo archivo con fondos WebGL y vista del presentador, en dos estilos: revista electrónica/tinta electrónica (serif, cálido) y Swiss International (sans, rejilla). | 31.2k |  |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Crea presentaciones HTML impresionantes y ricas en animaciones, desde cero o convirtiendo archivos de PowerPoint. | 34.3k |  |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | Crea presentaciones HTML estáticas y profesionales en muchos estilos, diseños y animaciones, todas basadas en plantillas. | 9.4k |  |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | Crea presentaciones HTML con reveal.js que incluyen animaciones por fragmentos, notas del orador, resaltado de código y temas. | 611 | 21.3k |

## Diagramas

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | Crea diagramas validados de arquitectura, secuencias, ERD y líneas de tiempo como HTML independiente, y analiza el acoplamiento de repositorios. | 107k | 203k |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | Crea y edita archivos JSON Canvas (.canvas) con nodos, aristas, grupos y conexiones. | 57.8k | 82.9k |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | Crea diagramas con marca de arquitectura, delta de arquitectura, estado actual de TI, de flujo, de secuencia, de máquina de estados, ER/modelo de datos, de pasos, de línea de tiempo, de grafo de git, de carriles (swimlane) y de cuadrantes. | 81.3k | 43.5k |
| [anatomy](https://github.com/wheresryan22/anatomy) | Crea figuras SVG isométricas, detalladas e interactivas, de máquinas reales que explican una idea técnica mediante sus piezas en funcionamiento. | 31.1k | 45.3k |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | Genera diagramas de Excalidraw, como diagramas de flujo, mapas mentales y de arquitectura, a partir de descripciones en lenguaje natural en archivos .excalidraw. | 42k | 35.4k |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | Genera y edita diagramas mediante el servidor mcp-diagram-generator. |  | 32.6k (ClawHub) |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | Crea y edita diagramas de draw.io/diagrams.net como archivos `.drawio` editables. | 11.2k | 9.5k |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | Crea diagramas técnicos SVG precisos, exporta a PNG o HTML sin conexión y anima los SVG semánticos compatibles a GIF. | 12.2k |  |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | Genera un recorrido estático e interactivo con D3 de una pull request, con cuatro vistas de lienzo alternables para orientar al revisor. | 774 | 29.2k |

## Imágenes, pósteres y logotipos

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | Crea carteles y obras de arte visuales en PNG o PDF a partir de una filosofía de diseño escrita. | 207k | 151k |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | Crea arte algorítmico con p5.js, aleatoriedad con semilla y parámetros interactivos. | 207k | 105k |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Genera imágenes de producto de calidad de marca mediante la mejora de prompts de sesión fotográfica de producto de Higgsfield con GPT Image 2 / gpt_image_2. Requiere una cuenta en un servicio externo. | 2.2k | 265k |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Crea miniaturas de YouTube y portadas de vídeo vertical con alta tasa de clics mediante Higgsfield CLI. Requiere una cuenta en un servicio externo. | 2.2k | 170k |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | Genera imágenes con varios proveedores de IA, con imágenes de referencia, relaciones de aspecto y lotes a partir de archivos de prompts guardados. Requiere una cuenta en un servicio externo. | 28.3k | 35.2k |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | Genera infografías profesionales con 21 tipos de diseño y 22 estilos visuales. | 28.3k | 34.5k |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | Genera imágenes de portada para artículos con 5 dimensiones (tipo, paleta, renderizado, texto y ambiente), combinando 11 paletas de colores y 7 estilos de renderizado. | 28.3k | 33.4k |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | Analiza la estructura del artículo, identifica los puntos que requieren apoyo visual y genera ilustraciones con un enfoque tridimensional de Type × Style × Palette. | 28.3k | 33.2k |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | Póster vertical o imagen para compartir de estilo Moments con gran impacto visual. | 112k | 3.3k |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | Crea indicaciones de portada para novelas y genera imágenes con el título y el seudónimo, ajustadas al género y la plataforma. | 9.3k | 19.9k |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | Diseño profesional de logotipos y marcas, desde el brief hasta los archivos de producción. | 9k |  |

## Vídeo

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | Crea, edita y renderiza vídeos escritos en HTML: películas de lanzamiento, explicativos, subtítulos, gráficos y tarjetas de título. | 98.3k | 1.9M |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | Crea una presentación de diapositivas con HyperFrames para exponer en vivo, con revelaciones por fragmentos, puntos interactivos y modo de presentador. | 98.3k | 646k |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Incorpora recursos de Figma, tokens de marca y fotogramas de guion gráfico en un vídeo de HyperFrames. Requiere una cuenta en un servicio externo. | 98.3k | 556k |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | Crea un nuevo video con un estilo probado de HyperFrames, como los de collage, finanzas o explicaciones científicas. Requiere una cuenta en un servicio externo. | 98.3k | 388k |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | Punto de entrada a las habilidades de Remotion para crear vídeos en React. | 9.1k | 1M |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Exporta un vídeo, una imagen fija o una línea de tiempo editable de Remotion. Requiere una cuenta en un servicio externo. | 9.1k | 554k |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Transcribe, muestra y anima subtítulos en vídeos de Remotion. | 9.1k | 550k |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | Inicia un nuevo proyecto de vídeo con Remotion. | 9.1k | 550k |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | Ayuda a producir vídeos de marketing con modelos de generación de IA, avatares de IA y marcos programáticos como Remotion y Hyperframes. |  | 109k (ClawHub) |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Genera vídeos de recorrido a partir de proyectos de Stitch con Remotion, con transiciones suaves, zoom y superposiciones de texto. | 17.7k | 47.2k |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | Crea y edita vídeos con OpenMotion, y construye juegos jugables en el navegador con OpenGame. Requiere una cuenta en un servicio externo. | 19.5k |  |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Ofrece reglas para crear vídeos de forma programática con Remotion y React, con animación, renderizado, subtítulos, gráficos y medios. |  | 23.9k (ClawHub) |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Animaciones cortas y vídeos explicativos guiados por la dirección de arte: 36 estilos probados, 16 recetas reutilizables y renderizado local. | 8.5k |  |

## Estilo Apple e interfaces móviles

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | El enfoque de Apple para el diseño de interfaces y el movimiento fluido y físico, adaptado para la web. | 64.4k | 370k |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | Orienta la escritura, revisión y refactorización de código SwiftUI para iOS y macOS, incluyendo estado, diseño, rendimiento, animación y migración de API. | 4k | 38.2k |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Guía la creación de interfaces nativas para iOS con SwiftUI siguiendo las Human Interface Guidelines de Apple. | 43.4k | 26.1k |

## Gráficos y visualización de datos

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | Tipografía de la redacción de NYT, animación de aparición escalonada y gráficos de calidad editorial (de líneas, barras o bandas de rango). | 112k | 3k |

## 3D y modelado

| Skill | Qué hace | Estrellas | Instalaciones |
| --- | --- | ---: | ---: |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | Diseña y edita CAD 3D: piezas paramétricas, ensamblajes, mecanismos y perfiles de corte 2D, escritos como Python de build123d y mostrados en vivo en el visor text-to-cad. | 28.4k | 16.4k |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | Añade a las escenas de three.js sobre WebGL o WebGPU animación por fotogramas clave, esquelética y de morph targets, movimiento procedural y mezcla de clips. | 5.1k | 41k |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Configura escenas de Three.js sobre WebGL o WebGPU, con niebla, cámaras, mapeo de tonos, bucle de animación, jerarquías de objetos y transformaciones. | 5.1k | 37.6k |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Configura escenas 3D de Godot 4.7 con cámaras, luces, entorno, materiales y GridMap, y las comprueba en modo headless para detectar mallas oscuras o invisibles. | 14.3k | 20.9k |
| [img2threejs](https://github.com/img2threejs/img2threejs) | Convierte imágenes de referencia en archivos GLB con texturas mediante un generador, una limpieza en Blender y una revisión de la semejanza con el modelo anfitrión. | 23k | 3.9k |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | Ilumina y sombrea escenas de three.js r187 con materiales estándar, físicos y sin iluminación, sombras, iluminación HDR de entorno y mapeo de tonos. | 14.3k | 19.2k |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | Escribe shaders GLSL de vértices y fragmentos personalizados para three.js, con uniforms, varyings, instanciación y materiales de nodos TSL en WebGPU. | 5.1k | 35.1k |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | Ayuda a elegir y configurar materiales de three.js, desde los sin iluminación y PBR hasta toon, de puntos y de líneas, con sus equivalentes de node materials de WebGPU y TSL. | 5.1k | 34.4k |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | Especialista principal en modelado con Blender para el modo de edición, los modificadores, las colecciones, el modelado de precisión y la organización de escenas. | 6.6k |  |

<sub>Las estrellas y las instalaciones se actualizan cada semana. Última actualización: 2026-12-10.</sub>
<!-- LIST:END -->

## Cómo se mantiene esta lista

Un proceso semanal busca en [skills.sh](https://skills.sh) y [ClawHub](https://clawhub.ai) con consultas relacionadas con diseño, lee el `SKILL.md` de cada skill nueva y usa un modelo clasificador para evaluar si su función principal es crear o mejorar algo visual (UI, presentaciones, diagramas, gráficos, imágenes, logotipos, animación, video, 3D o sistemas de diseño). Las skills de herramientas y librerías cuentan cuando el resultado es la pieza visual en sí. Quedan fuera las que solo manipulan documentos de aplicaciones de oficina mediante su API, creando o editando presentaciones o documentos sin indicaciones sobre su aspecto. También se descartan las copias de una skill republicadas desde otras cuentas. Las skills que requieren una cuenta en un servicio alojado se incluyen con una nota.

Las skills incluidas también deben tener uso real. Una skill en GitHub necesita al menos 500 estrellas en su repositorio y 2000 instalaciones en skills.sh. Una skill publicada solo en ClawHub necesita al menos 10 000 descargas. Cada repositorio puede tener como máximo 4 skills en la lista, y cada semana se incorporan unas pocas decenas de skills nuevas.

El número de estrellas corresponde al repositorio. Las instalaciones provienen de cada registro y nunca se suman entre registros. Dentro de cada sección, las skills se ordenan según una puntuación basada en las instalaciones, las instalaciones de la última semana, las estrellas y lo reciente de su último cambio. Los datos se actualizan cada semana. [data/skills.json](../data/skills.json) contiene todos los campos de las skills incluidas, y [data/candidates.json](../data/candidates.json) recoge las skills revisadas que no entraron en la lista junto con el motivo.

## Contribuir

Puedes sugerir una skill abriendo un issue o un pull request. Un mantenedor puede añadir una skill que las reglas automáticas hayan pasado por alto.

Las listas entre los marcadores se generan automáticamente, así que edita [data/skills.json](../data/skills.json) o abre un issue en lugar de modificar la sección generada. El texto fuera de los marcadores puede editarse directamente. Las descripciones se escriben en inglés y las traducciones se generan a partir de ellas. Lee la [guía de contribución](../CONTRIBUTING.md) antes de abrir un pull request.

## Licencia

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

En la medida en que lo permita la ley, los colaboradores han renunciado a todos los derechos de autor y derechos conexos sobre esta obra. Cada skill de la lista conserva su propia licencia.

---

Mantenido por el equipo de [Linkly Pages](https://pages.linkly.ai), que publica lo que crea un agente como una página web con un enlace para compartir.
