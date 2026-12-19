---
title: "Ni les MCP ni les skills ne feront passer le SDLC agentique à l'échelle. Un moment iPhone, si."
date: 2026-12-19T10:00:00+01:00
lastmod: 2026-12-19T10:00:00+01:00
draft: false
slug: "mcps-and-skills-wont-scale-the-agentic-sdlc"
keywords: ["ingénierie agentique", "ADLC", "harnais", "plateforme", "golden path", "MCP", "skills", "A2A", "AP2"]
summary: >
  L'iPhone n'a pas gagné grâce à ses API. Il a gagné quand un appareil devenu commodité, un App Store et un geste partagé se sont rencontrés. Le SDLC agentique a déjà son noyau : le harnais. Ce qui lui manque, c'est l'App Store, et des applications agentiques qui valent la peine d'être distribuées. Le maillage d'agents qui se rémunèrent entre eux viendra, mais en dernier.
tags: ["AI", "agents", "architecture", "plateforme", "ingénierie-agentique"]
categories: []
author: "Olivier Wulveryck"
comment: false
toc: true
autoCollapseToc: false
contentCopyright: false
reward: false
mathjax: false
---

*Il y a environ six mois, j'écrivais sur des agents IA qui refusent de travailler tant qu'ils ne sont pas payés. Je pensais sincèrement que la prochaine étape pour faire tourner le SDLC agentique à l'échelle (dans les grandes entreprises) consistait à créer un runtime agentique permettant de découpler les agents des humains, en plaçant l'humain sur la boucle plutôt que dans la boucle. La solution aurait été de faire tourner les agents hors du poste de travail (avec le bénéfice de la centralisation). Je me suis trompé : pas sur la destination, mais sur l'ordre. L'iPhone n'a pas gagné grâce à ses API. Il a gagné quand un appareil devenu commodité, un App Store et un geste partagé se sont rencontrés. Le SDLC agentique a déjà son noyau : le harnais. Ce qui lui manque, c'est l'App Store, et des applications agentiques qui valent la peine d'être distribuées.*

## En résumé

Cette année, j'ai écrit les morceaux d'un système d'exploitation agentique sans le voir : la gouvernance dans la boucle, un registre de skills, un maillage d'agents qui se rémunèrent entre eux. Cet article les assemble en trois idées.

1. **Le harnais[^1] est un noyau, et c'est une bonne nouvelle qu'il devienne une commodité.** Comme le noyau d'un OS, il fait tourner les boucles agentiques. Il est indispensable, mais la différenciation se déplace vers la distribution et les applications.
2. **À l'échelle, l'ADLC[^2] consiste à distribuer des gestes, pas des connecteurs.** L'enjeu est un App Store d'applications maîtrisées, sécurisées et cohérentes, chacune portant un geste métier, exactement comme l'App Store et les HIG l'ont fait pour l'iPhone.
3. **L'effet de réseau viendra, mais en dernier.** Un maillage d'agents qui se délèguent du travail et se rémunèrent, c'est la couche des applications sociales. Elle n'émerge qu'une fois le noyau et la distribution considérés comme acquis.

## Je me suis trompé

En juin, j'écrivais sur des agents distribués qui communiqueraient entre eux et refuseraient de travailler tant qu'ils ne seraient pas payés[^3]. L'idée centrale était un maillage d'agents dans lequel chaque agent peut déléguer des tâches à d'autres agents. L'un des bénéfices est de pouvoir optimiser les agents en efficacité et en efficience. Chaque agent serait pensé comme un produit, au sens du product management : conçu, mesuré et amélioré autour de la valeur qu'il délivre, et non des tâches qu'il exécute.

Je le présentais comme le futur proche. Je me suis trompé. Pas sur la cible, mais sur le timing. Bien sûr, le futur proche à l'ère agentique, c'est au moins un an, mais je raisonnais en mois pour les plus performants.

Le problème n'est pas le calendrier ; c'est la pièce manquante.

Pour illustrer la suite de cet article, revenons au début de la révolution numérique, en 2007, à la naissance de l'iPhone.

### Ce que 20 ans d'économie de l'iPhone m'ont appris

Soyons honnêtes : en 2007, l'iPhone était une révolution, mais il n'a pas inventé grand-chose techniquement. Sa vraie valeur a été de mettre un ordinateur dans toutes les poches, jusqu'à ce que cet ordinateur devienne une commodité. Sur cette commodité, Apple a construit ce qui a vraiment changé la donne : l'App Store. L'application mobile est devenue la brique de base d'une nouvelle économie, et un incontournable à mesure que l'usage nomade devenait la norme.

En parallèle, une seconde chaîne mûrissait : les réseaux mobiles devenaient assez fiables pour être considérés comme acquis.

