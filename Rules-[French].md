# Présentation générale

4 équipes d’un nombre équivalent de joueurs errent dans le Labyrinthe de Dédale, un piège pour tous les humains qui osent s’y aventurer. Leur but ? Éliminer le Minotaure et ses minions, puis être la seule équipe à sortir vivante du Labyrinthe, en possession du fil d’Ariane ! Les créatures infernales devront elles décimer toute forme de vie et retrouver elles-aussi ledit fil. 

Chaque équipe devra s’équiper en survie, puis trouver trois items divins dans le labyrinthe pour invoquer un Dieu grec de son choix au temple correspondant. Il n’y a pas de redondance possible entre les Dieux. 

Des événements aléatoires pourront donner des bonus temporaires (de type potion, effets... ) ou permanents (comme du stuff) aux équipes.

# Équipes
## 1) Description

4 équipes de 3-4-5 joueurs avec un Dieu grec et ses Héros donnant un bonus individuel et collectif si dans les Héros sont proches de lui ;


1 équipe de 5-6-7 joueurs avec le Minotaure et ses minions, avec à nouveau un bonus individuel et collectif si les minions sont proches de lui.
## 2) Mode de formation des équipes


Les joueurs choisissent eux-mêmes les équipes en début de partie dans un lobby. Une fois les choix réalisés, le labyrinthe se générera sous les yeux ébahis des joueurs et ceux-ci seront téléportés à leurs camps de base respectifs. 






# Map, survie et PvP
## 1) Description de la map

Le Labyrinthe est situé dans une enclave de montagnes, il s’agit d’un carré de 1200 blocs de côté.

Chaque équipe possède un “camp” de base qui leur servira de spawn, où ils peuvent construire comme ils veulent (uniquement leur équipe). Dans le labyrinthe, on peut poser des blocs jusqu’à la hauteur maximale des murs moins 5 blocs.

Dans le labyrinthe seront générées différentes structures aléatoires, comme des mines à ciel ouvert, de nombreux donjons gardés par des monstres, des îles permettant d'avoir de la nourriture, etc. 

Il y aura aussi les temples, permettant d’invoquer les différents Dieux. 

Enfin, le centre du labyrinthe correspond à la zone du Minotaure dont il ne peut sortir pendant le premier épisode (soit 20 minutes). Il y trouvera de quoi commencer sa survie tranquillement. 

## 2) Mobs
Leur spawn est activé, et on retrouve aux donjons des mobs customisés. 

Quant aux temples, ceux-ci sont gardés par un Gardien (un équivalent de mini-boss) qui lootera le "coeur divin", item nécessaire au craft du totem d'invocation de chaque Dieu.

## 3) PvP et régénération  
La régénération de la vie est activée, et les Dieux possèdent une barre de vie et demi après invocation (10 cœurs pour tout le monde initialement). Elle est de type 1.8, comme le PvP. 
Celui-ci est activé dès le début de la partie, le TK (team-kill) étant désactivé ainsi que la canne à pêche.

A noter que tous les joueurs sont invulnérables le temps que l'équipe au centre choisisse qui sera le Minotaure (5 minutes max, sinon choix aléatoire parmi l'équipe).

## 4) Mort
Lorsqu’un joueur humain meurt, il perd ses attributs (Dieu ou Héros) et est automatiquement mis en spectateur et son aventure se termine dans les cas suivants :
- s’il est tué par le Minotaure et ses sbires ;
- s’il est tué par d’autres joueurs ou par un mob après la mort du Minotaure.

Il pourra cependant être ressuscité par l’équipe d’Hadès et rejoindre celle-ci (s'il y a une équipe d'Hadès en jeu) après sa mort (voir détails dans la section "Dieux").

Dans les autres cas, le joueur réapparaît à son camp de base.

Concernant l’équipe du Minotaure, les joueurs n’ont qu'une seule vie (pas le droit de respawn).

