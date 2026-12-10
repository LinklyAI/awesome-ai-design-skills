# Awesome AI Design Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Des compétences de design pour Claude Code, Codex, Cursor et d'autres agents IA, tous auteurs confondus, classées selon le nombre de personnes qui les installent et mises à jour chaque semaine.

[![Skills](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.skills.length&label=skills&color=4c6ef5)](../data/skills.json) [![Updated](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinklyAI%2Fawesome-ai-design-skills%2Fmain%2Fdata%2Fskills.json&query=%24.updated&label=updated&color=4c6ef5)](../data/skills.json) [![Updates weekly](https://img.shields.io/badge/updates-weekly-4c6ef5)](#comment-cette-liste-est-maintenue) [![GitHub stars](https://img.shields.io/github/stars/LinklyAI/awesome-ai-design-skills?style=flat)](https://github.com/LinklyAI/awesome-ai-design-skills/stargazers) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](../LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](../CONTRIBUTING.md)

[English](../README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | **Français** | [Русский](README.ru.md)

Livré à lui-même, un agent donne à chaque page la même apparence : Inter, un dégradé violet, un hero centré et trois cartes sur une ligne. Une compétence de design est un fichier `SKILL.md` qui fournit à l'agent des règles, des références et un moyen de vérifier son propre travail. Cette liste couvre 11 types de réalisations, des sites web et présentations aux diagrammes, à la vidéo et à la 3D. Chaque entrée affiche ses étoiles GitHub et son nombre d'installations. De nouvelles compétences sont collectées et les chiffres sont actualisés chaque semaine. Les règles qui déterminent ce qui est retenu sont indiquées ci-dessous, et les compétences que nous avons examinées mais écartées sont listées avec les motifs correspondants dans `data/candidates.json`.

## Comment installer un skill

La plupart des skills s'installent avec le [CLI skills](https://github.com/vercel-labs/skills), compatible avec Claude Code, Codex, Cursor, OpenCode et d'autres agents :

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

Vous pouvez aussi copier le dossier du skill dans `~/.claude/skills/` pour Claude Code, ou dans le répertoire de skills de votre agent.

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

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | Compétence d'Anthropic pour un design visuel distinctif et réfléchi lors de la création ou de la refonte d'une interface utilisateur. | 207k | 1.2M | 90 |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | Fournit aux agents de codage une direction artistique, des images de référence et une vérification dans le navigateur pour que les sites web cessent de paraître générés par l'IA. | 128k | 881k | 86 |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Bibliothèque consultable de styles d'interface, palettes de couleurs, associations de polices et règles UX pour le web et le mobile. | 162k | 503k | 85 |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | Conçoit, critique, audite et peaufine des frontends, avec plus de 20 commandes et contrôles pour repérer les signes de conception typiques de l'IA. | 125k | 476k | 85 |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | Philosophie d'ingénierie du design d'Emil Kowalski pour le raffinement des interfaces, la conception de composants, les choix d'animation et les détails invisibles qui rendent un logiciel agréable à utiliser. | 64.4k | 526k | 83 |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | Gère les composants et projets shadcn, couvrant l'ajout, la recherche, la correction, le débogage, le style et la composition d'interfaces, y compris les interfaces de chat. | 130k | 451k | 70 |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | Crée des interfaces utilisateur de qualité production, accessibles et adaptatives. | 124k | 95.9k | 65 |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | Crée des artefacts HTML composés de plusieurs composants avec React, Tailwind et shadcn/ui. | 207k | 130k | 63 |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | Produit des prototypes haute fidélité, diapositives, animations et visualisations en HTML, avec revue d'experts ; propose toujours d'abord trois directions de design. | 32.1k | 56.7k | 49 |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Apprend aux agents à construire itérativement des sites web avec Stitch grâce à un motif de boucle autonome à passage de relais. Nécessite un compte sur un service externe. | 17.7k | 62.4k | 46 |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | Conseils experts pour intégrer et développer des applications avec les composants shadcn/ui, couvrant la découverte, l'installation, la personnalisation et les bonnes pratiques des composants. | 17.7k | 59.8k | 45 |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Construit et améliore l'interface utilisateur avec le code et les ressources de votre projet, en s'appuyant sur les références Uizze. | 379 | 409k | 45 |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | Peaufine les surfaces et les icônes à l'aide de valeurs précises pour le rayon de bordure, l'alignement optique, les ombres et les états des icônes. | 13.9k | 58.7k | 41 |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | Définit et vérifie le rendu du texte, de l'échelle typographique et de l'espacement aux fonctionnalités de police, au retour à la ligne, à la troncature et à la ponctuation. | 13.9k | 54k | 40 |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | Recrée une image, une capture d'écran ou une maquette sous forme d'implémentation d'interface 1:1. | 379 | 153k | 39 |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | Concepteur de landing pages axé sur la marque : mène un entretien d'identité de marque (couleurs, typographie, langage des formes), puis génère et itère une page d'atterrissage soignée via…. | 43.4k | 38.1k | 37 |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | Génère des variantes de design par IA, ouvre un tableau comparatif, recueille des retours et itère. | 143k |  | 32 |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | Crée des interfaces utilisateur soignées et accessibles avec les composants shadcn/ui (construits sur Radix UI + Tailwind), le style utilitaire Tailwind CSS et des rendus visuels basés sur canvas… | 162k |  | 29 |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | La compétence frontend d'OpenAI, reprise dans Open Design, permet de créer des pages d'accueil et des interfaces d'application solides à la composition sobre. | 112k | 3.5k | 27 |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | Améliore les interfaces produit comme les tableaux de bord, panneaux d'administration et pages de réglages, grâce à la hiérarchie visuelle, aux tokens, aux états et à la cohérence du système de design. | 6.1k | 37.3k | 24 |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | Crée des interfaces de produit factices d'apparence réelle, sous forme d'illustrations fixes ou de démonstrations animées avec curseur pour pages marketing et cartes de fonctionnalités, en React et CSS. | 4.6k | 29.9k | 21 |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | Génère d'abord une maquette de site web sous forme d'image, puis la construit en code. | 10k |  | 18 |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | Système complet pour concevoir des landing pages à fort taux de conversion : questions de cadrage, structure de page, choix de mise en page, rédaction orientée conversion, SEO et règles visuelles strictes. | 17.5k |  | 16 |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | Rédige des prompts de génération d'interface utilisateur axés sur le design et fondés sur des spécifications. | 10k | 3.1k | 12 |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | Compétence d'OpenAI pour créer de zéro de nouvelles applications frontend, tableaux de bord, jeux et interfaces à forte dimension visuelle. | 8.6k | 534 | 6 |

## Revue et finition du design

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | Compétence de Vercel qui examine le code d'interface utilisateur au regard de ses Recommandations d'interface web, accessibilité comprise. | 35.8k | 964k | 80 |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | Examine un écran, un parcours ou une interface sous l'angle de l'accessibilité, de la mise en page, de la rédaction, de la typographie, des couleurs, du soin visuel et des animations, et produit un rapport unique classé par priorité. | 13.9k | 46.7k | 39 |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | Principes d'ingénierie du design pour rendre les interfaces plus soignées. | 4.6k | 80.2k | 36 |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | Contrôle qualité au regard de designer : détecte et corrige les problèmes visuels, d'espacement et de hiérarchie ; --build vérifie l'interface pendant sa création. | 143k |  | 32 |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | Éloigne les couleurs, la mise en page, les composants et les animations de l'apparence habituelle générée par IA. | 11.2k | 13.6k | 22 |

## Systèmes de design et marque

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | Met en forme diapositives, documents, rapports et pages de destination avec des thèmes prêts à l'emploi ou personnalisés. | 207k | 113k | 62 |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | Applique les couleurs et la typographie d'une marque à tout artefact ; inclut la marque d'Anthropic comme exemple. | 207k | 129k | 61 |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Crée et étend des systèmes visuels de marque complets grâce à la CLI Higgsfield et aux outils locaux déterministes fournis : palettes, marques de logo en SVG, typographie, maquettes… | 2.2k | 172k | 51 |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | Jetons de design en trois couches, spécifications de composants et génération de diapositives, issus du projet UI UX Pro Max. | 162k | 69.6k | 50 |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Analyse les projets Stitch et synthétise un système de design sémantique dans des fichiers DESIGN.md. | 17.7k | 72.3k | 48 |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Conçoit des systèmes de design évolutifs avec Tailwind CSS v4, des design tokens, des bibliothèques de composants et des motifs responsifs. | 43.4k | 78.3k | 45 |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | Construit et vérifie des systèmes de couleurs en générant des palettes, en nommant des jetons sémantiques, en convertissant les formats et en mesurant le contraste. | 13.9k | 49.9k | 40 |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | Produit des stratégies UX, des kits de marque, des directions visuelles, des maquettes de sites web et des audits d'interface, avec les contrats DESIGN.md, EXPERIENCE.md et BRAND.md. | 56.5k | 29.4k | 37 |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Fichiers DESIGN.md extraits des sites web de marques connues ; il suffit d'en placer un dans un projet pour reprendre son apparence. | 139k |  | 32 |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Crée ou étend les tokens de design et les composants réutilisables d'une application Expo, et audite les couleurs, espacements et polices codés en dur. | 4.4k | 27.1k | 22 |
| [design.md](https://github.com/google-labs-code/design.md) | Format ouvert de Google pour décrire une identité visuelle aux agents de codage, avec un linter et l'export de tokens. | 29.9k |  | 14 |

## Animation et motion design

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Examine le code d'animation et de mouvement selon un niveau d'exigence artisanale élevé, issu de la philosophie d'ingénierie du design d'Emil Kowalski. | 64.4k | 373k | 78 |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | Examine le code d'animation et de mouvement d'une base de code en tant que conseiller senior en mouvement, puis produit un audit priorisé et des plans d'implémentation autonomes destinés à d'autres agents. | 64.4k | 336k | 76 |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | Crée une animation à partir de zéro, en prenant les décisions dans l'ordre qui détermine si elle paraît juste : faut-il animer, dans quel but, avec quel outil et quels autres choix. | 64.4k | 288k | 76 |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Crée des GIF animés dimensionnés et validés pour Slack. | 207k | 88.5k | 57 |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | Compétence officielle de GSAP pour l'API principale : gsap.to(), from(), fromTo(), easing, duration, stagger, defaults et gsap.matchMedia() (responsive, prefers-reduced-motion). | 19.8k | 112k | 51 |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | Compétence officielle de GSAP pour ScrollTrigger : animations liées au défilement, épinglage (pinning), scrub et déclencheurs. | 19.8k | 107k | 50 |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | Compétence officielle GSAP pour les timelines : gsap.timeline(), paramètre position, imbrication et lecture. | 19.8k | 103k | 49 |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | Aide à écrire et à revoir du code utilisant les plugins GSAP, notamment leur enregistrement, le défilement, Flip, Draggable, SVG, le texte et les plugins d'easing. | 19.8k | 99.1k | 39 |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | Applique les principes du motion design pour créer des animations et des transitions à forte portée émotionnelle et techniquement solides. | 4.4k | 34.9k | 27 |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | Construit des animations React Native et Expo qui s'exécutent sur le thread UI, avec gestes, feuilles, transitions d'écran et retours haptiques. | 4.4k | 25.7k | 21 |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Transitions CSS prêtes pour la production dans les applications web. | 6.8k |  | 15 |

## Présentations et documents

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | Crée, lit et modifie des fichiers PowerPoint, y compris les mises en page, les modèles et les notes de l'orateur. | 207k | 275k | 78 |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Crée et modifie des présentations Feishu Slides, avec ajout, suppression, lecture et remplacement partiel des pages. | 18.4k | 457k | 56 |
| [ppt](https://clawhub.ai/zhj7860/ppt) | Transforme un script de conférence en une présentation HTML verticale et minimaliste tenue dans un seul fichier. |  | 10.7k (ClawHub) | 55 |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Génère des présentations PPTX modifiables, reconstruit le visuel des diapositives, remplit des modèles natifs et améliore des fichiers PPTX existants. | 83.7k | 27k | 38 |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | Facilite la création, l'inspection et la modification de présentations PowerPoint, avec des mises en page, modèles, espaces réservés, notes, graphiques et contrôles visuels fiables. |  | 58.8k (ClawHub) | 36 |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Génère des présentations web en un seul fichier HTML à défilement horizontal, avec fonds WebGL, vue présentateur et notes d'orateur, en styles magazine ou suisse. | 31.2k | 30.2k | 32 |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Flux de travail de présentation piloté par l'IA pour générer des présentations PPTX et des diapositives modifiables, reconstruire les visuels des pages et créer des espaces de travail réutilisables Brand/Style/Layout/Deck. | 83.7k |  | 29 |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | Crée et présente des présentations web destinées aux développeurs avec Slidev, en utilisant Markdown, des composants Vue, la coloration du code, des animations et des fonctions interactives. | 49.8k | 14.8k | 27 |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Diapositives de qualité Apple Keynote, une carte par écran, avec navigation au clavier par flèches gauche et droite. | 112k | 3.2k | 23 |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | Crée des présentations HTML statiques avec 36 thèmes, mises en page et animations, avec navigation au clavier et mode présentateur. | 9.4k | 22.3k | 21 |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Génère des présentations HTML en un seul fichier avec fonds WebGL et vue présentateur, en deux styles : magazine électronique/encre électronique (serif, chaleureux) et Swiss International (sans, grille). | 31.2k |  | 20 |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Crée des présentations HTML spectaculaires et riches en animations, à partir de zéro ou en convertissant des fichiers PowerPoint. | 34.3k |  | 15 |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | Permet de créer des présentations HTML statiques professionnelles dans de nombreux styles, mises en page et animations, entièrement pilotées par des modèles. | 9.4k |  | 13 |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | Crée des présentations HTML avec reveal.js, avec animations par fragments, notes de présentation, coloration du code et thèmes. | 611 | 21.3k | 8 |

## Diagrammes

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | Crée des diagrammes validés (architecture, séquences, ERD, chronologies) en HTML autonome et analyse le couplage d'un dépôt de code. | 107k | 203k | 63 |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | Crée et modifie des fichiers JSON Canvas (.canvas) avec des nœuds, des arêtes, des groupes et des connexions. | 57.8k | 82.9k | 54 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | Crée des diagrammes aux couleurs de la marque : architecture, delta d'architecture, état actuel du SI, organigrammes, diagrammes de séquence, machines à états, modèles ER/de données, étapes, chronologies, graphes git, swimlanes et quadrants. | 81.3k | 43.5k | 47 |
| [anatomy](https://github.com/wheresryan22/anatomy) | Crée des figures SVG isométriques détaillées et interactives de machines réelles, qui expliquent une idée technique par le fonctionnement de leurs pièces. | 31.1k | 45.3k | 39 |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | Génère des diagrammes Excalidraw, tels que des organigrammes, des cartes mentales et des schémas d'architecture, à partir de descriptions en langage naturel au format .excalidraw. | 42k | 35.4k | 34 |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | Génère et modifie des diagrammes via le serveur mcp-diagram-generator. |  | 32.6k (ClawHub) | 30 |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | Crée et modifie des diagrammes draw.io/diagrams.net sous forme de fichiers `.drawio` modifiables. | 11.2k | 9.5k | 22 |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | Crée des schémas techniques SVG précis, exporte en PNG ou en HTML hors ligne, et anime les SVG sémantiques pris en charge en GIF. | 12.2k |  | 18 |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | Génère un parcours statique et interactif en D3 d'une pull request, avec quatre vues canvas alternables pour orienter le relecteur. | 774 | 29.2k | 11 |

## Images, affiches et logos

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | Crée des affiches et des œuvres visuelles au format PNG ou PDF à partir d'une philosophie de design écrite. | 207k | 151k | 64 |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | Crée de l'art algorithmique avec p5.js, un aléatoire à germe fixe et des paramètres interactifs. | 207k | 105k | 60 |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Génère des images produit de qualité de marque grâce à l'amélioration des prompts de shooting produit Higgsfield sur GPT Image 2 / gpt_image_2. Nécessite un compte sur un service externe. | 2.2k | 265k | 53 |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Crée des miniatures YouTube et des couvertures de vidéo verticale à fort taux de clics via Higgsfield CLI. Nécessite un compte sur un service externe. | 2.2k | 170k | 52 |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | Génère des images avec plusieurs fournisseurs d'IA, avec images de référence, formats d'image et lots à partir de fichiers de prompts enregistrés. Nécessite un compte sur un service externe. | 28.3k | 35.2k | 35 |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | Génère des infographies professionnelles avec 21 types de mise en page et 22 styles visuels. | 28.3k | 34.5k | 33 |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | Génère des images de couverture d'articles selon 5 dimensions (type, palette, rendu, texte, ambiance), en combinant 11 palettes de couleurs et 7 styles de rendu. | 28.3k | 33.4k | 32 |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | Analyse la structure de l'article, repère les passages nécessitant des visuels et génère des illustrations selon une approche en trois dimensions Type × Style × Palette. | 28.3k | 33.2k | 32 |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | Affiche verticale ou image de partage de style Moments à fort impact visuel. | 112k | 3.3k | 23 |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | Crée des invites de couverture de roman et génère des images avec le titre et le nom d'auteur, adaptées au genre et à la plateforme. | 9.3k | 19.9k | 23 |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | Conception professionnelle de logos et de marques, du brief jusqu'aux fichiers de production. | 9k |  | 12 |

## Vidéo

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | Crée, modifie et rend des vidéos écrites en HTML : films de lancement, vidéos explicatives, sous-titres, graphiques et cartons de titre. | 98.3k | 1.9M | 95 |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | Crée un diaporama HyperFrames pour présenter en direct, avec révélations progressives, zones interactives et mode présentateur. | 98.3k | 646k | 89 |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Importe les ressources Figma, les jetons de marque et les cadres de storyboard dans une vidéo HyperFrames. Nécessite un compte sur un service externe. | 98.3k | 556k | 88 |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | Crée une nouvelle vidéo dans un style HyperFrames éprouvé, comme les montages en collage, les explications financières ou scientifiques. Nécessite un compte sur un service externe. | 98.3k | 388k | 86 |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | Point d'entrée vers les compétences Remotion pour créer des vidéos en React. | 9.1k | 1M | 80 |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Exporte une vidéo, une image fixe ou une timeline modifiable de Remotion. Nécessite un compte sur un service externe. | 9.1k | 554k | 76 |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Transcrit, affiche et anime les sous-titres dans les vidéos Remotion. | 9.1k | 550k | 76 |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | Lance un nouveau projet vidéo Remotion. | 9.1k | 550k | 75 |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | Aide à produire des vidéos marketing avec des modèles de génération par IA, des avatars IA et des cadres programmatiques comme Remotion et Hyperframes. |  | 109k (ClawHub) | 45 |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Génère des vidéos de démonstration à partir de projets Stitch avec Remotion, avec transitions fluides, zoom et superpositions de texte. | 17.7k | 47.2k | 42 |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | Crée et modifie des vidéos avec OpenMotion, et construit des jeux jouables dans le navigateur avec OpenGame. Nécessite un compte sur un service externe. | 19.5k |  | 21 |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Fournit des règles pour créer des vidéos par programmation avec Remotion et React, couvrant l'animation, le rendu, les sous-titres, les graphiques et les médias. |  | 23.9k (ClawHub) | 18 |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Courts films d'animation et vidéos explicatives guidés par la direction artistique : 36 styles testés, 16 recettes transférables et rendu local. | 8.5k |  | 15 |

## Style Apple et interfaces mobiles

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | L'approche d'Apple en matière de conception d'interfaces et de mouvements fluides et physiques, adaptée au web. | 64.4k | 370k | 78 |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | Guide l'écriture, la revue et la refactorisation du code SwiftUI pour iOS et macOS, couvrant l'état, la mise en page, les performances, l'animation et la migration d'API. | 4k | 38.2k | 26 |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Guide la création d'interfaces iOS natives avec SwiftUI, conformes aux Human Interface Guidelines d'Apple. | 43.4k | 26.1k | 25 |

## Graphiques et visualisation de données

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | Typographie de la rédaction du NYT, animation d'apparition échelonnée et graphiques de qualité éditoriale (courbes, barres ou bandes de plage). | 112k | 3k | 22 |

## 3D et modélisation

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | Conçoit et modifie des CAO 3D : pièces paramétriques, assemblages, mécanismes et profils de coupe 2D, écrits en Python build123d et affichés en direct dans la visionneuse text-to-cad. | 28.4k | 16.4k | 29 |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | Ajoute aux scènes three.js, sur WebGL ou WebGPU, des animations par images clés, squelettiques et par morph targets, un mouvement procédural et le mélange de clips. | 5.1k | 41k | 28 |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Met en place des scènes Three.js sur WebGL ou WebGPU, avec brouillard, caméras, mappage tonal, boucle d'animation, hiérarchies d'objets et transformations. | 5.1k | 37.6k | 27 |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Configure les scènes 3D de Godot 4.7 avec caméras, lumières, environnement, matériaux et GridMap, et les vérifie en mode headless pour repérer les maillages sombres ou invisibles. | 14.3k | 20.9k | 27 |
| [img2threejs](https://github.com/img2threejs/img2threejs) | Transforme des images de référence en fichiers GLB texturés grâce à un générateur, un nettoyage dans Blender et une revue de ressemblance avec le modèle hôte. | 23k | 3.9k | 26 |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | Éclaire et ombre les scènes three.js r187 avec des matériaux standard, physiques et sans éclairage, des ombres, un éclairage d'environnement HDR et le mappage tonal. | 14.3k | 19.2k | 26 |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | Écrit des shaders GLSL de sommets et de fragments personnalisés pour three.js, avec uniforms, varyings, instanciation et matériaux à nœuds TSL sur WebGPU. | 5.1k | 35.1k | 25 |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | Aide à choisir et configurer les matériaux three.js, du mode sans éclairage et PBR au toon, aux points et aux lignes, avec leurs équivalents node materials WebGPU et TSL. | 5.1k | 34.4k | 24 |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | Spécialiste central de la modélisation dans Blender pour le mode Édition, les modificateurs, les collections, la modélisation de précision et l'organisation des scènes. | 6.6k |  | 8 |

<sub>Les étoiles et les installations sont mises à jour chaque semaine. Dernière mise à jour : 2026-12-10.</sub>
<!-- LIST:END -->

## Comment cette liste est maintenue

Chaque semaine, nous recherchons des skills de design sur skills.sh et ClawHub, nous lisons le `SKILL.md` de chaque nouveau skill et nous vérifions si sa fonction principale est de créer ou d'améliorer quelque chose que l'on regarde : interfaces utilisateur, diapositives, diagrammes, graphiques, images, logos, animation, vidéo, 3D ou systèmes de design. Les skills d'outils et de bibliothèques comptent lorsque ce qu'ils produisent est le visuel lui-même. Nous écartons les skills qui se contentent de manipuler les documents d'une application bureautique via son API sans donner d'indications sur leur apparence, ainsi que les copies d'un skill republiées sous d'autres comptes. Les skills qui nécessitent un compte auprès d'un service hébergé sont listés avec une note. Nous passons également les nouvelles entrées en revue manuellement, et nous retirons ou ajoutons des skills lorsque les règles se trompent.

Un skill doit aussi être réellement utilisé. Pour un skill GitHub, cela signifie au moins 500 étoiles sur son dépôt et 2 000 installations sur skills.sh. Pour un skill présent uniquement sur ClawHub, cela signifie au moins 10 000 téléchargements. Nous listons au maximum 4 skills provenant d'un même dépôt et nous ajoutons quelques dizaines de nouveaux skills chaque semaine.

Le nombre d'étoiles correspond au dépôt. Le nombre d'installations provient de chaque registre, et nous n'additionnons jamais les chiffres d'un registre à l'autre. Les skills de chaque section sont classés par popularité, comme expliqué ci-dessous. Nous actualisons les chiffres chaque semaine. [data/skills.json](../data/skills.json) contient tous les champs des skills listés, et [data/candidates.json](../data/candidates.json) recense les skills que nous avons examinés sans les retenir, avec la raison.

## Comment la popularité est calculée

La popularité est un score de 0 à 100. Elle détermine l'ordre des skills dans chaque section. Pour chaque skill, nous prenons quatre valeurs, nous convertissons chacune d'elles en rang centile parmi les skills de la même section, et nous les additionnons avec les pondérations suivantes :

```text
popularité = 100 × (0.45 × installations + 0.20 × installations la semaine dernière + 0.25 × étoiles + 0.10 × fraîcheur)
```

- Installations : le nombre d'installations ou de téléchargements du skill sur skills.sh, ClawHub ou SkillHub. Lorsqu'un skill est présent sur plusieurs registres, le rang le plus élevé est utilisé ; les chiffres de différents registres ne sont jamais additionnés.
- Installations la semaine dernière : les nouvelles installations sur skills.sh au cours de la semaine écoulée.
- Étoiles : les étoiles GitHub du dépôt dans lequel se trouve le skill.
- Fraîcheur : 1 si le skill a changé au cours des 30 derniers jours, 0,6 dans les 90 jours, 0,3 dans les 180 jours, et 0 sinon.

Chaque composante est un rang au sein de sa propre section ; ne comparez donc la popularité qu'entre des skills d'une même section.

## Contribuer

Pour proposer un nouveau skill, veuillez ouvrir une issue contenant un lien vers celui-ci. Nous parcourons les issues, examinons les skills proposés et ajoutons ceux qui conviennent. Veuillez ne pas ouvrir de pull request pour ajouter un skill.

Les pull requests qui corrigent une description ou d'autres détails d'un skill listé sont les bienvenues. Les tableaux sont générés à partir de [data/skills.json](../data/skills.json), veuillez donc effectuer la modification dans ce fichier plutôt que dans les tableaux. Les descriptions sont rédigées en anglais et traduites dans les autres langues. Veuillez d'abord lire le [guide de contribution](../CONTRIBUTING.md).

## Licence

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

Dans toute la mesure permise par la loi, les contributeurs ont renoncé à l'ensemble des droits d'auteur et droits voisins sur cette œuvre. Chaque skill listé conserve sa propre licence.

---

Maintenu par l'équipe de [Linkly Pages](https://pages.linkly.ai), qui publie les créations d'un agent sous forme de page web avec un lien de partage.
