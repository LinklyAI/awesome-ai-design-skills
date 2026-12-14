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
| [frontend-design](https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design) | Compétence d'Anthropic pour un design visuel distinctif et réfléchi lors de la création ou de la refonte d'une interface utilisateur. | 208k | 1.2M | 90 |
| [taste-skill](https://github.com/Leonxlnx/taste-skill/tree/HEAD/skills/taste-skill) | Fournit aux agents de codage une direction artistique, des images de référence et une vérification dans le navigateur pour que les sites web cessent de paraître générés par l'IA. | 129k | 881k | 87 |
| [impeccable](https://github.com/pbakaus/impeccable/tree/HEAD/plugin/skills/impeccable) | Conçoit, critique, audite et peaufine des frontends, avec plus de 20 commandes et contrôles pour repérer les signes de conception typiques de l'IA. | 126k | 484k | 87 |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/ui-ux-pro-max) | Bibliothèque consultable de styles d'interface, palettes de couleurs, associations de polices et règles UX pour le web et le mobile. | 163k | 511k | 86 |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/HEAD/skills/emil-design-eng) | Philosophie d'ingénierie du design d'Emil Kowalski pour le raffinement des interfaces, la conception de composants, les choix d'animation et les détails invisibles qui rendent un logiciel agréable à utiliser. | 65.2k | 535k | 85 |
| [shadcn](https://github.com/shadcn-ui/ui/tree/HEAD/skills/shadcn) | Gère les composants et projets shadcn, couvrant l'ajout, la recherche, la correction, le débogage, le style et la composition d'interfaces, y compris les interfaces de chat. | 131k | 456k | 72 |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/HEAD/skills/frontend-ui-engineering) | Crée des interfaces utilisateur de qualité production, accessibles et adaptatives. | 125k | 95.9k | 71 |
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/HEAD/skills/web-artifacts-builder) | Crée des artefacts HTML composés de plusieurs composants avec React, Tailwind et shadcn/ui. | 208k | 131k | 66 |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | Produit des prototypes haute fidélité, diapositives, animations et visualisations en HTML, avec revue d'experts ; propose toujours d'abord trois directions de design. | 32.2k | 57k | 55 |
| [stitch-loop](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/stitch-loop) | Apprend aux agents à construire itérativement des sites web avec Stitch grâce à un motif de boucle autonome à passage de relais. Nécessite un compte sur un service externe. | 18k | 63.2k | 52 |
| [shadcn-ui](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/shadcn-ui) | Conseils experts pour intégrer et développer des applications avec les composants shadcn/ui, couvrant la découverte, l'installation, la personnalisation et les bonnes pratiques des composants. | 18k | 60.6k | 52 |
| [better-ui](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-ui) | Peaufine les surfaces et les icônes à l'aide de valeurs précises pour le rayon de bordure, l'alignement optique, les ombres et les états des icônes. | 14.1k | 60.1k | 48 |
| [better-typography](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-typography) | Définit et vérifie le rendu du texte, de l'échelle typographique et de l'espacement aux fonctionnalités de police, au retour à la ligne, à la troncature et à la ponctuation. | 14.1k | 55.4k | 47 |
| [uizze-ui](https://github.com/uizze/uizze/tree/HEAD/skills/uizze-ui) | Construit et améliore l'interface utilisateur avec le code et les ressources de votre projet, en s'appuyant sur les références Uizze. | 406 | 409k | 46 |
| [brand-landingpage](https://github.com/wshobson/agents/tree/HEAD/plugins/brand-landingpage/skills/brand-landingpage) | Concepteur de landing pages axé sur la marque : mène un entretien d'identité de marque (couleurs, typographie, langage des formes), puis génère et itère une page d'atterrissage soignée via…. | 43.6k | 38.1k | 44 |
| [image-to-ui](https://github.com/uizze/uizze/tree/HEAD/skills/image-to-ui) | Recrée une image, une capture d'écran ou une maquette sous forme d'implémentation d'interface 1:1. | 406 | 153k | 42 |
| [design-shotgun](https://github.com/garrytan/gstack/tree/HEAD/design-shotgun) | Génère des variantes de design par IA, ouvre un tableau comparatif, recueille des retours et itère. | 144k |  | 33 |
| [interface-design](https://github.com/dammyjay93/interface-design/tree/HEAD/.claude/skills/interface-design) | Améliore les interfaces produit comme les tableaux de bord, panneaux d'administration et pages de réglages, grâce à la hiérarchie visuelle, aux tokens, aux états et à la cohérence du système de design. | 6.1k | 37.8k | 31 |
| [antislop](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop) | Règles qui éloignent les agents de programmation IA des interfaces, pages web, textes et commentaires de code génériques, en exigeant un but déclaré pour chaque choix visuel. | 11.4k | 15.8k | 31 |
| [ui-styling](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/ui-styling) | Crée des interfaces utilisateur soignées et accessibles avec les composants shadcn/ui (construits sur Radix UI + Tailwind), le style utilitaire Tailwind CSS et des rendus visuels basés sur canvas… | 163k |  | 30 |
| [stageshow](https://github.com/benjitaylor/skills/tree/HEAD/stageshow) | Crée des interfaces de produit factices d'apparence réelle, sous forme d'illustrations fixes ou de démonstrations animées avec curseur pour pages marketing et cartes de fonctionnalités, en React et CSS. | 4.7k | 30.8k | 29 |
| [frontend-skill](https://github.com/nexu-io/open-design/tree/HEAD/skills/frontend-skill) | La compétence frontend d'OpenAI, reprise dans Open Design, permet de créer des pages d'accueil et des interfaces d'application solides à la composition sobre. | 112k | 3.5k | 27 |
| [penpot-uiux-design](https://github.com/github/awesome-copilot/tree/HEAD/skills/penpot-uiux-design) | Guide de création de designs UI/UX dans Penpot via les outils MCP, avec composants, tokens de design, accessibilité et spécifications de plateforme. | 42.1k | 13.1k | 26 |
| [antislop-layoutmobile](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-layoutmobile) | Fait se réorganiser correctement les mises en page du téléphone à l'ordinateur, en couvrant les points de rupture, les grilles, le débordement et les zones tactiles. | 11.4k | 12.3k | 24 |
| [web-design-engineer](https://github.com/conardli/garden-skills/tree/HEAD/skills/web-design-engineer) | Conçoit et refond des artefacts visuels pour navigateur en HTML, CSS, JavaScript et React, comme des pages, tableaux de bord, présentations et visualisations de données. | 16.7k | 11.2k | 21 |
| [gemini-frontend-design](https://github.com/google-gemini/demolab/tree/HEAD/skills/gemini-frontend-design) | Guide la conception et la réalisation de sites web et d'applications web soignés et adaptés au cahier des charges, couvrant mise en page, couleurs, typographie, images sur mesure et animations. | 7.6k | 10.7k | 19 |
| [image-to-code](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/web-design/image-to-code) | Génère d'abord une maquette de site web sous forme d'image, puis la construit en code. | 10.4k |  | 18 |
| [landing-page-design](https://github.com/elayadesign/ai-design-skills/tree/HEAD/skills/landing-page-design) | Système complet pour concevoir des landing pages à fort taux de conversion : questions de cadrage, structure de page, choix de mise en page, rédaction orientée conversion, SEO et règles visuelles strictes. | 17.6k |  | 17 |
| [refactoring-ui](https://github.com/wondelai/skills/tree/HEAD/refactoring-ui) | Analyse et corrige la hiérarchie visuelle, les espacements, les couleurs et la profondeur des interfaces web, à l'aide d'échelles contraintes et d'une conception d'abord en niveaux de gris. | 3.4k | 12.6k | 15 |
| [web-typography](https://github.com/wondelai/skills/tree/HEAD/web-typography) | Aide à choisir, associer et mettre en œuvre des polices web pour améliorer la lisibilité, avec la longueur de ligne, l'interlignage, la hiérarchie et le chargement des polices. | 3.4k | 11.5k | 14 |
| [design-first-ui-prompting](https://github.com/MengTo/Skills/tree/HEAD/agent-skills/ui/design-first-ui-prompting) | Rédige des prompts de génération d'interface utilisateur axés sur le design et fondés sur des spécifications. | 10.4k | 3.1k | 12 |
| [bencium-innovative-ux-designer](https://github.com/bencium/bencium-marketplace/tree/HEAD/bencium-innovative-ux-designer/skills/bencium-innovative-ux-designer) | Développe un langage visuel original fondé sur la typographie pour des marques, des sites ou des produits, la direction étant choisie par l'humain. | 511 | 9.1k | 8 |
| [frontend-app-builder](https://github.com/openai/plugins/tree/HEAD/plugins/build-web-apps/skills/frontend-app-builder) | Compétence d'OpenAI pour créer de zéro de nouvelles applications frontend, tableaux de bord, jeux et interfaces à forte dimension visuelle. | 8.7k | 552 | 7 |

## Revue et finition du design

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/HEAD/skills/web-design-guidelines) | Compétence de Vercel qui examine le code d'interface utilisateur au regard de ses Recommandations d'interface web, accessibilité comprise. | 35.9k | 979k | 81 |
| [better-interface](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-interface) | Examine un écran, un parcours ou une interface sous l'angle de l'accessibilité, de la mise en page, de la rédaction, de la typographie, des couleurs, du soin visuel et des animations, et produit un rapport unique classé par priorité. | 14.1k | 47.8k | 46 |
| [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/HEAD/skills/make-interfaces-feel-better) | Principes d'ingénierie du design pour rendre les interfaces plus soignées. | 4.6k | 80.2k | 42 |
| [design-review](https://github.com/garrytan/gstack/tree/HEAD/design-review) | Contrôle qualité au regard de designer : détecte et corrige les problèmes visuels, d'espacement et de hiérarchie ; --build vérifie l'interface pendant sa création. | 144k |  | 33 |
| [unslop](https://github.com/heydamir/unslop/tree/HEAD/skills/unslop) | Transforme une interface à l'allure générée par IA en une interface conçue avec son propre caractère, en corrigeant l'espacement, les couleurs, les icônes, les textes, la typographie, la mise en page et les visuels en neuf passes. | 29.9k | 11.3k | 32 |
| [web-design-reviewer](https://github.com/github/awesome-copilot/tree/HEAD/skills/web-design-reviewer) | Inspecte visuellement les sites web en cours d'exécution en local ou à distance et corrige dans le code source les problèmes de design responsive, d'accessibilité et de mise en page. | 42.1k | 15k | 31 |
| [antislop-ui](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-ui) | Éloigne les couleurs, la mise en page, les composants et les animations de l'apparence habituelle générée par IA. | 11.4k | 14.2k | 29 |
| [antislop-human](https://github.com/miqdadbadjuber/anti-slop/tree/HEAD/skills/antislop-human) | Rend l'interface utilisable par des personnes aux yeux, mains et équipements différents, en couvrant contraste, clavier, focus, états et indices d'interaction. | 11.4k | 12.5k | 28 |

## Systèmes de design et marque

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [theme-factory](https://github.com/anthropics/skills/tree/HEAD/skills/theme-factory) | Met en forme diapositives, documents, rapports et pages de destination avec des thèmes prêts à l'emploi ou personnalisés. | 208k | 115k | 66 |
| [brand-guidelines](https://github.com/anthropics/skills/tree/HEAD/skills/brand-guidelines) | Applique les couleurs et la typographie d'une marque à tout artefact ; inclut la marque d'Anthropic comme exemple. | 208k | 130k | 65 |
| [design-system](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/cli/assets/skills/design-system) | Jetons de design en trois couches, spécifications de composants et génération de diapositives, issus du projet UI UX Pro Max. | 163k | 71.9k | 56 |
| [higgsfield-brandkit](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-brandkit) | Crée et étend des systèmes visuels de marque complets grâce à la CLI Higgsfield et aux outils locaux déterministes fournis : palettes, marques de logo en SVG, typographie, maquettes… | 2.2k | 176k | 55 |
| [design-md](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-utilities/skills/design-md) | Analyse les projets Stitch et synthétise un système de design sémantique dans des fichiers DESIGN.md. | 18k | 73.1k | 55 |
| [tailwind-design-system](https://github.com/wshobson/agents/tree/HEAD/plugins/frontend-mobile-development/skills/tailwind-design-system) | Conçoit des systèmes de design évolutifs avec Tailwind CSS v4, des design tokens, des bibliothèques de composants et des motifs responsifs. | 43.6k | 78.9k | 51 |
| [bmad-agent-ux-designer](https://github.com/bmad-code-org/bmad-method/tree/HEAD/skills/method/bmad-agent-ux-designer) | Produit des stratégies UX, des kits de marque, des directions visuelles, des maquettes de sites web et des audits d'interface, avec les contrats DESIGN.md, EXPERIENCE.md et BRAND.md. | 56.6k | 31.4k | 47 |
| [better-colors](https://github.com/jakubkrehel/skills/tree/HEAD/skills/better-colors) | Construit et vérifie des systèmes de couleurs en générant des palettes, en nommant des jetons sémantiques, en convertissant les formats et en mesurant le contraste. | 14.1k | 51.1k | 46 |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Fichiers DESIGN.md extraits des sites web de marques connues ; il suffit d'en placer un dans un projet pour reprendre son apparence. | 140k |  | 32 |
| [expo-design-system](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-design-system) | Crée ou étend les tokens de design et les composants réutilisables d'une application Expo, et audite les couleurs, espacements et polices codés en dur. | 4.4k | 27.7k | 31 |
| [design.md](https://github.com/google-labs-code/design.md) | Format ouvert de Google pour décrire une identité visuelle aux agents de codage, avec un linter et l'export de tokens. | 30k |  | 14 |

## Animation et motion design

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [review-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/review-animations) | Examine le code d'animation et de mouvement selon un niveau d'exigence artisanale élevé, issu de la philosophie d'ingénierie du design d'Emil Kowalski. | 65.2k | 381k | 81 |
| [animate](https://github.com/emilkowalski/skills/tree/HEAD/skills/animate) | Crée une animation à partir de zéro, en prenant les décisions dans l'ordre qui détermine si elle paraît juste : faut-il animer, dans quel but, avec quel outil et quels autres choix. | 65.2k | 297k | 80 |
| [improve-animations](https://github.com/emilkowalski/skills/tree/HEAD/skills/improve-animations) | Examine le code d'animation et de mouvement d'une base de code en tant que conseiller senior en mouvement, puis produit un audit priorisé et des plans d'implémentation autonomes destinés à d'autres agents. | 65.2k | 343k | 80 |
| [slack-gif-creator](https://github.com/anthropics/skills/tree/HEAD/skills/slack-gif-creator) | Crée des GIF animés dimensionnés et validés pour Slack. | 208k | 89.5k | 62 |
| [gsap-core](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-core) | Compétence officielle de GSAP pour l'API principale : gsap.to(), from(), fromTo(), easing, duration, stagger, defaults et gsap.matchMedia() (responsive, prefers-reduced-motion). | 19.9k | 115k | 57 |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-scrolltrigger) | Compétence officielle de GSAP pour ScrollTrigger : animations liées au défilement, épinglage (pinning), scrub et déclencheurs. | 19.9k | 110k | 55 |
| [gsap-timeline](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-timeline) | Compétence officielle GSAP pour les timelines : gsap.timeline(), paramètre position, imbrication et lecture. | 19.9k | 106k | 55 |
| [gsap-plugins](https://github.com/greensock/gsap-skills/tree/HEAD/skills/gsap-plugins) | Aide à écrire et à revoir du code utilisant les plugins GSAP, notamment leur enregistrement, le défilement, Flip, Draggable, SVG, le texte et les plugins d'easing. | 19.9k | 102k | 45 |
| [motion-design](https://github.com/LottieFiles/motion-design-skill/tree/HEAD/skills/motion-design) | Applique les principes du motion design pour créer des animations et des transitions à forte portée émotionnelle et techniquement solides. | 4.5k | 36.1k | 35 |
| [interaction-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/interaction-design) | Conçoit et implémente des microinteractions, animations, transitions et schémas de retour utilisateur qui rendent les actions de l'interface plus claires et réactives. | 43.6k | 18.5k | 31 |
| [expo-animation](https://github.com/expo/skills/tree/HEAD/plugins/expo/skills/expo-animation) | Construit des animations React Native et Expo qui s'exécutent sur le thread UI, avec gestes, feuilles, transitions d'écran et retours haptiques. | 4.4k | 26.3k | 31 |
| [transitions](https://github.com/Jakubantalik/transitions.dev/tree/HEAD/skills/transitions-dev) | Transitions CSS prêtes pour la production dans les applications web. | 6.9k |  | 16 |
| [design-motion-principles](https://github.com/kylezantos/design-motion-principles/tree/HEAD/skills/design-motion-principles) | Conçoit des animations d'interface ciblées et audite les animations existantes pour repérer les schémas génériques produits par l'IA, selon les perspectives d'Emil Kowalski, Jakub Krehel et Jhey Tompkins. | 1.7k | 16.7k | 14 |
| [microinteractions](https://github.com/wondelai/skills/tree/HEAD/microinteractions) | Conçoit les petits détails d'interaction, comme les interrupteurs, les états de chargement et la validation de formulaires, couvrant déclencheurs, règles, retours et boucles. | 3.4k | 8.9k | 10 |

## Présentations et documents

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | Crée, lit et modifie des fichiers PowerPoint, y compris les mises en page, les modèles et les notes de l'orateur. | 208k | 278k | 81 |
| [lark-slides](https://github.com/larksuite/cli/tree/HEAD/skills/lark-slides) | Crée et modifie des présentations Feishu Slides, avec ajout, suppression, lecture et remplacement partiel des pages. | 18.4k | 461k | 58 |
| [ppt](https://clawhub.ai/zhj7860/ppt) | Transforme un script de conférence en une présentation HTML verticale et minimaliste tenue dans un seul fichier. |  | 10.8k (ClawHub) | 55 |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Génère des présentations PPTX modifiables, reconstruit le visuel des diapositives, remplit des modèles natifs et améliore des fichiers PPTX existants. | 84.4k | 27.4k | 47 |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Génère des présentations web en un seul fichier HTML à défilement horizontal, avec fonds WebGL, vue présentateur et notes d'orateur, en styles magazine ou suisse. | 31.3k | 30.3k | 40 |
| [powerpoint-pptx](https://clawhub.ai/ivangdavila/skills/powerpoint-pptx) | Facilite la création, l'inspection et la modification de présentations PowerPoint, avec des mises en page, modèles, espaces réservés, notes, graphiques et contrôles visuels fiables. |  | 58.9k (ClawHub) | 39 |
| [slidev](https://github.com/slidevjs/slidev/tree/HEAD/skills/slidev) | Crée et présente des présentations web destinées aux développeurs avec Slidev, en utilisant Markdown, des composants Vue, la coloration du code, des animations et des fonctions interactives. | 49.8k | 14.9k | 38 |
| [nature-paper2ppt](https://github.com/yuan1z0825/nature-skills/tree/HEAD/skills/nature-paper2ppt) | Crée ou améliore un PPTX académique en chinois à partir d'un article scientifique ou de notes, avec figures d'origine et notes de présentation. | 57.1k | 19.2k | 35 |
| [ppt-master](https://github.com/hugohe3/ppt-master/tree/HEAD/skills/ppt-master) | Flux de travail de présentation piloté par l'IA pour générer des présentations PPTX et des diapositives modifiables, reconstruire les visuels des pages et créer des espaces de travail réutilisables Brand/Style/Layout/Deck. | 84.4k |  | 30 |
| [nature-image2ppt](https://github.com/yuan1z0825/nature-skills/tree/HEAD/skills/nature-image2ppt) | Reconstitue des images de diapositives, des captures d'écran, des PDF numérisés et des PPTX composés d'images en PowerPoint à objets modifiables. | 57.1k | 10k | 27 |
| [html-ppt](https://github.com/lewislulu/html-ppt-skill) | Crée des présentations HTML statiques avec 36 thèmes, mises en page et animations, avec navigation au clavier et mode présentateur. | 9.4k | 22.4k | 27 |
| [ppt-keynote](https://github.com/nexu-io/open-design/tree/HEAD/skills/ppt-keynote) | Diapositives de qualité Apple Keynote, une carte par écran, avec navigation au clavier par flèches gauche et droite. | 112k | 3.2k | 23 |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Génère des présentations HTML en un seul fichier avec fonds WebGL et vue présentateur, en deux styles : magazine électronique/encre électronique (serif, chaleureux) et Swiss International (sans, grille). | 31.3k |  | 21 |
| [html-slides](https://github.com/claude-office-skills/skills/tree/HEAD/html-slides) | Crée des présentations HTML avec reveal.js, avec animations par fragments, notes de présentation, coloration du code et thèmes. | 616 | 21.7k | 17 |
| [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Crée des présentations HTML spectaculaires et riches en animations, à partir de zéro ou en convertissant des fichiers PowerPoint. | 34.4k |  | 15 |
| [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | Permet de créer des présentations HTML statiques professionnelles dans de nombreux styles, mises en page et animations, entièrement pilotées par des modèles. | 9.4k |  | 11 |
| [ppt-visual](https://github.com/claude-office-skills/skills/tree/HEAD/ppt-visual) | Conçoit les mises en page des diapositives, les concepts visuels, les palettes de couleurs et les spécifications typographiques pour des présentations PowerPoint plus claires. | 616 | 13.7k | 11 |

## Diagrammes

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [archify](https://github.com/tt-a1i/archify/tree/HEAD/archify) | Crée des diagrammes validés (architecture, séquences, ERD, chronologies) en HTML autonome et analyse le couplage d'un dépôt de code. | 110k | 204k | 67 |
| [json-canvas](https://github.com/obsidianmd/obsidian-skills/tree/HEAD/plugins/obsidian/skills/json-canvas) | Crée et modifie des fichiers JSON Canvas (.canvas) avec des nœuds, des arêtes, des groupes et des connexions. | 58.6k | 83.6k | 60 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/HEAD/skills/diagram-design) | Crée des diagrammes aux couleurs de la marque : architecture, delta d'architecture, état actuel du SI, organigrammes, diagrammes de séquence, machines à états, modèles ER/de données, étapes, chronologies, graphes git, swimlanes et quadrants. | 81.9k | 45.3k | 54 |
| [anatomy](https://github.com/wheresryan22/anatomy) | Crée des figures SVG isométriques détaillées et interactives de machines réelles, qui expliquent une idée technique par le fonctionnement de leurs pièces. | 31.4k | 46.4k | 46 |
| [excalidraw-diagram-generator](https://github.com/github/awesome-copilot/tree/HEAD/skills/excalidraw-diagram-generator) | Génère des diagrammes Excalidraw, tels que des organigrammes, des cartes mentales et des schémas d'architecture, à partir de descriptions en langage naturel au format .excalidraw. | 42.1k | 35.4k | 41 |
| [diagram-generator](https://clawhub.ai/matthewyin/diagram-generator) | Génère et modifie des diagrammes via le serveur mcp-diagram-generator. |  | 32.7k (ClawHub) | 35 |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill) | Crée et modifie des diagrammes draw.io/diagrams.net sous forme de fichiers `.drawio` modifiables. | 11.3k | 9.6k | 23 |
| [plantuml-ascii](https://github.com/github/awesome-copilot/tree/HEAD/skills/plantuml-ascii) | Génère des diagrammes textuels ASCII et Unicode avec PlantUML, adaptés aux terminaux, aux fichiers README et à la documentation versionnée. | 42.1k | 9.8k | 22 |
| [pr-walkthrough](https://github.com/warpdotdev/common-skills/tree/HEAD/.agents/skills/pr-walkthrough) | Génère un parcours statique et interactif en D3 d'une pull request, avec quatre vues canvas alternables pour orienter le relecteur. | 779 | 29.3k | 20 |
| [fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | Crée des schémas techniques SVG précis, exporte en PNG ou en HTML hors ligne, et anime les SVG sémantiques pris en charge en GIF. | 12.2k |  | 19 |
| [excalidraw-diagram](https://github.com/coleam00/excalidraw-diagram-skill) | Génère des diagrammes JSON .excalidraw qui montrent visuellement les relations et les flux, plutôt que de simples boîtes étiquetées. | 5.4k | 9.4k | 10 |

## Images, affiches et logos

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [canvas-design](https://github.com/anthropics/skills/tree/HEAD/skills/canvas-design) | Crée des affiches et des œuvres visuelles au format PNG ou PDF à partir d'une philosophie de design écrite. | 208k | 153k | 69 |
| [algorithmic-art](https://github.com/anthropics/skills/tree/HEAD/skills/algorithmic-art) | Crée de l'art algorithmique avec p5.js, un aléatoire à germe fixe et des paramètres interactifs. | 208k | 105k | 64 |
| [higgsfield-product-photoshoot](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-product-photoshoot) | Génère des images produit de qualité de marque grâce à l'amélioration des prompts de shooting produit Higgsfield sur GPT Image 2 / gpt_image_2. Nécessite un compte sur un service externe. | 2.2k | 265k | 56 |
| [higgsfield-youtube-thumbnail](https://github.com/higgsfield-ai/skills/tree/HEAD/higgsfield-youtube-thumbnail) | Crée des miniatures YouTube et des couvertures de vidéo verticale à fort taux de clics via Higgsfield CLI. Nécessite un compte sur un service externe. | 2.2k | 170k | 55 |
| [banner-design](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/HEAD/.claude/skills/banner-design) | Conçoit des bannières pour les réseaux sociaux, les publicités, les bandeaux d'accueil de sites web et l'impression, avec plusieurs directions artistiques et des visuels fournis ou générés. | 163k | 67.7k | 55 |
| [baoyu-image-gen](https://github.com/jimliu/baoyu-skills/tree/HEAD/skills/baoyu-image-gen) | Génère des images avec plusieurs fournisseurs d'IA, avec images de référence, formats d'image et lots à partir de fichiers de prompts enregistrés. Nécessite un compte sur un service externe. | 28.4k | 35.2k | 41 |
| [baoyu-infographic](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-infographic) | Génère des infographies professionnelles avec 21 types de mise en page et 22 styles visuels. | 28.4k | 34.6k | 41 |
| [baoyu-cover-image](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-cover-image) | Génère des images de couverture d'articles selon 5 dimensions (type, palette, rendu, texte, ambiance), en combinant 11 palettes de couleurs et 7 styles de rendu. | 28.4k | 33.5k | 40 |
| [baoyu-article-illustrator](https://github.com/JimLiu/baoyu-skills/tree/HEAD/skills/baoyu-article-illustrator) | Analyse la structure de l'article, repère les passages nécessitant des visuels et génère des illustrations selon une approche en trois dimensions Type × Style × Palette. | 28.4k | 33.3k | 40 |
| [story-cover](https://github.com/zenstory-ai/oh-story-claudecode/tree/HEAD/skills/story-cover) | Crée des invites de couverture de roman et génère des images avec le titre et le nom d'auteur, adaptées au genre et à la plateforme. | 9.4k | 20.2k | 32 |
| [poster-hero](https://github.com/nexu-io/open-design/tree/HEAD/skills/poster-hero) | Affiche verticale ou image de partage de style Moments à fort impact visuel. | 112k | 3.3k | 23 |
| [image-generation](https://clawhub.ai/ivangdavila/skills/image-generation) | Améliore la génération et l'édition d'images par IA en choisissant le bon modèle, en rédigeant de meilleurs prompts et en contrôlant le style. |  | 13.7k (ClawHub) | 19 |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/tree/HEAD/skills/logo-design) | Conception professionnelle de logos et de marques, du brief jusqu'aux fichiers de production. | 9.3k |  | 13 |

## Vidéo

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [hyperframes](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/hyperframes) | Crée, modifie et rend des vidéos écrites en HTML : films de lancement, vidéos explicatives, sous-titres, graphiques et cartons de titre. | 102k | 1.9M | 96 |
| [slideshow](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/slideshow) | Crée un diaporama HyperFrames pour présenter en direct, avec révélations progressives, zones interactives et mode présentateur. | 102k | 661k | 90 |
| [style-sampling](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/style-sampling) | Crée une nouvelle vidéo dans un style HyperFrames éprouvé, comme les montages en collage, les explications financières ou scientifiques. Nécessite un compte sur un service externe. | 102k | 427k | 89 |
| [figma](https://github.com/heygen-com/hyperframes/tree/HEAD/skills/figma) | Importe les ressources Figma, les jetons de marque et les cadres de storyboard dans une vidéo HyperFrames. Nécessite un compte sur un service externe. | 102k | 568k | 88 |
| [remotion-best-practices](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-best-practices) | Point d'entrée vers les compétences Remotion pour créer des vidéos en React. | 9.3k | 1.1M | 81 |
| [remotion-render](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-render) | Exporte une vidéo, une image fixe ou une timeline modifiable de Remotion. Nécessite un compte sur un service externe. | 9.3k | 579k | 78 |
| [remotion-captions](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-captions) | Transcrit, affiche et anime les sous-titres dans les vidéos Remotion. | 9.3k | 575k | 78 |
| [remotion-create](https://github.com/remotion-dev/skills/tree/HEAD/skills/remotion-create) | Lance un nouveau projet vidéo Remotion. | 9.3k | 575k | 77 |
| [remotion](https://github.com/google-labs-code/stitch-skills/tree/HEAD/plugins/stitch-build/skills/remotion) | Génère des vidéos de démonstration à partir de projets Stitch avec Remotion, avec transitions fluides, zoom et superpositions de texte. | 18k | 47.9k | 49 |
| [video](https://clawhub.ai/coreyhaines31/skills/video) | Aide à produire des vidéos marketing avec des modèles de génération par IA, des avatars IA et des cadres programmatiques comme Remotion et Hyperframes. |  | 109k (ClawHub) | 45 |
| [remotion-video-toolkit](https://clawhub.ai/shreefentsar/skills/remotion-video-toolkit) | Fournit des règles pour créer des vidéos par programmation avec Remotion et React, couvrant l'animation, le rendu, les sous-titres, les graphiques et les médias. |  | 24k (ClawHub) | 26 |
| [openmotion](https://github.com/nexu-io/openmotion/tree/HEAD/skills/openmotion) | Crée et modifie des vidéos avec OpenMotion, et construit des jeux jouables dans le navigateur avec OpenGame. Nécessite un compte sur un service externe. | 19.8k |  | 22 |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Courts films d'animation et vidéos explicatives guidés par la direction artistique : 36 styles testés, 16 recettes transférables et rendu local. | 8.7k |  | 16 |
| [video-generation-cellcog](https://clawhub.ai/cellcog/skills/video-generation-cellcog) | Génère des vidéos d'une durée maximale de 4 minutes à partir d'un seul prompt, avec scénario, voix off, musique, présentateurs en synchronisation labiale et montage. Nécessite un compte sur un service externe. |  | 10.7k (ClawHub) | 6 |

## Style Apple et interfaces mobiles

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [apple-design](https://github.com/emilkowalski/skills/tree/HEAD/skills/apple-design) | L'approche d'Apple en matière de conception d'interfaces et de mouvements fluides et physiques, adaptée au web. | 65.2k | 378k | 81 |
| [mobile-ios-design](https://github.com/wshobson/agents/tree/HEAD/plugins/ui-design/skills/mobile-ios-design) | Guide la création d'interfaces iOS natives avec SwiftUI, conformes aux Human Interface Guidelines d'Apple. | 43.6k | 26.2k | 34 |
| [swiftui-expert-skill](https://github.com/avdlee/swiftui-agent-skill/tree/HEAD/skills/swiftui-expert-skill) | Guide l'écriture, la revue et la refactorisation du code SwiftUI pour iOS et macOS, couvrant l'état, la mise en page, les performances, l'animation et la migration d'API. | 4k | 38.4k | 33 |
| [mobile-app-ui-design](https://github.com/ceorkm/mobile-app-ui-design) | Guide la conception d'écrans, de parcours et de composants d'applications mobiles soignés, en appliquant des principes UI/UX éprouvés pour la typographie, les espacements et les couleurs. | 706 | 15.5k | 19 |
| [ios-hig-design](https://github.com/wondelai/skills/tree/HEAD/ios-hig-design) | Améliore les interfaces iOS pour les rendre natives et accessibles, en appliquant les Apple Human Interface Guidelines à la mise en page, la navigation, la typographie, la couleur et les contrôles. | 3.4k | 10.6k | 12 |
| [appllama-app-design-skill](https://github.com/appllama/appllama-skills/tree/HEAD/skills/appllama-app-design-skill) | Guide la création d'écrans d'application Expo et React Native à l'aspect natif, en suivant les conventions de plateforme, les règles de navigation et une animation maîtrisée. | 6.1k | 7.9k | 11 |

## Graphiques et visualisation de données

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [data-visualization](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/data-visualization) | Guide le choix des graphiques, le code de visualisation en Python et les bonnes pratiques de design et d'accessibilité pour des visualisations de données plus claires. | 38k | 16.7k | 29 |
| [frame-data-chart-nyt](https://github.com/nexu-io/open-design/tree/HEAD/skills/frame-data-chart-nyt) | Typographie de la rédaction du NYT, animation d'apparition échelonnée et graphiques de qualité éditoriale (courbes, barres ou bandes de plage). | 112k | 3k | 22 |
| [build-dashboard](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data/skills/build-dashboard) | Crée un tableau de bord HTML interactif et autonome avec graphiques, filtres et tableaux triables, ouvrable directement dans le navigateur. | 38k | 10.4k | 22 |

## 3D et modélisation

| Skill | Ce qu’il fait | Étoiles | Installations | Popularité |
| --- | --- | ---: | ---: | ---: |
| [godot-3d-essentials](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/godot/godot-3d-essentials) | Configure les scènes 3D de Godot 4.7 avec caméras, lumières, environnement, matériaux et GridMap, et les vérifie en mode headless pour repérer les maillages sombres ou invisibles. | 15.1k | 22.5k | 37 |
| [cad](https://github.com/earthtojake/text-to-cad/tree/HEAD/skills/cad) | Conçoit et modifie des CAO 3D : pièces paramétriques, assemblages, mécanismes et profils de coupe 2D, écrits en Python build123d et affichés en direct dans la visionneuse text-to-cad. | 28.7k | 16.5k | 36 |
| [threejs-gltf-loading](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-gltf-loading) | Charge des modèles glTF et GLB dans three.js avec les décodeurs DRACO, Meshopt et KTX2, et lit leurs animations. | 15.1k | 20.7k | 36 |
| [threejs-scene-setup](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-scene-setup) | Configure une scène three.js r187 simple (import map, caméra, moteur de rendu, boucle de rendu, redimensionnement et OrbitControls) et corrige les canevas noirs. | 15.1k | 20.6k | 36 |
| [threejs-animation](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-animation) | Ajoute aux scènes three.js, sur WebGL ou WebGPU, des animations par images clés, squelettiques et par morph targets, un mouvement procédural et le mélange de clips. | 5.2k | 44.3k | 35 |
| [threejs-fundamentals](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-fundamentals) | Met en place des scènes Three.js sur WebGL ou WebGPU, avec brouillard, caméras, mappage tonal, boucle d'animation, hiérarchies d'objets et transformations. | 5.2k | 40.9k | 35 |
| [threejs-shaders](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-shaders) | Écrit des shaders GLSL de sommets et de fragments personnalisés pour three.js, avec uniforms, varyings, instanciation et matériaux à nœuds TSL sur WebGPU. | 5.2k | 38.2k | 34 |
| [threejs-materials](https://github.com/cloudai-x/threejs-skills/tree/HEAD/skills/threejs-materials) | Aide à choisir et configurer les matériaux three.js, du mode sans éclairage et PBR au toon, aux points et aux lignes, avec leurs équivalents node materials WebGPU et TSL. | 5.2k | 37.5k | 33 |
| [threejs-materials-lighting](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/HEAD/skills/web-engines/threejs-materials-lighting) | Éclaire et ombre les scènes three.js r187 avec des matériaux standard, physiques et sans éclairage, des ombres, un éclairage d'environnement HDR et le mappage tonal. | 15.1k | 20.6k | 31 |
| [img2threejs](https://github.com/img2threejs/img2threejs) | Transforme des images de référence en fichiers GLB texturés grâce à un générateur, un nettoyage dans Blender et une revue de ressemblance avec le modèle hôte. | 23.2k | 4k | 26 |
| [hairline-adopt](https://github.com/lucasmarkes/hairline/tree/HEAD/skills/hairline-adopt) | Reconstruit un dessin SVG en figure isométrique à traits sur le moteur de Hairline, avec un geste qui répond au pointeur. | 4.9k | 8k | 14 |
| [blender](https://github.com/arjun988/blender-skills/tree/HEAD/.claude/skills/blender-modeler) | Spécialiste central de la modélisation dans Blender pour le mode Édition, les modificateurs, les collections, la modélisation de précision et l'organisation des scènes. | 7.5k |  | 9 |

<sub>Les étoiles et les installations sont mises à jour chaque semaine. Dernière mise à jour : 2026-12-14.</sub>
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