Note : si un Dieu meurt et respawn, il garde l'item lui donnant son actif s'il en a un (exemple : l'éclair de Zeus). Si il meurt définitivement, l'item donnant l'actif disparaît. 

## 5) Assaut
A partir de l’épisode 6, les joueurs devront se rendre dans la zone du minotaure.

# Dieux et Minotaure
* [Gods list](https://github.com/zelytra/Daedalus/wiki/Gods)

# Malédictions
A partir de l’épisode 3, le Minotaure peut choisir de maudire une équipe d’humains. Il possède 4 malédictions et ne peut pas maudire une équipe deux fois. Lors d’une malédiction apparaît le message suivant : “Le Minotaure a maudit l’équipe [COULEUR] pour cet épisode”. 
Ces malédictions sont :
* Malédiction de Chronos : Slowness I ;

* Malédiction d’Héphaïstos : les fusions sont bloquées et les enchantements coûtent trois fois plus cher ;

* Malédiction de Méduse : tous les joueurs de l’équipe deviennent une gorgone. Toute personne la regardant sera transformée en pierre pendant 15 secondes (figé, cooldown de 20 secondes) et 5 secondes pour les joueurs d’une autre équipe (dégâts divisés par deux et cooldown de 10 secondes) ;

* Malédiction de Tantale : les joueurs de l’équipe ne peuvent plus manger pendant l’épisode (sauf une fois à la moitié de l’épisode). CHEH !

# Endroits spécifiques et événements
Durant le jeu, des événements aléatoires surviendront au début de ou pendant certains épisodes, rendant chaque partie unique ! Ces événements peuvent survenir dans des lieux particuliers, lieux qui peuvent aussi avoir d’autres fonctionnalités.
## 1) Lieux d’intérêt
Les mines à ciel ouvert : générées aléatoirement dans le labyrinthe, elles permettront aux joueurs de récolter des minerais afin de se stuffer pendant la partie. Elles donneront 1 à 2 items divins selon votre chance. (15)

* Les Temples : propres à chaque Dieu, ils permettent d’invoquer ces derniers. Ils possèdent aussi des coffres avec divers items (armes, livres, nourriture, armures, potions). Le build y est désactivé. Quand un joueur entre dans un temple, il reçoit un message pour le prévenir : "Bienvenue dans le temple de [Dieu]".

Via une boussole custom, les joueurs pourront trouver les temples grâce à l’orientation et la distance indiquées. 

* Les Enfers : il s’agit d’un nether custom où seule l’équipe d’Hadès peut aller, et réanimer un joueur mort, peu importe son équipe. Ce joueur rejoint ainsi l’équipe d’Hadès, et perd tous ses pouvoirs précédents (s’il était Dieu, Minotaure, ou Héros) au profit des pouvoirs de l’équipe d’Hadès. Son entrée se trouve sous le temple de cette équipe.

* Le Jardin des Hespérides : il permet d’obtenir des pommes d’or grâce à ses arbres magiques. Gare à Ladon, son gardien !

* Île de Circé : Circé est une magicienne puissante qui a le pouvoir de métamorphoser les hommes en animaux, en témoignera Ulysse. Dans son île (présente en réalité en cinq exemplaires), les joueurs trouveront de quoi se nourrir.

* Donjons : lieux avec des monstres dangereux, ils permettent d’obtenir du stuff (armes, armures, potions, livres, bouffe…).

* Oracle : lorsqu’une équipe d’humains s’y rend, elle peut faire apparaître les coordonnées du Dieu d’une autre équipe ou du Minotaure toutes les minutes via un item. Pour cela, il faudra...
## 2) Événements aléatoires
Ils surviendront aléatoirement entre l’épisode 2 et 5 (un événement en début d’épisode, disponible jusqu’à l’épisode suivant).


* Retour d’Ulysse : un autel est présent à chaque camp de base (dont le spawn du Minotaure) et permet de se téléporter dans une zone d’épreuve, en échange d’une pomme d’or. A partir de l’épisode [?], un seul joueur par équipe peut être téléporté. Il recevra un arc custom et essayera d’atteindre une cible difficile d’accès (nous n’en dirons pas plus). 
S’il réussit, il obtiendra un arc Infinity. Dans les deux cas, il sera téléporté à l’autel après l’épreuve.

* Un Event donnant une unique pomme de Notch ?
* Une quête du style "retrouvez le Nectar perdu de l’Olympe” et le ramener à une structure existante / une nouvelle structure, en échange d’un bonus (effet, loot ?)

# Easter eggs
* Achievement OEdipe : tuer quelqu’un dans un combat avec un effet Blindness. 
* Achievement Yousk2 : apparaît quand quelqu’un crafte une potion.

# Conditions de victoire
## 1) Humains 
Une équipe gagne quand elle est la dernière à survivre.
## 2) Minotaure
Le Minotaure et ses minions vainquent une fois tous les humains morts. Ils pourront se délecter de leurs restes avec avidité.
# Aide aux crafts

Via la commande /wiki, les joueurs pourront voir quels sont les crafts pour invoquer chaque Dieu, leurs bonus, les règles des événements aléatoires et autres.

Les potions de niveau II sont désactivées ainsi que les potions de force.
