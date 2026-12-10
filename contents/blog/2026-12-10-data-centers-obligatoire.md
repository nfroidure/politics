---
title: "Data centers : quelles alternatives ?"
description: "Y a-t’il des alternatives aux data centers ? Tour d’horizon des solutions pour éviter le pire."
date: "2026-12-10T21:50:00.000Z"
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

# Data centers : quelles alternatives ?

Lors de la table ronde organisée par le Festiplanète, une question intéressante a été posée par l’animateur de la soirée (qui se faisait l’avocat du diable en l’absence de participant·es favorables à l’implantation de ces data centers, malgré nos nombreuses invitations).

> Y a-t’il des alternatives aux data centers ?

Au début de l’arrivée du « cloud », un autocollant de la Fondation pour le Logiciel Libre (FSF – Free Software Foundation), collé sur mon ordinateur, affichait le slogan « il n’y a pas de cloud, juste des ordinateurs qui appartiennent à d’autres » (« There is no cloud, just others computers », [voir le fichier](https://download.fsfe.org/advocacy/promomaterial/NoCloud/NoCloud-postcard/thereisnocloud-postcard.en.pdf)).

Finalement, plus d’une décennie après, ce slogan reste tout à fait pertinent.

## Une centralisation pour commodité

![Autocollant de la FSF Europe « There is no cloud, just others computers »](/public/illustrations/there-is-no-cloud-just-other-people-s-computers.png "🖼➡️")

Il faut le dire, le succès du « cloud » n’est pas le fruit d’un masochisme de la part des dirigeants des administrations et entreprises. C’est avant tout une commodité, la promesse de pouvoir déployer, en quelques clics, au pire, via les interfaces des fournisseurs, ou en quelques lignes de code, au mieux.

C’est aussi par indigence. Les savoir-faire nécessaires pour maintenir une salle informatique au sein des entreprises (a fortiori les PMI/PME), ne sont pas négligeables, surtout à l’époque de l’essor du « cloud » (ce serait à pondérer maintenant, avec les outils libres qui permettent de gérer plus simplement tous ces aspects). Malheureusement, aujourd’hui rares sont les entreprises ou collectivités qui souhaitent développer des compétences de pointe sur ce sujet malgré la place prépondérante qu’a pris le numérique dans leur fonctionnement.

Et quand bien même on saurait la gérer, une infrastructure localisée dans les locaux de l’entreprise, n’est pas aussi résiliente, en théorie, qu’un centre de données qui dispose d’une redondance forte de ses équipements, de batteries et générateurs de secours pour parer à toutes les éventualités (ou presque, on garde en mémoire l’[incendie du data center d’OVH Strasbourg](https://fr.wikipedia.org/wiki/Incendie_du_centre_de_donn%C3%A9es_d%27OVHcloud_%C3%A0_Strasbourg)).

D’ailleurs, le risque que tous ces nouveaux data centers fait peser sur l’approvisionnement électrique fera peut-être partie, demain, des raisons de choisir le cloud car le délestage les épargnera sûrement quand les PMI/PME resteront sur le carreau.

Ce faisant, malgré le surcoût indéniable du cloud par rapport au fait d’avoir une salle blanche dans l’entreprise, de nombreuses sociétés sont passées sur cette formule. Aussi parce qu’elles ne consomment pas forcément les infrastructures (le PaaS – Platform as a Service), mais plutôt, les logiciels (le SaaS – Software As A Service), et subissent donc les choix de leurs prestataires.

## Des gains de mutualisation supposés

Autre raison pour laquelle le « cloud » est devenu si populaire, la mutualisation. Bien avant que le « cloud » ne soit un terme marketing, la mutualisation de serveurs était déjà bien présente, notamment dans le monde de l’hébergement de sites web.

C’est d’ailleurs, en partie parce que les applications sont devenues des sites web (les applications web), qu’une bonne partie des infrastructures ont migré vers le cloud. La norme devenant pour les entreprises, la disponibilité H24 des outils numériques de l’entreprise.

Des gains supposés car la mutualisation des usages permet, sur le papier, à des « algorithmes de placement » de gérer les capacités de calcul disponibles pour tenter d’exploiter au mieux les serveurs existants avant d’en ajouter d’autres (virtualisation / hyperviseurs). Mais aussi, peut-être, de lisser l’usage quand cela est possible (offres dites de « capacité préemptibles »).

Cependant, ces gains sont à pondérer par le fait que ces techniques nécessitent elles-mêmes des capacités de calcul (pour faire tourner la plateforme, la monitorer, la vendre et la gérer) et le manque de transparence des opérateurs est un frein à leur évaluation.

Ils sont aussi à pondérer par l’application de principes de continuité de service très stricts uniformément provoquant la mobilisation d’un surplus de matériel et de moyens qui n’auraient pas été déployés par une petite entreprise locale, par exemple.

Cette mutualisation a également pour conséquence que la facilité à utiliser le cloud provoque un effet rebond. Tant et si bien que des sociétés spécialisées dans la chasse au gaspillage en font leur commerce principal.

Mais le rebond est aussi souvent subit. La capacité de l’outil informatique à générer des problèmes nouveaux qui nécessitent plus d’informatique est une réalité que l’on a toutes et tous vécu quand il a fallu installer un anti-virus, un gestionnaire de mots de passe, un filtre anti-spam, changer d’ordinateur pour installer le dernier Windows et lire le dernier format de fichier obscur etc.

Ce rebond subit est dû au fait que nous essuyons les plâtres, mais aussi, à une inertie parfois fortuite, mais bien souvent volontaire. Des solutions techniques existent souvent pour gérer les problèmes à la conception, mais sont volontairement retardées ou mises de côté par les éditeurs de logiciel.

## Revenir en arrière une utopie ?

Alors face à toute cette centralisation, une question se pose, est-il possible et souhaitable de revenir en arrière ?

Déjà, il faut savoir qu’un certain nombre de secteurs sont loin d’avoir pris la route du « cloud ». Les industries ont encore, pour la plupart, une séparation stricte entre l’OT (l’informatique opérationnelle des sites industriels) et l’IT (informatique de gestion classique).

Malheureusement, on retrouve sur ces sites les problèmes de compétence cités précédemment, mais des détails non-négligeables pondèrent cette situation : l’absence, la plupart du temps, de connexion Internet (et donc un risque cybersécurité bien moins grand) et un lien fort entre continuité de service et production. Si un problème survient, la production cesse (dans le pire des cas), et les personnes présentes sur site rétablissent dans la foulée, le service, et donc, la production. Ainsi, même si le système est faillible, il est la plupart du temps opérationnel car rétabli rapidement.

Cela déraille quand, tout à coup, un esprit brillant décide qu’il y a un intérêt à connecter un réfrigérateur à Internet (par exemple, avec la récente [attaque contre les réfrigérateurs de la grande distribution](https://www.radiofrance.fr/franceinfo/podcasts/les-documents-franceinfo/cyberattaque-sur-les-frigos-des-supermarches-trouver-ce-genre-de-faille-n-est-plus-si-complique-explique-un-expert-7255100)). Et la plupart du temps, ce qui motive ce type de décisions, c’est la suppression de l’humain de l’équation. Cet humain qui coûte trop cher, qui ne vaut rien face à la perspective d’avoir une machine entièrement (et ce n’est pas un détail) inféodée à ses ordres. C’est ainsi que l’on se retrouve, à Douai, avec des toilettes publiques à « nettoyage » automatique…

Revenir en arrière, cela voudrait, la plupart du temps, dire : revenir à l’humain. Et dans un monde néo-libéral guidé par le profit, c’est une utopie ! Mais comme le soulignait René Dumont, ce sera l’utopie ou la mort ! Pas, à cause de la multiplication des humains, mais à cause de leur « obsolescence » face aux machines qui les remplacent progressivement pour faire plus de profits.

Il n’est bien-sûr pas question de revenir à la bougie, et, bien que cela puisse avoir un certain charme, le retour des gardes barrières n’est pas pour demain.

## La question des usages

C’est pour cela que la question des usages est centrale. Le « cloud », le numérique sont devenus des sacs gigantesques dans lesquels on fourre-tout. Comme si de façon magique, tout était meilleur, une fois numérisé.

Ne pourrions-nous pas faire le tri dans ces derniers et ne conserver que ce qui est réellement un progrès pour l’humanité ? En ne raisonnant pas uniquement sur le profit de plus, ou la centralisation supplémentaire de la décision et du contrôle aux mains de quelques un·es.

La vidéo surveillance est un exemple frappant. Quand j’étais enfant, la surveillance, au sein du village, était assurée par les liens entre les habitant·es. Il m’est arrivé plus d’une fois de rentrer à la maison et que ma mère soit déjà informée de la dernière bêtise que nous avions fait avec les copain·es. On disait qu’il fallait bien que jeunesse se passe et on ne pensait pas à construire des prisons ou des maisons de correction pour quelques dégradations. L’individualisme a brisé les liens, et maintenant, on recherche un tiers pour arbitrer les différends et un œil numérique vigilant pour en faire le compte. C’est ainsi que sur la place du village de Villers-au-Tertre (670 habitant·es), on trouve une caméra de vidéo-surveillance (et ses images iront probablement nourrir la bête, quelque part dans les nuées sombres du « cloud »)…

Les trucs automatiques aussi sont à questionner. Quel est l’intérêt d’un distributeur automatique dans un monde où l’emploi se raréfie ? Surtout quand il devient une source de données pour le cloud. Doit-on réellement pouvoir acheter une baguette ou une pizza à 2h du matin ? Il y a encore des fermes où l’on peut acheter de la main à la main de quoi se nourrir. Bien souvent, cela permet de voir des gens sur des territoires où l’isolement guette parfois. Y-a-t’il un sens à distribuer des poireaux avec une machine connectée au « cloud » comme je l’ai observé à Raimbeaucourt (et [à bien d’autres endroits](https://www.facebook.com/nfroidure/posts/pfbid02Yvn4H7tsTce4FmUEmB2FRGtcCkDXaDx5NpRsWwqGAtm1eDLJ3thFqpgXCZegNsefl) pendant mon tour du Douaisis à vélo en 2021) ?

![Photographie du distributeur de légume de Raimbeaucourt](/public/illustrations/distributeur-legumes-automatiques.jpg)

Enfin, doit-on numériser la scolarité de nos enfants au point que nous sachions en temps réel leurs résultats scolaires ? J’ai pris le parti de consulter le plus rarement possible les notes de mes enfants sur Pronote (outil de l’éducation nationale dédié), d’ailleurs, je préfère leur demander (j’éprouve beaucoup de fierté et un plaisir certain à lire les dissertations de ma fille ce faisant).

J’ai appris récemment, que ce flicage généralisé de nos enfants était, dans l’esprit fourbe de Gabriel Attal, envisagé comme une source d’information pour un croisement entre les données judiciaires, policières et éducatives ! Quel terrible projet ! Et c’est pour cela que nous voulons des data centers ?

Je pourrai balayer un grand nombre d’usages, et si nous faisions le tri, je parie que nous trouverions de la place dans les data centers actuels pour l’intelligence artificielle utile (pas celle qui permet de générer du slop sans intérêt).

Mais même pour les besoins nouveaux, il existe des solutions qui évitent le recours à des centres de données.

## Faire sans le cloud

La solution la plus connue est ce que l’on appelle l’auto-hébergement. Grâce à l’essor du logiciel libre, il existe une version libre et gratuite d’à peu près tous les logiciels possibles (voir cette impressionnante liste https://github.com/awesome-selfhosted/awesome-selfhosted ).

Tristement, comme je l’évoquais dans mon précédent article, toute cette valeur disponible est boudée par les entreprises qui leur préfèrent le « cloud ». Ironie du sort, ces plateformes, utilisent bien souvent ces logiciels pour la création de leurs offres.

Une autre solution, plus méconnue (bien qu’elle eu du succès à l’époque du téléchargement illégal) : le pair à pair (ou « peer to peer »). En effet, dans un grand nombre d’usage, l’asservissement à un serveur centralisé n’est pas requis du tout. Un exemple : File Pizza https://file.pizza qui permet d’échanger de gros fichiers, via Internet, sans passer par un serveur central (préservant par la même occasion la confidentialité de vos données). La raison pour laquelle cette solution n’est pas mise en avant est le contrôle. Pour revendre vos données, pour analyser vos comportements et les influencer, ce type de technologies n’est pas commode.

C’est un comportement que l’on peut attendre d’une société privée, mais il est incompréhensible que l’État et les collectivités, n’empouvoirent pas les citoyen·nes en investissant et faisant la promotion de ces outils alternatifs.

Aussi, quand plusieurs serveurs deviennent nécessaires, il reste possible d’utiliser des protocoles décentralisés comme le réseau social Mastodon (que je vous conseille fortement) ou, encore, Mobilizon.

Et enfin, quand un serveur central reste requis, il est toujours possible de ne centraliser que ce qui nécessite de l’être, ce que l’application de messagerie Signal fait remarquablement en préservant la confidentialité des messages et n’officiant que comme un passe plat entre les différentes parties prenantes.

## La colocalisation, enjeu de souveraineté

Comme pour les industries, un grand nombre d’entreprises et d’administrations pourraient tout à fait colocaliser leurs systèmes d’informations avec leurs sites physiques (pour peu qu’ils soient à dimension humaine). Depuis le droit à la déconnexion, nous pourrions tout à fait envisager une extinction, a minima partielle, des systèmes d’information d’une entreprise changeant significativement la courbe de consommation de certains usages du numérique.

Et cela aurait un impact majeur sur la résilience de celle-ci. En effet, les centres de données, tout comme les centrales nucléaires, sont de gros nœuds de concentration stratégiques. En cas de conflit, ils deviennent des cibles. Ainsi, pour paralyser notre économie hyper dépendante du cloud, il suffit à un assaillant de viser ces derniers. Pour faire cesser l’activité d’une entreprise essentielle, nul besoin d’attaquer tous ses sites, il suffit d’attaquer le serveur central.

C’est pour cela aussi que les modèles horizontaux ont un intérêt : ils permettent à la société civile d’être bien plus résiliente. Ce qu’il se passe aujourd’hui en Ukraine, est un exemple frappant et devrait plaider pour que ces options soient mises en avant.

D’ailleurs, si l’intelligence artificielle est un réel enjeu de souveraineté, il serait préférable que nos entreprises et administrations possèdent leurs propres capacités en la matière. D’ailleurs, cela se pratique de plus en plus, l’IA locale part de modèles entraînés de façon générique, les spécialisent avec une phase d’entraînement ou des instructions spécifiques au contexte de l’organisation et est ensuite exécutée en local sur des machines (onéreuses, de 10 000 à 100 000 euros).

Et, il est à noter que beaucoup d’ordinateurs possèdent déjà des capacités permettant d’exécuter des algorithmes d’intelligence artificielle (notamment les ordinateurs utilisés par les joueurs de jeu vidéo qui ont sensiblement les mêmes besoins). Cet usage, une fois encore, a l’avantage de ne pas asservir nos usages aux GAFAMs.

## Le rôle des organisations

Le rôle de l’État et des collectivités ne devrait pas être de paver la route des GAFAMs qui s’approprient la compétence, favorisent l’indigence numérique pour leurs seuls profits.

Il devrait plutôt être de faciliter l’essor de ces communs numériques, la formation de citoyen·nes pour les mettre en œuvre, une méthodologie pour choisir au mieux dans ce bouquet de solutions, un investissement concret dans les logiciels libres pour proposer davantage d’alternatives.

Les syndicats patronaux devraient, en prenant conscience de leur dépendance au numérique, s’organiser entre elles pour supprimer leur dépendance aux GAFAMs (souvent désignée « vendor lock »), en organisant, pourquoi pas, des coopératives, en finançant des outils libres. Ils devraient se libérer des contraintes que font reposer sur leur équilibre budgétaire, les variations des prix du « cloud » et des licences, parfois sans corrélation avec les coûts réels supportés.

Les syndicats de salarié·es et organisations politiques ne sont pas en reste. Profitons de notre audience pour former les adhérent·es et diffuser les usages compatibles avec la sobriété et la transition écologique.

## Cadrer l’usage de l’IA

Enfin, puisque ces projets de data centers sont principalement justifiés par l’intelligence artificielle et son essor, un bon moyen d’éviter ces derniers est bien-sûr de cadrer l’usage de l’intelligence artificielle en légiférant à ce propos. Mais ce sera sûrement l’objet d’un autre article !

En attendant, n’oubliez pas de signer la [pétition du CESE](https://petitions.lecese.fr/initiatives/i-821) pour une convention citoyenne sur l’IA !

---

Réécoutez l’émission dont il est question au début de l'article :

[Émission de Radio Scarpe Sensée du 1er décembre 2026 : data-centers et IA quels enjeux ?](https://radioscarpesensee.com/index/wp-content/uploads/audio/PUCE-A-LOREILLE-261207-Enjeux-sanitaires-et-environnementaux-face-aux-19-Data-Center-prevus-en-Hauts-de-France.mp3 "🎧 Écouter l’émission’")
