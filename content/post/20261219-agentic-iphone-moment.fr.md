---
title: "Ni les MCP ni les skills ne feront passer le SDLC agentique à l'échelle. Un moment iPhone, si."
date: 2026-12-19T10:00:00+01:00
lastmod: 2026-12-19T10:00:00+01:00
images: [/assets/agentic-iphone-moment/agentic-app-store.png]
draft: false
slug: "mcps-and-skills-wont-scale-the-agentic-sdlc"
keywords: ["ingénierie agentique", "ADLC", "harnais", "plateforme", "golden path", "MCP", "skills", "A2A", "AP2"]
summary: >
  La plupart des discussions sur le SDLC agentique portent sur le choix du harnais ou sur l'accumulation de MCP et de skills. Cet article défend trois idées. Équiper tout le monde d'un harnais n'est que la première pierre : s'arrêter là, c'est s'arrêter trop tôt. Le passage à l'échelle demande ensuite deux chantiers distincts : une distribution de confiance (un chantier de plateforme) et des produits agentiques qui méritent d'y être distribués (un chantier de produit). Enfin, l'agent-to-agent naîtra du besoin de ces produits de s'appuyer sur des capacités déportées, pas d'une volonté de construire un maillage.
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

*En juin, je décrivais des agents qui refusent de travailler tant qu'ils ne sont pas payés, et je pensais que l'étape suivante était un runtime centralisé où ils pourraient se retrouver. Je me suis trompé, pas sur la destination mais sur l'ordre. L'histoire de l'iPhone le montre : avant les applications sociales, il a fallu un appareil devenu commodité, un App Store et un geste partagé. Le SDLC agentique a son noyau, le harnais, et il est en train d'être mis entre les mains de tous les acteurs du numérique. Mais ce n'est que la première pierre. Pour passer à l'échelle, il lui manque deux choses distinctes : une distribution de confiance, l'équivalent de l'App Store, et des produits agentiques qui méritent d'y être distribués.*

## En résumé

Cette année, j'ai écrit les morceaux d'un système d'exploitation agentique sans le voir : la gouvernance dans la boucle, un registre de skills, un maillage d'agents qui se rémunèrent entre eux. Cet article les assemble en quatre idées. La plupart des discussions portent sur le choix du meilleur harnais ou sur l'accumulation de MCP et de skills ; cet article défend que l'essentiel se joue ailleurs.

1. **Le harnais[^1] est un noyau, et c'est une bonne nouvelle qu'il devienne une commodité.** Comme le noyau d'un OS, il fait tourner les boucles agentiques. Il est indispensable, et son déploiement à tous les acteurs du numérique est en cours. Mais ce n'est que la première pierre : croire la transformation achevée une fois les harnais déployés, c'est le piège de la première pierre. La différenciation se déplace vers la distribution et les produits.
2. **Premier chantier, la plateforme : il manque une distribution de confiance.** Les marketplaces publiques résolvent la disponibilité, pas la confiance. À l'échelle d'une entreprise, il faut l'équivalent d'un App Store : une distribution gouvernée, qui garantit que ce qu'elle propose est validé pour le système d'information.
3. **Second chantier, le produit : ce qu'il faut distribuer, ce sont des produits agentiques, pas des connecteurs.** Les MCP et les skills sont la matière première. À l'échelle, l'ADLC[^2] demande des produits : des gestes assemblés autour d'un problème métier, portés par une équipe, et qui respectent une grammaire commune, comme les HIG pour l'iPhone.
4. **L'agent-to-agent naîtra des produits eux-mêmes.** Demain, les produits agentiques s'appuieront sur des capacités déportées, portées par d'autres équipes. C'est de là que partira le maillage d'agents qui se délèguent du travail et se rémunèrent : la couche des applications sociales, qui arrive en dernier.


## Le maillage n'était pas faux, il était prématuré

En juin, je décrivais un maillage d'agents[^3] : chaque agent peut déléguer une tâche à un autre et se faire rémunérer pour le travail rendu. L'intérêt est de penser chaque agent comme un produit, au sens du product management : conçu, mesuré et amélioré autour de la valeur qu'il délivre, et non des tâches qu'il exécute.

Je le présentais comme un futur proche, à portée de mois pour les organisations les plus performantes. Ce n'est pas le cas, et ce n'est pas une question de maturité technique : les agents savent déjà se parler. Ce qui manque, c'est ce sur quoi le maillage repose : une manière de distribuer, dans toute l'entreprise, des capacités agentiques auxquelles on peut faire confiance. L'histoire de l'iPhone montre pourquoi cette pièce doit arriver avant.

## Un usage ne passe à l'échelle que sur des commodités

Un nouvel usage peut apparaître tôt, mais il ne passe à l'échelle qu'une fois que ce dont il dépend est devenu une commodité. Une carte de Wardley rendrait cette règle visible ; l'iPhone suffit à l'illustrer.

