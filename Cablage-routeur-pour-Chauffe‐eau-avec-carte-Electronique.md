La carte électronique d'un chauffe-eau permet d'alimenter les résistances du chauffe-eau en fonction de la température. Le rôle principale de cette carte est d'assurer une régulation de température (thermostat) et d'assurer la sécurité du chauffe-eau en évitant que l'eau n'entre en ébullition.

Cette carte électronique est donc un élément de sécurité important pour le chauffe-eau. Or, les composants électroniques de cette carte ne peuvent fonctionner qu'à 230V (version monophasé) ou 380V (version triphasé). Il est donc important que cette carte soit alimenté avec la tension préconisée, il n'est donc pas possible de mettre le routeur en amont car celui-ci va perturber le bon fonctionnement la carte électronique du chauffe-eau.

Lorsque l'on veut installer un routeur, il sera donc nécessaire que cette carte électronique soit donc branchée en aval de la sortie (SSR) du routeur.

En résumé, le SSR (relais électronique) du routeur doit donc être intercalée entre la sortie de la carte électronique (connecteur blanc d'où sortent 5 fils) et les résistances du chauffe-eau.

<img src="https://github.com/loraraspi91/PV-Router/blob/main/schema_cablage.jpg" alt="Smart PV-Router" width="533" height="356">

> **ATTENTION** :
> je déconseille vivement à quiconque de modifier **physiquement** la carte électronique. Cela peut être dangereux, c'est une **opération irréversible**, et dans tous les cas, il n'y aura plus **aucune garantie**.

# Version monophasée
Il existe 2 versions de carte électronique monophasée. Techniquement parlant, elles sont équivalentes, seuls l'aspect et certains composants sont différents.

## Version KITABLE
La carte de cette version est en général verte. On la reconnaît notamment au connecteur blanc qui a 5 pôles.

![Platine de puissance monophasée KITABLE](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-mono-verte-chauffe-eau-aci.jpg)

### Smart PV-Router
Le routeur dispose de plusieurs circuits électriques indépendants :
* alimentation du routeur
* alimentation de la ou les charge(s) via un SSR (relais électronique).

#### Modification à effectuer pour brancher la sortie du routeur
> **ALERTE SÉCURITÉ : Avant toutes manipulations sur l’appareil, il est impératif de couper l'alimentation de votre chauffe‑eau électrique au tableau électrique et de vérifier à l'aide d'un testeur de tension l’absence effective de tension aux bornes de la platine de puissance.  
Dans le doute, couper le disjoncteur principal.**

Détail de la zone connecteur P3:  
![Détail de la sortie de la carte électronique](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/961b50d8-f7a0-4ff3-966e-446915d3f5a0.jpg)

> Il conviendra de vérifier que la carte de puissance est alimentée _dans le bon sens_, c'est à dire que **phase** et **neutre** correspondent.  
Sur la photo ci-dessus, la phase et le neutre sont branchés correctement.

Pour câbler la sortie du routeur monophasé/triphasé, il conviendra de couper les 3 fils rouges aux endroits entourés en **jaune**.

Une fois que les 3 fils rouges ont été coupés, on "insérera" la sortie du routeur.  
Pour cela, nous aurons besoin de 2 borniers type WAGO avec au moins 4 pôles chacun :
* dans le premier, en sortie de la carte électronique, nous y insérerons les 3 fils rouges provenant du connecteur blanc, ainsi qu'un nouveau fil (n'importe quelle couleur, ni bleu ni vert/jaune) qui sera branché à une borne du SSR.  
* dans le 2<sup>ème</sup> bornier, nous y insérerons les 3 fils rouges allant à la résistance, ainsi qu'un autre fil (n'importe quelle couleur, ni bleu ni vert/jaune) provenant de la 2<sup>ème</sup> borne du SSR.

Le SSR se trouve alors en série entre la sortie de la carte électronique et l'alimentation de la résistance. Il peut alors contrôler la puissance envoyer à la résistance en toute sécurité (contrôler par la carte électronique).

<img src="https://github.com/loraraspi91/PV-Router/blob/main/modif_kit.jpg" alt="Smart PV-Router" width="713" height="386">


Il conviendra de respecter les normes en vigueur :
* les rallonges de câble DOIVENT être de section minimale **$2.5mm^2$**
* il est vivement conseillé d'utiliser des borniers type "WAGO" et non des dominos "à l'ancienne" supportant **20A** minimum.
* ne pas étamer les extrémités dénudées. Les borniers WAGO sont prévus pour les fils souples avec ou sans embout serti.