Quand les deux chaînes se sont rencontrées, les applications sociales sont nées : le cœur de l'effet de réseau qui alimente cette économie. Instagram n'est sorti qu'en 2010, trois ans après l'iPhone.

La règle est simple (et une carte de Wardley la rendrait visible, mais c'est une autre histoire) : un nouvel usage ne peut émerger qu'une fois que ce dont il dépend est devenu une commodité.

Appliquons cela à la disruption actuelle, le SDLC agentique, et le maillage apparaît comme la dernière étape : celle qui libère toute la valeur de la transformation. Mais il dépend de jalons qui doivent être atteints avant, dans l'ordre : le harnais doit devenir un noyau banalisé, une couche de distribution doit émerger, et des applications agentiques spécialisées doivent être conçues et utilisées. Alors seulement, les agents se parleront à l'échelle.

L'histoire de l'iPhone nous enseigne donc l'ordre. Mais où en sommes-nous aujourd'hui dans l'exploitation du système agentique, au moins appliqué au SDLC ?

## Le système d'exploitation agentique

### Le harnais est un noyau

Dans un système d'exploitation, le noyau est ce qui isole et orchestre l'accès aux ressources physiques. Personne n'utilise un ordinateur pour la valeur de son noyau. C'est simplement un composant obligatoire, qui est là et qui rend service aux programmes qui apportent de la valeur : les applications qui « appliquent un geste ».

Le harnais joue ce rôle pour les agents : il fait tourner une boucle qui capte une intention, planifie une action, agit, observe ce qui a été fait, et boucle jusqu'à ce que l'intention soit pleinement appliquée.

Le harnais est aussi le régulateur : il décide de ce qui est autorisé dans quel contexte. C'est là que se situe la frontière : le harnais est-il simplement le code qui fait tourner la boucle de manière sécurisée, ou aussi les directives, posées par l'utilisateur, qui instruisent et protègent la boucle ? Gardons ce débat pour un autre article et retenons une définition : le harnais est, au fond, le produit qui fait tourner la boucle de manière sécurisée.

Et ce harnais existe dans plusieurs produits : Claude Code, OpenCode, Antigravity, Codex… et soyons honnêtes, ils sont en grande partie interchangeables : le harnais devient une commodité.

Mais un noyau sans espace applicatif ne sert à rien. Pour être pleinement utile, il ne suffit pas d'avoir des agents capables d'agir en autonomie et de créer des applications pour chaque geste ; il faut un système d'exploitation agentique complet, avec des produits agentiques distribués aux côtés du noyau.

### La distribution, c'est l'App Store

De même que toute la puissance de l'iPhone n'est pas dans le téléphone mais dans les applications qu'on utilise dessus, la vraie puissance du harnais n'est pas ce qu'il sait faire, mais ce qu'il va réellement faire pour vous. Et ce qu'il fait pour vous, dans le contexte du SDLC, c'est interagir avec le système d'information pour construire du logiciel fiable et efficace.

Pour distribuer ces applications, il faut une distribution : une sorte d'App Store à l'échelle de l'entreprise, qui distribue ces éléments avec la confiance qu'ils sont adaptés et validés pour votre besoin.

Mais une distribution qui ne contiendrait que des connecteurs serait un magasin, pas un App Store. Elle ne ferait jamais du système agentique une plateforme, et ne transformerait donc pas l'entreprise.

## Distribuer des produits, pas des connecteurs

Un MCP est un connecteur : un outil, une API. Une skill est un geste. Un produit est la solution à un problème, matérialisée par une équipe.

Ce dont nous avons besoin, ce sont de produits agentiques, et nous devons distribuer des produits qui respectent des lignes directrices agentiques.

L'iPhone n'a pas gagné parce qu'il avait le meilleur SDK. Il a gagné parce qu'un swipe voulait dire la même chose partout. Les Human Interface Guidelines d'Apple jouent ce rôle depuis 1987 : une grammaire commune de la manière dont une application doit se comporter. Apprenez à utiliser une app, et vous savez les utiliser toutes.

C'est le vrai défi de l'ADLC à l'échelle : intégrer un ensemble de produits qui partagent le même geste, la manière agentique de travailler.

C'est à ce moment-là que le système d'exploitation de l'ADLC sera complet.

Donc : un système d'exploitation, plusieurs producteurs, plusieurs consommateurs, un geste commun. Nous dessinons les contours d'une plateforme. Mais ici, l'objectif n'est pas de vendre plus. Alors comment crée-t-elle davantage de valeur pour l'entreprise ?

## Une plateforme sans marché

Pour Sangeet Paul Choudary[^4], une plateforme ne produit rien : elle met en relation des producteurs et des consommateurs, de manière répétée et efficace. Au sein d'une entreprise, le cadre s'applique : des producteurs travaillent chacun sur un geste, et les équipes digitales le consomment.

Mais la ressemblance s'arrête là. Nous ne cherchons pas à attirer plus de consommateurs ni à générer plus de transactions. Nous cherchons à diffuser une pratique. Le bon parallèle est le golden path[^5] : la route outillée et accompagnée que l'on emprunte parce qu'elle est plus simple, pas parce qu'elle est obligatoire.

Ici, les garde-fous jouent le rôle des barrières sur un circuit de Formule 1 : bien placées, elles permettent d'aller plus vite[^6]. Le geste accélère. La métrique change donc : on ne compte plus les transactions, on mesure l'étendue de l'adoption du geste.

Et c'est précisément quand ce geste devient banal que le réseau peut émerger.

## L'effet de réseau

Une fois le noyau et la distribution devenus des commodités, la seconde chaîne peut rejoindre la première. Les agents délégueront du travail d'une application à une autre, entre équipes, et la question de qui paie quoi reviendra. C'est là qu'A2A et AP2 trouveront leur place.

Ce sera le moment de travailler ensemble à l'échelle, et de véritables effets de réseau entre producteurs de gestes. Comme le souligne Choudary, l'effet de réseau ne dépend plus de la taille des bases de producteurs et de consommateurs, mais de la qualité des interactions que la plateforme rend possibles[^7].

Les protocoles devront s'adapter eux aussi. AP2 a été conçu pour le e-commerce : en interne, une partie du flux de paiement est inutile. Je l'ai gardé pour la démo.

> **Le maillage n'était pas une erreur. C'était la couche suivante.**

## Sources

Articles du blog cités (en anglais) :

- [What Happens When AI Agents Refuse to Work Until They're Paid](https://blog.owulveryck.info/2026/06/25/from-isolated-agents-to-agentic-mesh-orchestrating-sdlc-with-a2a-and-ap2.html) (maillage, A2A, AP2)
- [Codifying the Rules: Building the Platform Behind the Agentic SDLC](https://blog.owulveryck.info/2026/07/02/sdlc-team-topologies.html)
- [The Amplified Agentic Loop: Guardrails as Accelerators](https://blog.owulveryck.info/2026/07/07/amplified-agentic-loop.html)
- [The Governed Skills Registry](https://blog.owulveryck.info/2026/07/08/governed-skills-registry.html)
- [La menace agentique](https://blog.owulveryck.info/fr/2026/10/08/la-menace-agentique.html)

Références externes :

- [Platform Revolution](https://ide.mit.edu/publication/platform-revolution) — Parker, Van Alstyne, Choudary
- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines)
- [Spotify — Golden Paths](https://engineering.atspotify.com/2020/8/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem)
- [Learn Wardley Mapping](https://learnwardleymapping.com/)

[^1]: **Harnais** (*harness*) : le runtime qui fait tourner un agent. Il orchestre la boucle (capter, planifier, agir, observer), fournit les outils et gère le contexte et les permissions. Exemples : Claude Code, le mode agent de GitHub Copilot.

[^2]: **ADLC** (*Agentic Development Lifecycle*) : le cycle de vie du développement logiciel une fois l'implémentation confiée aux agents. Les humains cadrent, les agents exécutent, la plateforme gouverne.

[^3]: [What Happens When AI Agents Refuse to Work Until They're Paid](https://blog.owulveryck.info/2026/06/25/from-isolated-agents-to-agentic-mesh-orchestrating-sdlc-with-a2a-and-ap2.html), juin 2026.

[^4]: **Sangeet Paul Choudary**, co-auteur avec Geoffrey Parker et Marshall Van Alstyne de [Platform Revolution](https://ide.mit.edu/publication/platform-revolution) (2016). Le livre montre comment des plateformes comme Uber, Airbnb ou Apple utilisent la technologie pour mettre en relation producteurs et consommateurs.

[^5]: **Golden path** : un concept popularisé par Spotify pour lutter contre la fragmentation des pratiques entre équipes autonomes. Voir [How We Use Golden Paths to Solve Fragmentation in Our Software Ecosystem](https://engineering.atspotify.com/2020/8/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem). Netflix parle de *paved road*.

[^6]: Une image développée dans [The Amplified Agentic Loop](https://blog.owulveryck.info/2026/07/07/amplified-agentic-loop.html).

[^7]: [The platform business model: An introduction](https://searchcio.techtarget.com/news/4500250534/The-platform-business-model-An-introduction), TechTarget, intervention de Choudary au MIT Platform Strategy Summit.