En 2007, l'iPhone n'invente pas grand-chose techniquement : sa valeur est de mettre un ordinateur dans toutes les poches. L'App Store ouvre un an plus tard, mais l'économie des apps ne décolle que lorsque le smartphone devient un appareil que tout le monde possède et auquel personne ne pense plus. L'application mobile devient alors la brique de base d'une nouvelle économie.

Pendant ce temps, une seconde chaîne mûrit : les réseaux mobiles deviennent assez fiables pour être tenus pour acquis. Les applications sociales naissent de la rencontre des deux chaînes, et avec elles l'effet de réseau qui porte toute cette économie. Instagram sort en 2010, trois ans après le premier iPhone : il fallait d'abord tout le reste.

Le SDLC agentique suit le même ordre. Le maillage est la dernière étape, celle qui libère toute la valeur, mais il suppose que trois jalons soient atteints avant : un harnais banalisé, une couche de distribution, et des produits agentiques réellement utilisés. Le tableau suivant sert de fil conducteur au reste de l'article :

| Ère de l'iPhone | SDLC agentique |
|---|---|
| Le smartphone, un appareil devenu commodité | Le harnais, un noyau banalisé |
| L'App Store | Une distribution de produits agentiques à l'échelle de l'entreprise |
| Les Human Interface Guidelines | Des lignes directrices agentiques : le geste partagé |
| Des réseaux mobiles fiables | L'interopérabilité : des protocoles d'agent à agent (A2A, AP2) et un runtime partagé où les agents peuvent se retrouver |
| Les applications sociales | Le maillage : des agents qui se délèguent du travail et se rémunèrent |

## Le SDLC agentique a son noyau, pas encore son App Store

Dans ce tableau, la première ligne est presque acquise. Les deux suivantes sont vides : il manque une distribution, et il manque ce qu'on y distribue. C'est là que se joue aujourd'hui le passage à l'échelle.

### Le harnais est un noyau en voie de banalisation

Le harnais est au SDLC agentique ce que le noyau est à un système d'exploitation : indispensable, mais personne ne l'utilise pour lui-même. Un noyau isole et orchestre l'accès aux ressources ; la valeur vient des applications qui tournent au-dessus et qui « appliquent un geste ».

Concrètement, le harnais fait tourner une boucle qui capte une intention, planifie une action, agit, observe ce qui a été fait, et boucle jusqu'à ce que l'intention soit pleinement appliquée.

Le harnais est aussi le régulateur : il décide de ce qui est autorisé dans quel contexte. C'est là que se situe la frontière : le harnais est-il simplement le code qui fait tourner la boucle de manière sécurisée, ou aussi les directives, posées par l'utilisateur, qui instruisent et protègent la boucle ? Retenons une définition : le harnais est le produit qui fait tourner la boucle de manière sécurisée. Les directives appartiennent à ce qui tourne au-dessus, et nous verrons que c'est précisément là que la distribution gagne sa confiance.

Et ce harnais existe dans plusieurs produits : Claude Code, OpenCode, Antigravity, Codex… Pour la boucle elle-même, ils sont en grande partie interchangeables. Le harnais devient une commodité.

Pas complètement, toutefois. Les formats de plugins, les hooks et les modèles de permissions diffèrent encore légèrement d'un harnais à l'autre, et c'est plus important qu'il n'y paraît. Une entreprise ne pariera pas ses pratiques sur un seul éditeur : ce qu'elle distribue doit tourner sur le harnais qu'utilisent ses équipes, quel qu'il soit. C'est la convergence des formats ouverts (MCP pour les connecteurs, des formats partagés pour les skills) qui fait du harnais une vraie commodité. D'ici là, la portabilité est la première exigence de toute distribution.

Mais un noyau sans espace applicatif ne sert à rien. Pour être pleinement utile, il ne suffit pas d'avoir des agents capables d'agir en autonomie et de créer des applications pour chaque geste ; il faut un système d'exploitation agentique complet, avec des produits agentiques distribués aux côtés du noyau.

### Il manque une distribution de confiance

La vraie puissance du harnais n'est pas ce qu'il sait faire, mais ce qu'il va réellement faire pour vous. C'était déjà vrai de l'iPhone, dont la puissance n'est pas dans le téléphone mais dans les applications qu'on utilise dessus. Dans le contexte du SDLC, ce que le harnais fait pour vous, c'est interagir avec le système d'information pour construire du logiciel fiable et efficace.

Pour cela, il faut une distribution : une sorte d'App Store à l'échelle de l'entreprise, qui distribue ces capacités avec la confiance qu'elles sont adaptées et validées pour votre besoin.

On pourrait objecter que ce magasin existe déjà : les marketplaces publiques de plugins, de serveurs MCP et de skills grossissent chaque semaine. Mais elles résolvent la disponibilité, pas la confiance. En entreprise, la question n'est pas « existe-t-il un outil pour ça ? » mais « cet outil est-il validé pour notre système d'information, nos règles de sécurité et notre manière de travailler ? ». Une marketplace publique ne peut pas y répondre. Une distribution gouvernée, si : c'est ce que j'appelais le registre de skills gouverné[^4], vu ici du côté du consommateur.

