---
title: "Ni les MCP ni les skills ne feront passer le SDLC agentique à l'échelle. Un moment iPhone, si."
date: 2026-12-19T10:00:00+01:00
lastmod: 2026-12-19T10:00:00+01:00
draft: false
slug: "mcps-and-skills-wont-scale-the-agentic-sdlc"
keywords: ["ingénierie agentique", "ADLC", "harnais", "plateforme", "golden path", "MCP", "skills", "A2A", "AP2"]
summary: >
  L'iPhone n'a pas gagné grâce à ses API. Il a gagné quand un appareil devenu commodité, un App Store et un geste partagé se sont rencontrés. Le SDLC agentique a déjà son noyau : le harnais. Ce qui lui manque, c'est l'App Store, et des produits agentiques qui valent la peine d'être distribués. Le maillage d'agents qui se rémunèrent entre eux viendra, mais en dernier.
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

*Il y a environ six mois, j'écrivais sur des agents IA qui refusent de travailler tant qu'ils ne sont pas payés. Je pensais sincèrement que la prochaine étape pour faire tourner le SDLC agentique à l'échelle relevait de l'infrastructure : un runtime agentique centralisé, hors du poste de travail, où les agents pourraient se retrouver, se déléguer du travail et garder l'humain sur la boucle plutôt que dans la boucle. Je me suis trompé : pas sur la destination, mais sur l'ordre. L'iPhone n'a pas gagné grâce à ses API. Il a gagné quand un appareil devenu commodité, un App Store et un geste partagé se sont rencontrés. Le SDLC agentique a déjà son noyau : le harnais. Ce qui lui manque, c'est l'App Store, et des produits agentiques qui valent la peine d'être distribués.*

## En résumé

Cette année, j'ai écrit les morceaux d'un système d'exploitation agentique sans le voir : la gouvernance dans la boucle, un registre de skills, un maillage d'agents qui se rémunèrent entre eux. Cet article les assemble en trois idées.

1. **Le harnais[^1] est un noyau, et c'est une bonne nouvelle qu'il devienne une commodité.** Comme le noyau d'un OS, il fait tourner les boucles agentiques. Il est indispensable, mais la différenciation se déplace vers la distribution et les applications.
2. **À l'échelle, l'ADLC[^2] consiste à distribuer des gestes, pas des connecteurs.** L'enjeu est un App Store de produits maîtrisés, sécurisés et cohérents, chacun portant un geste métier, exactement comme l'App Store et les HIG l'ont fait pour l'iPhone. Les MCP et les skills sont la matière première, pas la réponse.
3. **L'effet de réseau viendra, mais en dernier.** Un maillage d'agents qui se délèguent du travail et se rémunèrent, c'est la couche des applications sociales. Elle n'émerge qu'une fois le noyau et la distribution considérés comme acquis.

## Je me suis trompé

En juin, j'écrivais sur des agents distribués qui communiqueraient entre eux et refuseraient de travailler tant qu'ils ne seraient pas payés[^3]. L'idée centrale était un maillage d'agents dans lequel chaque agent peut déléguer des tâches à d'autres agents. L'un des bénéfices est de pouvoir optimiser les agents en efficacité et en efficience. Chaque agent serait pensé comme un produit, au sens du product management : conçu, mesuré et amélioré autour de la valeur qu'il délivre, et non des tâches qu'il exécute.

Je le présentais comme le futur proche, quelque chose que les plus performants atteindraient en quelques mois. Je me suis trompé. Pas sur la cible, ni vraiment sur le calendrier : le problème, c'est une pièce manquante.

Pour illustrer la suite de cet article, revenons au début de la révolution numérique, en 2007, à la naissance de l'iPhone.

### Ce que 20 ans d'économie de l'iPhone m'ont appris

Soyons honnêtes : en 2007, l'iPhone était une révolution, mais il n'a pas inventé grand-chose techniquement. Sa vraie valeur a été de mettre un ordinateur dans toutes les poches. Un an plus tard, Apple ouvrait ce qui a vraiment changé la donne : l'App Store. Les applications existaient dès lors, mais l'économie des apps n'a décollé que lorsque le smartphone lui-même est devenu une commodité, un appareil que tout le monde possédait et auquel personne ne pensait plus. L'application mobile est alors devenue la brique de base d'une nouvelle économie, et un incontournable à mesure que l'usage nomade devenait la norme.