## Version NON KITABLE
La carte électronique de cette version est en général bleue. Ici, le connecteur blanc n'a que 2 pôles.

[<img alt="Platine de puissance monophasée NON KITABLE" src="https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-mono-non-kitable-aci.jpg" width="50%">](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-mono-non-kitable-aci.jpg)

### Smart PV-Router
Le routeur dispose de plusieurs circuits électriques indépendants :
* alimentation du routeur
* alimentation de la ou les charge(s) via un SSR (relais électronique).

#### Modification à effectuer pour brancher la sortie du routeur
> **ALERTE SÉCURITÉ : Avant toutes manipulations sur l’appareil, il est impératif de couper l'alimentation de votre chauffe‑eau électrique au tableau électrique et de vérifier à l'aide d'un testeur de tension l’absence effective de tension aux bornes de la carte électronique.  
Dans le doute, couper le disjoncteur principal.**

Détail de la zone connecteur P3:  
![Détail de la sortie de la carte électronique](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-mono-non-kitable-aci_modif.jpg)

> Il conviendra de vérifier que la carte de puissance est alimentée _dans le bon sens_, c'est à dire que **phase** et **neutre** correspondent.  
Sur la photo ci-dessus, la phase et le neutre sont branchés correctement.

Pour câbler la sortie du routeur monophasé/triphasé, il conviendra de couper le fil bleu (souvent, les 2 fils qui sortent du connecteur P3 sont de la même couleur, en général bleus) à l'endroit entouré en **rouge**.

Une fois que le fil a été coupé, on "insérera" le SSR du routeur. Le SSR sera donc intercalé au niveau de la coupure du fil.  
Pour cela, nous aurons besoin de 2 borniers type WAGO avec au moins 2 pôles chacun :
* dans le premier, en sortie de platine de puissance, nous y insérerons le fil coupé provenant du connecteur blanc, ainsi qu'un nouveau fil (n'importe quelle couleur, ni bleu ni vert/jaune) qui sera branché à une borne du SSR.  
* dans le 2<sup>ème</sup> bornier, nous y insérerons le fil coupé allant à la résistance, ainsi qu'un autre fil (n'importe quelle couleur, ni bleu ni vert/jaune) provenant de la 2<sup>ème</sup> borne du SSR.
Le SSR se trouve alors en série entre la sortie de la carte électronique et l'alimentation de la résistance.

Il conviendra de respecter les normes en vigueur :
* les rallonges de câble DOIVENT être de section minimale **$2.5mm^2$**
* il est vivement conseillé d'utiliser des borniers type "WAGO" et non des dominos "à l'ancienne" supportant **20A** minimum.
* ne pas étamer les extrémités dénudées. Les borniers WAGO sont prévus pour les fils souples avec ou sans embout serti.

# Version triphasée
![Platine de puissance triphasée](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-triphase-chauffe-eau-aci.jpg)

Lorsque la carte électronique est installée sur un chauffe-eau, elle se présente comme ceci:
![Platine de puissance triphasée in situ](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/c3620bbc-4015-474a-bf46-3d4c9a51c02c.jpg)

## Modification à effectuer pour brancher les sorties du routeur
> **ALERTE SÉCURITÉ : Avant toutes manipulations sur l’appareil, il est impératif de couper l'alimentation de votre chauffe‑eau électrique au tableau électrique et de vérifier à l'aide d'un testeur de tension l’absence effective de tension aux bornes de la carte électronique.  
Dans le doute, couper le disjoncteur principal.**

La première chose à faire est de configurer le chauffe-eau en monophasé. Pour ce faire, il s'agit de mettre les 3 résistances en parallèle des unes des autres. Pour ce faire, il s'agit de couper les 3 fils rouges

Détail de la zone connecteur P3:  
![Détail de la sortie de la carte électronique](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/45df385b-920a-4481-9a2a-8a5a469650a1.jpg)



Il conviendra de respecter les normes en vigueur :
* les rallonges de câble DOIVENT être de section minimale **$2.5mm^2$**
* il est vivement conseillé d'utiliser des borniers type "WAGO" et non des dominos "à l'ancienne" supportant **20A** minimum.
* ne pas étamer les extrémités dénudées. Les borniers WAGO sont prévus pour les fils souples avec ou sans embout serti.

