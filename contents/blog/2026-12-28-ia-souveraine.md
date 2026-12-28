---
title: "Intelligence artificielle souveraine : enfumage ou réalité ?"
description: "La souveraineté est un des arguments avancés par les partisan·es des data centers, mais qu’en est-il réellement ? Décryptage…"
date: "2026-12-28T14:00:00.000Z"
draft: false
categories:
  - Numérique
tags:
  - Data-Centers
  - Intelligence Artificielle
illustration:
  url: "/public/illustrations/there-is-no-cloud-just-other-people-s-computers.png"
  alt: "Autocollant de la FSF Europe « There is no cloud, just others computers »"
---

# Intelligence artificielle souveraine : enfumage ou réalité ?

Nous l’avons vu, l’intelligence artificielle [occasionne de réels dégâts](./intelligence-artificielle-degats-bien-reels) sur notre environnement. Nous avons également vu que [des alternatives aux data centers](./data-centers-quelles-alternatives) existent.

Malgré cela, et bien que les projets actuels soient surtout le fait des GAFAMs, certain·es élu·es prônent ou justifient ces derniers par la souveraineté. Même le programme de Jean-Luc Mélenchon, candidat de la France Insoumise (et désormais des Écologistes), est également clair sur ce point : dans le [chapitre 7 de la partie 4](https://www.lavenirencommun.org/programme/le-gout-du-futur-aux-nouvelles-frontieres-de-l-humanite/mettre-l-intelligence-artificielle-au-service-de-l-emancipation-collective/) « le goût du futur », l’objectif est de « mettre l’intelligence artificielle au service de l’émancipation collective ».

Une question se pose dès lors : qu’est-ce qu’une IA souveraine ? Mais d’abord, revenons sur ce qui compose une IA généraliste.

## Les ingrédients de l’IA

L’intelligence artificielle repose sur l’assemblage de plusieurs éléments qui aujourd’hui sont détenus par des entreprises privées.

### Des données d’entraînement

Tout d’abord, l’information. Pour être pertinente, une intelligence artificielle a besoin d’aspirer la plupart des connaissances humaines numérisées à ce jour. Ce sont les données d’entraînement. Sans elles, impossible, avec toutes les capacités de calcul que l’on veut, de produire la moindre intelligence.

Cette information provient de différentes sources :

- **les sources librement accessibles :** le contenu collaboratif (Wikipédia, les logiciels libres / open-source), les textes / images / contenu multimédias produits par les gouvernements (textes de loi, textes traduits en différentes langues par l’Europe, contenus institutionnels etc.) et les œuvres entrées dans le domaine public (archives de l’INA, bibliothèques nationales, musées etc.),
- **les sources propriétaires :** il s’agit de données qui ont été accumulées par des entreprises privées et qui se vendent entre acteurs du numérique pour l’entraînement des IA (contenu des réseaux sociaux, fonds documentaires privés, catalogues des industries musicales, audiovisuelles, de l’édition...),
- **les sources glanées :** en parcourant tous les sites Internet, en scannant et détruisant des livres... posant la question de la propriété intellectuelle de leurs auteur·ices.

Mais aussi, et de façon plus problématique, du travail invisible des « sacrifié·es de l’IA » comme les désigne le [documentaire idoine](https://www.youtube.com/watch?v=NaNIaNhULUE). Ces travailleur·euses besognent dans des complexes ou à distance pour des salaires indécents afin d’étiqueter des contenus qui leurs sont présentés à la chaîne. Selon les objectifs visés, ces derniers peuvent les exposer à des propos ou images injurieux, des contenus pédocriminels, des images de violences physiques ou sexuelles voire de torture et nuisent gravement à la santé mentale de ces personnes.

Cette curation des données d’entraînement est nécessaire pour éviter que les IAs ne reproduisent ce type de contenus à leur tour. Elles sont, en effet, à l’image des humain·es dont elles dévorent les productions goulûment, les meilleures comme les pires...

### Des algorithmes

Bien-sûr, toutes ces données ne seraient rien sans les algorithmes récemment développés pour produire ces intelligences artificielles. Ces algorithmes sont des réseaux de neurones comme les modèles de langage pour le texte (LLM : Large Language Models) astucieusement imbriqués avec d’autres plus classiques.

Plusieurs entreprises se font concurrence et la recherche est très active dans ces domaines.

### Des infrastructures

L’entraînement des modèles d’IA nécessite de grandes capacités de calcul. Par exemple, pour entraîner un modèle frontière comme ChatGPT, Gemini ou Claude, des dizaines de milliers de GPUs consommant chacun plusieurs centaines de watts pendant plusieurs mois sont nécessaires. Ce sont ces phases d’entraînement qui nécessitent les énormes data centers actuellement en projet et consommant l’équivalent de réacteurs nucléaires entiers.

Mais aussi, pour répondre aux requêtes des utilisateur·ices, des infrastructures sont nécessaires afin de faire usage de ces modèles. Cette étape, appelée inférence, ne nécessite pas une forte concentration des machines comme pour l’entraînement.

Ces infrastructures n’ont rien à voir avec les infrastructures habituelles par leurs dimensions gargantuesques. Rien qu’en France, selon [Date Center Bombs](https://datacenterbombs.org/?entity=country:France) l’électricité consommée devrait être multipliée par 9 si les 80 projets se concrétisent.

### Un prompt

Aussi, afin de fournir le service, les fournisseurs d’IA utilisent un prompt global. C’est une sorte de consigne qui cadre l’usage prévu par l’opérateur afin que les utilisateur·ices ne puissent pas l’utiliser d’une manière détournée ou illégale. Parfois, ce prompt est associé à une phase d’entraînement dédié avec des retours d’expérience des utilisateurs pour affiner son cadrage.

### De l’outillage

Enfin, afin de fournir aux agents IA des capacités d’actions, ils doivent avoir accès à un écosystème sur lesquels ils peuvent se brancher (via, par exemple, le protocole standard MCP). Cela peut aller de la recherche sur Internet à l’enregistrement de données ou encore à la consultation d’une documentation ou la publication de contenu sur une plateforme, un réseau social.

Dans le cadre d’une utilisation agentique, il doit y avoir également une plateforme pour permettre aux IAs d’interagir entre elles afin de réaliser des tâches plus complexes.

## Comment garder le contrôle ?

Ces ingrédients, ne sont aujourd’hui pas souverains mais contrôlés et détenus par les acteurs de l’IA. Dans ces conditions, il n’y a que deux solutions : prendre le contrôle des acteurs existants (via une nationalisation qui n’a de chances d’aboutir que pour notre petit poucet national Mistral AI qui n’a en réalité qu’un accès partiel aux ressources précitées) ou en créer une de toute pièce.

Ou plutôt, à partir de l’existant.

### Les données d’entraînement

Les données d’entraînement publiques sont une base intéressante auxquelles les données accumulées par nos services publics pourraient s’ajouter moyennant leur anonymisation.

Hors de question, bien-sûr, d’accéder aux contenus jalousement gardés par les réseaux sociaux. Même si une loi venait à obliger les GAFAMs à les mettre à disposition, elle se limiterait aux contenus produits/hébergés sur le territoire national. De plus, le manque de curation de ces données n’en fait pas nécessairement une source pertinente pour une IA publique et souveraine sensée servir le peuple.

En revanche, via des démarches d’open data, mais aussi, le fait de favoriser les réseaux sociaux décentralisés, l’État pourrait créer de nouvelles sources de données pertinentes et modérées plutôt que d’offrir ses créations et ses usager·es aux GAFAMs (voir [mes propositions](./une-presence-numerique-vertueuse-pour-douai) et [mes critiques](./reseaux-sociaux-vraiment) sur ce sujet qui entrent en cohérence avec cet objectif).

### Les algorithmes

Sur ce point, la recherche publique est un berceau pertinent pour la souveraineté de notre pays en la matière. Elle est déjà investie de ces sujets et il suffirait de l’irriguer en financements pour qu’elle tourne à plein régime et attire plus de talents.

### Les infrastructures

Des infrastructures publiques existent déjà et ont notamment été utilisées pour [la création du modèle de la société française OVH](https://corporate.ovhcloud.com/fr/newsroom/news/ovh-olala-mini/).

Autant dire que, même si la création d’un giga datacenter public trouverait forcément sa place, a fortiori au niveau européen, nous sommes bien loin des besoins que sont sensés couvrir les 80 data centers en projet, rien que pour la France, et les réacteurs nucléaires annoncés pour les fournir en électricité de manière continue (faisant passer, selon le site [Data Centers Bombs](https://datacenterbombs.org/?entity=country:France) la puissance consommée pour ces data centers de 2 GW actuellement à 17,2 GW à terme (soit la production d’une dizaine de réacteurs EPR...).

Selon la définition que l’on se donne de la souveraineté, on peut imaginer que l’inférence se fasse avec des infrastructures publiques comme sur des infrastructures privées laissées en gestion des entreprises qui les exploiteraient pour leurs propres besoins. C’est aujourd’hui, en partie, l’approche de l’État chinois qui encourage le développement de [DeepSeek](https://fr.wikipedia.org/wiki/DeepSeek) tout en lui permettant de diffuser ses travaux (modèles et leurs poids), ce qui permet une utilisation décentralisée.

Dans tous les cas, comme dit précédemment sur ce blog, il est évidemment [possible de faire autrement](./data-centers-quelles-alternatives) concernant l’inférence que de centraliser les calculs dans des centres de données. Les [dégâts provoqués par ces projets](./intelligence-artificielle-degats-bien-reels) ne sont donc pas inévitables dans le cadre d’un projet d’IA souveraine, loin de là.

### Le prompt

C’est la partie la plus facile à mettre en œuvre. Un prompt souverain, c’est simplement le fait de déterminer notre propre cadre à l’IA.

La question est plus démocratique que technique : quel cadre, fixé par quelles instances ? Nous pourrions imaginer une prompt minimal obligatoire (inspirée des [trois lois sur la robotique](https://fr.wikipedia.org/wiki/Trois_lois_de_la_robotique) ?) et, en sus, une obligation de transparence concernant les ajouts opérés par l’État et les opérateurs privés.

Ce qui est certain, c’est que nous ne pouvons pas faire confiance à une IA dont le prompt ne nous est pas connu, comme le démontre la vidéo suivante où je cherche à faire de l’IA un outil d’insertion de contenu promotionnel, l’air de rien, dans une conversation.

![Vidéo de démonstration d’une insertion publicitaire dans un échange avec l’IA](https://www.youtube.com/watch?v=YwD3ipyQ3eE "📺")

### L’outillage

Enfin, se pose la question des outils dont une IA dispose. Faut-il laisser les IA interagir avec le monde ?

On peut considérer que ne sont souveraines que les actions entreprises par des humain·es ou alors, que toute action qui ne soit pas en lecture seule doit être nécessairement revue par une personne. C’est, à mon sens, une question fondamentale car les boutons sur lesquels l’IA peut appuyer se multiplient et il n’est pas inenvisageable que dans un État autoritaire, certains de ces boutons détruisent littéralement des vies.

Dans tous les cas, difficile aujourd’hui de parler de souveraineté quand les principaux outils disponibles sont sous le contrôle des GAFAMs. On peut, par exemple, citer le [blocage de WhatsApp par Facebook/Meta](https://www.lemonde.fr/pixels/article/2025/12/04/meta-cible-par-une-enquete-de-l-union-europeenne-concernant-certaines-fonctions-d-ia-dans-whatsapp_6655976_4408996.html) pour les IA de ses concurrents.

## L’IA, non souveraine par nature ?

L’IA, par son gigantisme et son extrême technicité, est verticale par nature, comme le nucléaire ([lire mon article sur le nucléaire](./nucleaire-l-entetement-principal-risque)). C’est d’ailleurs, en partie, pour cette raison que ce duo fonctionne si bien.

Vous connaissez mon aversion au jacobinisme. Je ne crois pas du tout qu’une structure telle que l’État soit garante de la souveraineté du peuple. À mon sens, son rôle doit se limiter à ce que son échelle nécessite. La subsidiarité étant la règle.

Dans le mot souveraineté, il y a souverain, l’idée d’un pouvoir sur les choses. Mais dans l’esprit de nos dirigeant·es, ce dernier est centralisé dans leurs mains. Pourtant, dans un démocratie, la souveraineté est celle du peuple. Or, le peuple peut avoir des aspirations différentes qu’il n’est pas nécessaire de règlementer ou uniformiser. À ce propos, [cette video Blast](https://www.blast-info.fr/emissions/2026/pourquoi-il-faut-critiquer-la-democratie-fQ5AJ_LCSPCBXjJncvQrqw), est intéressante pour imaginer des alternatives.

Mais ce n’est pas tout, puisque l’IA remplace l’humain, rien ne dit que ses compétences seront perpétuées (lire à ce propos mon article sur mon [usage dans le cadre professionnel](./logiciel-et-ia-de-la-propriete-au-bien-commun)). Dans un système capitaliste où seul le profit compte, il est illusoire de compter sur le fait que ces compétences ne seront pas détruites purement et simplement au profit de celles développées par l’intelligence artificielle.

Dans ce contexte, quelle souveraineté pour un peuple si ce dernier est complètement vidé de sa substance en termes de compétences, en termes de créativité, en termes de savoir faire ?

Bien que je ne sois pas complètement défavorable à l’IA, je pense qu’il est nécessaire de prendre en compte ces risques et d’y faire face. À mon sens, dès maintenant, il faut instituer un jour, une semaine voire un mois sans IA (no AI day, no AI may ?) qui s’appliquerait à toutes les entreprises, à toutes les administrations, et au même titre que le janvier sans alcool devrait être promu par les services publics auprès de la population.

Ce dernier aurait pour objectif de continuer de se rendre compte des compétences nécessaires pour effectuer les divers travaux réalisés par l’IA et de les entretenir malgré un baisse de productivité temporaire. Mais qui instaurerait un tel jour dans une société où l’injonction à la performance est omniprésente ?

## Conclusion

On le voit, l’évocation d’une IA souveraine est tout à fait biaisée aujourd’hui. Le nombre de mesures nécessaires pour qu’une IA soit réellement au service du peuple semble complètement inverse au déploiement actuel de l’IA par les sociétés privées qui les gèrent actuellement.

Difficile pour moi de conclure autrement que lors de mon [précédent billet sur l’intelligence artificielle](./intelligence-artificielle-degats-bien-reels). Le problème n’est pas tant la technologie, mais le monde capitaliste dans lequel elle est déployée.

L’intelligence artificielle nous force à trouver un autre paradigme pour penser le monde. Ce n’est probablement pas un mal, du moins, si nous saisissons la balle au bond, plutôt que de nous engouffrer dans une accélération du système actuel délétère pour l’humanité.

En tout cas, une chose est sûre, il n’y a pas de souveraineté d’une nation sur l’IA si son peuple est totalement vidée de sa substance et substitué par elle dans toutes les tâches où le profit est plus important avec elle.

Je termine avec une recommandation, le [film « Idiocratie »](https://fr.wikipedia.org/wiki/Idiocracy) qui mérite d’être revu en cette période de grand chamboulement.