En parallèle, une seconde chaîne mûrissait : les réseaux mobiles devenaient assez fiables pour être considérés comme acquis.

Quand les deux chaînes se sont rencontrées, les applications sociales sont nées : le cœur de l'effet de réseau qui alimente cette économie. Instagram n'est sorti qu'en 2010, trois ans après l'iPhone.

La règle est simple (et une carte de Wardley la rendrait visible, mais c'est une autre histoire) : un nouvel usage peut apparaître tôt, mais il ne passe à l'échelle qu'une fois que ce dont il dépend est devenu une commodité.

Appliquons cela à la disruption actuelle, le SDLC agentique, et le maillage apparaît comme la dernière étape : celle qui libère toute la valeur de la transformation. Mais il dépend de jalons qui doivent être atteints avant, dans l'ordre : le harnais doit devenir un noyau banalisé, une couche de distribution doit émerger, et des produits agentiques spécialisés doivent être conçus et utilisés. Alors seulement, les agents se parleront à l'échelle.

Voici la correspondance que j'utiliserai dans la suite de cet article :

| Ère de l'iPhone | SDLC agentique |
|---|---|
| Le smartphone, un appareil devenu commodité | Le harnais, un noyau banalisé |
| L'App Store | Une distribution de produits agentiques à l'échelle de l'entreprise |
| Les Human Interface Guidelines | Des lignes directrices agentiques : le geste partagé |
| Des réseaux mobiles fiables | L'interopérabilité : des protocoles d'agent à agent (A2A, AP2) et un runtime partagé où les agents peuvent se retrouver |
| Les applications sociales | Le maillage : des agents qui se délèguent du travail et se rémunèrent |

L'histoire de l'iPhone nous enseigne donc l'ordre. Mais où en sommes-nous aujourd'hui dans l'exploitation du système agentique, au moins appliqué au SDLC ?

## Le système d'exploitation agentique

### Le harnais est un noyau

Dans un système d'exploitation, le noyau est ce qui isole et orchestre l'accès aux ressources physiques. Personne n'utilise un ordinateur pour la valeur de son noyau. C'est simplement un composant obligatoire, qui est là et qui rend service aux programmes qui apportent de la valeur : les applications qui « appliquent un geste ».

Le harnais joue ce rôle pour les agents : il fait tourner une boucle qui capte une intention, planifie une action, agit, observe ce qui a été fait, et boucle jusqu'à ce que l'intention soit pleinement appliquée.

Le harnais est aussi le régulateur : il décide de ce qui est autorisé dans quel contexte. C'est là que se situe la frontière : le harnais est-il simplement le code qui fait tourner la boucle de manière sécurisée, ou aussi les directives, posées par l'utilisateur, qui instruisent et protègent la boucle ? Retenons une définition : le harnais est le produit qui fait tourner la boucle de manière sécurisée. Les directives appartiennent à ce qui tourne au-dessus, et nous verrons que c'est précisément là que la distribution gagne sa confiance.

Et ce harnais existe dans plusieurs produits : Claude Code, OpenCode, Antigravity, Codex… Soyons honnêtes : pour la boucle elle-même, ils sont en grande partie interchangeables. Le harnais devient une commodité.

Pas complètement, toutefois. Les formats de plugins, les hooks et les modèles de permissions diffèrent encore d'un harnais à l'autre, et c'est plus important qu'il n'y paraît. Une entreprise ne pariera pas ses pratiques sur un seul éditeur : ce qu'elle distribue doit tourner sur le harnais qu'utilisent ses équipes, quel qu'il soit. C'est la convergence des formats ouverts (MCP pour les connecteurs, des formats partagés pour les skills) qui fait du harnais une vraie commodité. D'ici là, la portabilité est la première exigence de toute distribution.

Mais un noyau sans espace applicatif ne sert à rien. Pour être pleinement utile, il ne suffit pas d'avoir des agents capables d'agir en autonomie et de créer des applications pour chaque geste ; il faut un système d'exploitation agentique complet, avec des produits agentiques distribués aux côtés du noyau.

### La distribution, c'est l'App Store

De même que toute la puissance de l'iPhone n'est pas dans le téléphone mais dans les applications qu'on utilise dessus, la vraie puissance du harnais n'est pas ce qu'il sait faire, mais ce qu'il va réellement faire pour vous. Et ce qu'il fait pour vous, dans le contexte du SDLC, c'est interagir avec le système d'information pour construire du logiciel fiable et efficace.

Pour distribuer ces applications, il faut une distribution : une sorte d'App Store à l'échelle de l'entreprise, qui distribue ces éléments avec la confiance qu'ils sont adaptés et validés pour votre besoin.

On pourrait objecter que ce magasin existe déjà : les marketplaces publiques de plugins, de serveurs MCP et de skills grossissent chaque semaine. Mais elles résolvent la disponibilité, pas la confiance. En entreprise, la question n'est pas « existe-t-il un outil pour ça ? » mais « cet outil est-il validé pour notre système d'information, nos règles de sécurité et notre manière de travailler ? ». Une marketplace publique ne peut pas y répondre. Une distribution gouvernée, si : c'est ce que j'appelais le registre de skills gouverné[^4], vu ici du côté du consommateur.

Et une distribution qui ne contiendrait que des connecteurs serait un magasin, pas un App Store. Elle ne ferait jamais du système agentique une plateforme, et ne transformerait donc pas l'entreprise.

## Distribuer des produits, pas des connecteurs

Un MCP est un connecteur : un outil, une API. Une skill est un geste. Un produit est la solution à un problème, matérialisée par une équipe.

Pourquoi les skills ne suffiront-elles pas à elles seules ? Parce qu'une skill est un geste isolé. Mille skills écrites par mille équipes, chacune avec ses propres conventions, c'est l'équivalent agentique d'un téléphone rempli d'apps qui réinventent chacune le swipe : tout est disponible, rien n'est cohérent. Le coût pour apprendre, faire confiance et gouverner chacune d'elles croît avec leur nombre.

Un produit, c'est autre chose. Il assemble des skills, des connecteurs, des politiques, des évaluations et de la documentation autour d'un problème métier, et une équipe en est propriétaire : elle mesure son adoption, le corrige et le fait évoluer.

Prenons un exemple : « mettre à jour un service vers la nouvelle version du framework de l'entreprise ». En tant que produit, ce n'est pas seulement une skill qui modifie du code. Il vient avec le connecteur vers le registre de paquets interne, les politiques qui disent quelles versions sont autorisées, les évaluations qui prouvent que la mise à jour ne casse pas le build, et une équipe qui rend des comptes quand ça échoue.

Ce dont nous avons besoin, ce sont de produits agentiques, et nous devons distribuer des produits qui respectent des lignes directrices agentiques.

L'iPhone n'a pas gagné parce qu'il avait le meilleur SDK. Il a gagné parce qu'un swipe voulait dire la même chose partout. Les Human Interface Guidelines d'Apple jouent ce rôle depuis 1987 sur le Mac, et dès le départ sur l'iPhone : une grammaire commune de la manière dont une application doit se comporter. Apprenez à utiliser une app, et vous savez les utiliser toutes.

À quoi ressemblerait l'équivalent agentique du swipe ? Quelques pistes :

- **la même manière de cadrer une intention** : chaque produit part d'une intention explicite et de critères de réussite, pas d'un prompt vague ;
- **les mêmes points de contrôle humains** : on sait à l'avance quand un produit va s'arrêter pour demander une validation, et ce qu'il va montrer ;
- **les mêmes preuves** : chaque produit laisse une trace dans un format commun (ce qui a été fait, pourquoi, avec quels tests), de sorte qu'un relecteur peut toutes les lire ;
- **les mêmes garde-fous** : les politiques s'appliquent de la même manière, quel que soit le produit utilisé.

Apprenez à travailler avec un produit agentique, et vous savez travailler avec tous. C'est le vrai défi de l'ADLC à l'échelle : intégrer un ensemble de produits qui partagent le même geste, la manière agentique de travailler.

C'est à ce moment-là que le système d'exploitation de l'ADLC sera complet.

Donc : un système d'exploitation, plusieurs producteurs, plusieurs consommateurs, un geste commun. Nous dessinons les contours d'une plateforme. Mais ici, l'objectif n'est pas de vendre plus. Alors comment crée-t-elle davantage de valeur pour l'entreprise ?

## Une plateforme sans marché

Pour Sangeet Paul Choudary[^5], une plateforme ne produit rien : elle met en relation des producteurs et des consommateurs, de manière répétée et efficace. Au sein d'une entreprise, le cadre s'applique : des producteurs travaillent chacun sur un geste, et les équipes digitales le consomment.

Mais la ressemblance s'arrête là. Nous ne cherchons pas à attirer plus de consommateurs ni à générer plus de transactions. Nous cherchons à diffuser une pratique. Le bon parallèle est le golden path[^6] : la route outillée et accompagnée que l'on emprunte parce qu'elle est plus simple, pas parce qu'elle est obligatoire.

Ici, les garde-fous jouent le rôle des barrières sur un circuit de Formule 1 : bien placées, elles permettent d'aller plus vite[^7]. Le geste accélère. La métrique change donc : on ne compte plus les transactions, on mesure l'étendue de l'adoption du geste.

Et c'est précisément quand ce geste devient banal que le réseau peut émerger.

## L'effet de réseau

Une fois le noyau et la distribution devenus des commodités, la seconde chaîne peut rejoindre la première. Les agents délégueront du travail d'un produit à un autre, entre équipes. C'est aussi là que le runtime centralisé que j'imaginais en juin trouve sa place : les agents ont besoin d'un endroit où se retrouver qui ne soit pas le portable d'un développeur.

Et la question de qui paie quoi reviendra. N'est-ce pas contradictoire avec une plateforme sans marché ? Pas vraiment. La plateforme n'a pas de marché pour ses utilisateurs : les équipes adoptent un geste parce qu'il est plus simple, pas parce qu'elles l'achètent. Mais entre agents, un prix est un signal. Quand un agent délègue une tâche à un autre, quelqu'un consomme des tokens, du calcul et du temps de l'équipe qui maintient le produit. Rendre ce coût visible, comme une refacturation interne mais à l'échelle d'une tâche, c'est ce qui permet aux agents de choisir le chemin le plus efficient. C'est là qu'A2A et AP2 trouveront leur place.

Ce sera le moment de travailler ensemble à l'échelle, et de véritables effets de réseau entre producteurs de gestes. Comme le souligne Choudary, l'effet de réseau ne dépend plus de la taille des bases de producteurs et de consommateurs, mais de la qualité des interactions que la plateforme rend possibles[^8].

Les protocoles devront s'adapter eux aussi. AP2 a été conçu pour le e-commerce : en interne, une partie de son flux de paiement, comme la phase de checkout héritée du panier d'achat, n'est pas strictement nécessaire. Dans mon prototype de juin, j'ai pourtant implémenté le protocole complet, pour montrer le flux de bout en bout.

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

[^2]: **ADLC** (*Agentic Development Lifecycle*) : le SDLC agentique, c'est-à-dire le cycle de vie du développement logiciel une fois l'implémentation confiée aux agents. Les humains cadrent, les agents exécutent, la plateforme gouverne. J'utilise les deux termes indifféremment.

[^3]: [What Happens When AI Agents Refuse to Work Until They're Paid](https://blog.owulveryck.info/2026/06/25/from-isolated-agents-to-agentic-mesh-orchestrating-sdlc-with-a2a-and-ap2.html), juin 2026.

[^4]: [The Governed Skills Registry](https://blog.owulveryck.info/2026/07/08/governed-skills-registry.html), juillet 2026 (en anglais).

[^5]: **Sangeet Paul Choudary**, co-auteur avec Geoffrey Parker et Marshall Van Alstyne de [Platform Revolution](https://ide.mit.edu/publication/platform-revolution) (2016). Le livre montre comment des plateformes comme Uber, Airbnb ou Apple utilisent la technologie pour mettre en relation producteurs et consommateurs.

[^6]: **Golden path** : un concept popularisé par Spotify pour lutter contre la fragmentation des pratiques entre équipes autonomes. Voir [How We Use Golden Paths to Solve Fragmentation in Our Software Ecosystem](https://engineering.atspotify.com/2020/8/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem). Netflix parle de *paved road*.

[^7]: Une image développée dans [The Amplified Agentic Loop](https://blog.owulveryck.info/2026/07/07/amplified-agentic-loop.html).

[^8]: [The platform business model: An introduction](https://searchcio.techtarget.com/news/4500250534/The-platform-business-model-An-introduction), TechTarget, intervention de Choudary au MIT Platform Strategy Summit.