Encore faut-il savoir ce qu'on y distribue. Une distribution qui ne contiendrait que des connecteurs serait un magasin, pas un App Store. Elle ne ferait jamais du système agentique une plateforme, et ne transformerait donc pas l'entreprise.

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

## Une plateforme qui diffuse une pratique, pas un marché

Pour Sangeet Paul Choudary[^5], une plateforme ne produit rien : elle met en relation des producteurs et des consommateurs, de manière répétée et efficace. Au sein d'une entreprise, le cadre s'applique : des producteurs travaillent chacun sur un geste, et les équipes digitales le consomment.

Mais la ressemblance s'arrête là. Nous ne cherchons pas à attirer plus de consommateurs ni à générer plus de transactions. Nous cherchons à diffuser une pratique. Le bon parallèle est le golden path[^6] : la route outillée et accompagnée que l'on emprunte parce qu'elle est plus simple, pas parce qu'elle est obligatoire.

Ici, les garde-fous jouent le rôle des barrières sur un circuit de Formule 1 : bien placées, elles permettent d'aller plus vite[^7]. Le geste accélère. La métrique change donc : on ne compte plus les transactions, on mesure l'étendue de l'adoption du geste.

Et c'est précisément quand ce geste devient banal que le réseau peut émerger.

## Conclusion : du produit agentique à l'agent-to-agent

Si l'on ne retient qu'une chose de cet article, c'est que le passage à l'échelle du SDLC agentique se construit par étapes. La première est en cours : mettre les harnais et les capacités agentiques entre les mains de tous les acteurs du numérique. Elle est indispensable, mais ce n'est que la première pierre. Considérer la transformation agentique du SDLC comme achevée une fois cette étape franchie, c'est s'arrêter trop tôt : on aurait donné un iPhone à tout le monde, sans App Store ni applications. C'est le piège de la première pierre.

Restent deux chantiers distincts : une distribution de confiance, et des produits agentiques qui méritent d'y être distribués. Le premier est un chantier de plateforme. Le second est un chantier de produit, et c'est là que les vrais défis vont apparaître.

Faire le bon produit agentique, d'abord : identifier le geste métier qui vaut la peine d'être outillé, plutôt que d'empiler des skills parce qu'on sait les écrire. C'est du product management, avec sa découverte, ses utilisateurs et ses métriques d'adoption.

Le faire bien, ensuite : un produit qui s'intègre proprement au harnais, quel qu'il soit. Il respecte ses permissions et ses hooks, consomme le contexte avec parcimonie, parle la grammaire commune (cadrage, points de contrôle, preuves, garde-fous) et prouve par des évaluations qu'il fait ce qu'il promet.

Et demain, ces produits ne pourront pas tout embarquer. La connaissance de l'architecture d'entreprise, les règles de sécurité ou les données d'un domaine appartiennent à d'autres équipes, qui les exposeront comme des capacités déportées. Un produit agentique qui tourne dans le harnais d'un développeur appellera alors un agent distant, et plus seulement un connecteur. C'est de là que partira l'agent-to-agent : non pas d'une volonté de construire un maillage, mais du besoin très concret d'un produit de s'appuyer sur une capacité qu'il ne possède pas. C'était d'ailleurs le scénario de ma démo de juin : un agent local qui consulte un agent d'architecture central.

C'est aussi là que le runtime centralisé que j'imaginais en juin trouve sa place : ces capacités déportées ont besoin de tourner quelque part, et ce n'est pas sur le portable d'un développeur.

Et la question de qui paie quoi reviendra. N'est-ce pas contradictoire avec une plateforme sans marché ? Pas vraiment. La plateforme n'a pas de marché pour ses utilisateurs : les équipes adoptent un geste parce qu'il est plus simple, pas parce qu'elles l'achètent. Mais entre agents, un prix est un signal. Quand un produit délègue une tâche à une capacité déportée, quelqu'un consomme des tokens, du calcul et du temps de l'équipe qui la maintient. Rendre ce coût visible, comme une refacturation interne mais à l'échelle d'une tâche, c'est ce qui permet aux agents de choisir le chemin le plus efficient. C'est là qu'A2A et AP2 trouveront leur place.

Ce sera le moment de travailler ensemble à l'échelle, et de véritables effets de réseau entre producteurs de gestes. Comme le souligne Choudary, l'effet de réseau ne dépend plus de la taille des bases de producteurs et de consommateurs, mais de la qualité des interactions que la plateforme rend possibles[^8].

Les protocoles devront s'adapter eux aussi. AP2 a été conçu pour le e-commerce : en interne, une partie de son flux de paiement, comme la phase de checkout héritée du panier d'achat, n'est pas strictement nécessaire.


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
