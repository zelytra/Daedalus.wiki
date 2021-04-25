# PAGE À TRADUIRE
## 1) Invocation des Dieux et du Minotaure
Cette invocation se déroule de la façon suivante  :

Au cours des premières phases du jeu (minage, exploration), les joueurs trouveront les items (dont les items divins, minerai custom rajouté) permettant de crafter le totem invoquant chaque Dieu (les différents crafts seront accessibles in game). 

Au niveau du temple, le Gardien (mobs custom énervé) droppera un cœur divin à sa mort, item présent sur chaque craft de totem. La personne activant le totem dans le temple (en faisant click droit sur l’autel) devient Dieu. Un message apparaîtra dans le tchat et dira par exemple “Une équipe s’est attiré les faveurs de Dionysos !”.

Concernant le Minotaure, son équipe reçoit directement l’item pour l’invoquer en début de partie. Ils ont 5 minutes pour choisir quel joueur sera Minotaure, après ce délai le plugin choisira aléatoirement.

## 2) Bonus des Dieux et du Minotaure
Chaque Dieu et le Minotaure possède un bonus individuel détaillé dans le tableau ci-dessous en plus du bonus collectif passif (sauf si même bonus du Dieu mais qui est plus fort, ex : Hermès). 
Tous ces bonus sont présents une fois le Dieu ou le Minotaure invoqué.

|Dieu| Actif| Passif
|------|-----|-----|
|Zeus|<ul><li>Éclair qui inflige 2 coeurs aux ennemis (activable toutes les 30 secondes) dans un rayon de 5 blocs|<ul><li>Aucun dégât de chute</li><li> 3 coeurs de vie en plus</li>
|Poséidon|<ul><li>Bottes en netherite Depth Strider III Protection III Unbreakable</li><li>Regeneration II dans l’eau</li><li>Trident Loyalty III Impaling III Unbreakable</li></ul>|<ul><li>Respiration infinie sous l’eau</li><li>Bottes en diamant Depth Strider II Protection II</li><li>1 coeur en plus</li><li>Trident Loyalty III</li></ul>
|Hadès|<ul><li>Invocation de 2 wither squelettes toutes les 2 minutes</li><li>5 s de Strength II après un kill</li><li>Résurrection d’un joueur* </li></ul>|<ul><li>Fire Resistance</li><li>1 coeur en plus</li></ul>
|Arès|<ul><li>Strength I</li><li>Plastron en netherite Thorns III Unbreaking III Unbreakable</li></ul>|<ul><li>10 secondes de Strength I et Speed I après chaque kill</li></ul>
|Aphrodite|<ul><li>Inflige Weakness I et Blindness V aux ennemis proches pendant 5 secondes (r = 10 blocs), activable toutes les minutes</li></ul>|<ul><li>A chaque kill un joueur récupère 2 coeurs</li></ul>
|Déméter|<ul><li>Regeneration I</li><li>Peut infliger Hunger II 10s à ses adversaires toutes les minutes</li></ul>|<ul><li>Double les minerais obtenus</li><li>Obtient 5 niveaux d’xp à chaque fin d’épisode</li><li>Saturation</li></ul>
|Hermès|<ul><li>Speed II & double jump</li><li>Aucun dégât de chute</li><li>Randomise les inventaires des ennemis (sauf armures) toutes les 3 minutes</li></ul>|<ul><li>Speed I</li><li>Saturation</li><li>2 coeurs de vie en plus</li></ul>
|Artémis|<ul><li>Arc Power III Infinity Unbreakable</li><li>Gagne un coeur d’absorption (pour 30 s) à chaque tir > 15 blocs</li></ul>|<ul><li>Speed I</li><li>Un livre Power II</li></ul>
|Athéna|<ul><li>Lance Sharpness IV Impaling III Loyalty III Unbreakable</li><li>Bouclier Unbreakable</li></ul>|<ul><li>Tuer un mob (15% Tiers I, 5% Tiers II, 1% Tiers III) ou un joueur (60% Tiers I, 25% Tiers II, 15% Tiers III) permet d’obtenir un livre d’enchantement aléatoire avec une certaine probabilité***</li></ul>
|Dionysos|<ul><li>Inflige Nausea I aux ennemis alentours (r= 10 blocs) pendant 15 secondes, activable toutes les 2 minutes</li></ul>|<ul><li>Boire des fioles d’eau permet d’obtenir un effet de potion aléatoire positif ** (80% de chance, et 25% de chances d’avoir en plus Nausea I pendant 5 secondes)</li></ul>
||||
|Minotaure|<ul><li>Tête de minotaure Protection IV et donnant Resistance II</li><li>Une barre de vie supplémentaire</li><li>Peut charger l’ennemi</li></ul>|<ul><li>Resistance I</li><li>5 coeurs supplémentaires</li><li>Flair : grogne quand un Héros est à moins de 50 blocs (PAS LES DIEUX)</li></ul>

* : lorsqu’un joueur meurt, Hadès choisira si oui ou non son équipe choisit de le ressusciter (2 minutes de délai). Ensuite, l’équipe devra aller chercher le joueur aux Enfers et le ramener dans le labyrinthe (la présence d’Hadès est nécessaire). Au bout de 20 minutes d'attente, le joueur attendant sa résurrection peut décider de quitter la partie. 

** : listes des différents effets et de leurs probabilités respectives :
|Tiers I [80%]|Tiers II [20%]
|------|------
Instant Health I|Instant Health II
Night Vision 60s|Night Visions 90s
Speed I 60s|Speed II 60s
Strength I 45s|Strength I 60s
Regeneration I 20s|Regeneration II 20s
Fire Resistance 60s|Fire Resistance 90s
Jump Boost I 90s|Jumps Boost II 90s
Water Breathing 120s|Water Breathing 120s
Haste I 90s|Haste II 120s
||Invisibility 60s

*** : listes des différents Tiers de livre enchant :
|Tiers I [MOB: 15%][PLAYER : 60%]|Tiers II [MOB : 5%][PLAYER : 25%]|Tiers III [MOB : 1%][PLAYER : 15%]
|------|------|------
Depht Strider I | Depht Strider II | Depht Strider III
Efficiency I | Efficiency II | Efficiency III
Feather Falling I | Feather Falling II | Feather Falling III
||| Fire Aspect I
Fire Protection I | Fire Protection II | Fire Protection III
||| Flame
||| Infinity
| Knockback I | Knockback II
Luck of the Sea I | Luck of the Sea II | Luck of the Sea III
Lure I | Lure II | Lure III
|| Multishot |
Picercing I | Picercing II | Picercing III
Power I | Power II | Power III
Projectile Protection I | Projectile Protection II | Projectile Protection III
Protection I | Protection II | Protection III
|| Punch I | Punch II
Quick Charge I | Quick Charge II | Quick Charge III
Sharpness I | Sharpness II | Sharpness III
Sweeping Edge I | Sweeping Edge II | Sweeping Edge III
|| Thorns I | Thorns II
Unbreaking I | Unbreaking II | Unbreaking III
