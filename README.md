# Supports Lab Rax 10″ pour un PC micro-ATX

> **Nouvelle version :** les plateaux à imprimer à plat sont dans [`v2/`](v2/README.md). La première version reste ci-dessous et dans les dossiers d'origine, mais ses plateaux 3 et 4, imprimés debout, se sont décollés à l'impression.

Six pièces imprimables pour monter les composants d'un ancien PC tour dans un rack 10 pouces Lab Rax (créé par mklements).

> ⚠️ **Prototype : jamais imprimé ni monté en réel.** Faites vérifier la conception par une personne qualifiée avant de l'utiliser.
>
> - Le montage contient une alimentation secteur. Ne l'ouvrez jamais.
> - Un rack ouvert en PETG n'est **pas** un boîtier coupe-feu : posez-le sur une surface non inflammable, avec un détecteur de fumée à proximité.
> - Tenez les enfants, les animaux et les objets métalliques à distance.
> - Vérifiez l'état d'une alimentation d'occasion avant de la laisser tourner en permanence.

## Qu'est-ce qu'on imprime ?

**Seulement 6 pièces** de ce dépôt (dossier `3mf/`). Les 4 montants gris et les cadres visibles sur le résultat final sont **ceux du Lab Rax** : ne les imprimez pas depuis ici, ils s'impriment avec les fichiers de son créateur. Les composants du PC ne s'impriment pas non plus.

![Les 6 pièces à imprimer](vue/pieces_a_imprimer.png)

[Tourner les 6 pièces en 3D, en couleur](https://3dviewer.net/#model=https://raw.githubusercontent.com/devidodu55/labrax-matx/main/vue/pieces_a_imprimer.glb)

## Le résultat final

![Le rack terminé avec le PC](vue/resultat_final.png)

[Tourner le rack terminé en 3D, en couleur](https://3dviewer.net/#model=https://raw.githubusercontent.com/devidodu55/labrax-matx/main/vue/resultat_final.glb)

C'est une **illustration** : le Lab Rax et les composants sont simplifiés, leur forme réelle diffère. Seules les 6 pièces à imprimer viennent du modèle de conception.

## Matériel prévu

| Élément | Modèle / dimensions |
|---|---|
| Carte mère | ASUS H97M-E, micro-ATX, 244 × 198 mm |
| Carte graphique | ASUS GTX 660, 255 × 130 × 35 mm |
| Ventirad | environ 14 cm de haut depuis la carte mère |
| Alimentation | ATX, 150 × 86 × 160 mm (LDLC QS-550+ Gold) |
| Rack | Lab Rax 10″ porté à **8U** |
| Imprimante | Bambu Lab P2S (plateau 256 × 256 mm) |

Pour un autre matériel, les supports seront probablement à adapter.

**Cotes du rack supposées, à vérifier sur le vôtre :**

- 240 mm de la face avant à la face arrière, montants compris ;
- 222 mm entre les montants gauche et droit ;
- montants de 20 mm de large et 15 mm de profondeur.

**Passer de 5U à 8U :** [montants 3U](https://makerworld.com/en/models/1294478-lab-rax-1-5u-posts-panels) **et** [jonctions de montants](https://makerworld.com/en/models/1304384-lab-rax-extension-side-panels-post-joiner) (les montants seuls ne suffisent pas ; le module 1U n'est pas nécessaire). Une fois assemblé : 355,6 mm de hauteur utile, et rien ne doit dépasser à la jonction, où passent les plateaux. La compatibilité avec ces supports n'a pas été vérifiée. Les fichiers du Lab Rax ne sont pas inclus ici.

## Contenu

| Dossier | Contenu |
|---|---|
| `3mf/` | Un plateau prêt à trancher par pièce |
| `stl/` | Les six pièces, orientées pour l'impression |
| `step/` | Les mêmes pièces au format CAO |
| `sources/` | Sources de conception (langage CAO Partdown) |
| `vue/` | Images et modèles 3D en couleur, **à regarder seulement** |

## Voir les modèles

- Sur GitHub : les images ci-dessus, et un clic sur un fichier `.stl` pour le voir en 3D (sans couleurs).
- En couleur : les deux liens 3D ci-dessus (site 3dviewer.net), ou glissez-y n'importe quel STL, 3MF, STEP ou GLB.
- Pour imprimer : Bambu Studio, avec les fichiers `3mf/`.

## Impression

PETG, couches de 0,2 mm, **4 parois, 30 % de remplissage, sans supports**. Vérifiez ces réglages dans le trancheur.

| Ordre | Pièce | Temps estimé | Sur le plateau |
|---|---|---|---|
| 1 | `1_plaque_arriere` | 1 h 30 | droite, sans bordure |
| 2 | `2_etagere_alim` | 6 h | droite, sans bordure |
| 3 | `3_plateau_bas` | 3 h 50 | en diagonale, bordure 5 mm |
| 4 | `4_plateau_haut` | 3 h 50 | en diagonale, bordure 5 mm |
| 5 | `5_barre_gpu_avant` | 1 h 20 | en diagonale, bordure 5 mm |
| 6 | `6_barre_gpu_arriere` | 1 h 20 | en diagonale, bordure 5 mm |

Total : environ **18 h et 660 à 690 g** de PETG (estimation PrusaSlicer ; Bambu Studio peut différer).

L'étagère mesure 252 × 249 mm : il ne reste que 2 mm de marge de chaque côté. Sur une imprimante avec une zone exclue dans un coin du plateau (séries X1 et P1 de Bambu Lab, par exemple), elle risque de ne pas passer.

**Si vous avez imprimé des pièces de la version 9U :** seule la forme du plateau bas a changé. Les cinq autres pièces sont identiques. N'utilisez pas un ancien plateau bas : il toucherait la plaque arrière.

## Quincaillerie

- 14 vis M6 × 10 ou 12 mm, tête bombée (+ écrous si Lab Rax en version boulonnée)
- 10 vis M6 × 16 mm
- 6 vis de carte mère 6-32 × 6 mm
- 4 vis d'alimentation 6-32 × 6 mm
- 2 sangles velcro d'environ 60 cm
- 2 colliers de serrage en plastique
- 1 bouton poussoir momentané 16 mm avec fils à 2 broches

Outils : clé Allen M6, tournevis cruciforme, mètre ou pied à coulisse.

## Avant d'imprimer

1. Vérifiez les cotes du rack ci-dessus.
2. Comparez les 6 trous de votre carte mère avec ceux des plateaux (tableau ci-dessous).
3. Imprimez d'abord la plaque arrière et posez-la contre l'alimentation, débranchée : 4 trous doivent tomber sur ses 4 filetages, sans gêner la prise ni l'interrupteur.
4. En version boulonnée, vérifiez qu'une vis M6 × 16 atteint l'écrou à travers 8 mm de plastique.

Trous de la carte mère, carte à plat, ports à gauche, grand port graphique en bas (mm, depuis le bord de la carte jusqu'au centre du trou) :

| Trou | Depuis la gauche | Depuis le bas |
|---|---|---|
| 1 | 33 | 237 |
| 2 | 165 | 237 |
| 3 | 10 | 80 |
| 4 | 165 | 80 |
| 5 | 10 | 34 |
| 6 (le moins sûr) | 165 | 14 |

## Montage

Travaillez **PC débranché**, et touchez du métal avant de manipuler les composants.

1. Portez le rack à 8U. Laissez le dessus et les côtés ouverts.
2. Vissez l'étagère tout en bas (U1), bouton vers l'avant : 4 vis devant, aux trous du milieu et du haut.
3. Posez le bouton dans le trou rond de la face avant.
4. Sur la table, vissez la plaque arrière à l'alimentation (cales épaisses en haut, vers le bloc ; ventilateur du bloc vers le haut).
5. Glissez l'ensemble par l'arrière en le portant, puis posez les 6 vis M6 × 16 (3 par côté) avant de le lâcher. Sanglez l'alimentation sans passer sur le ventilateur.
6. Glissez le plateau bas par le haut (à droite vu de face, U3 à U5) : en bas au trou du milieu de U3, en haut au trou du haut de U5. Gardez le trou du milieu de U4 pour les barres.
7. Glissez le plateau haut de la même façon (U6 à U8) : 3 vis devant, 3 derrière.
8. Montez processeur, ventirad et RAM sur la carte mère à plat, puis fixez-la : ports à l'arrière, processeur en haut, 6 vis sans forcer. Les 2 plots avant restent vides.
9. Couchez le rack sur le côté droit et mettez une **cale de 2 cm** sous le plateau bas, derrière le grand port : sans elle il plie. Entrez la carte graphique par l'avant, enfoncez-la jusqu'au clic et tenez-la.
10. Posez les deux barres sous la carte (M6 × 16 au trou du milieu de U4), poussez-les contre la carte sans la soulever, serrez, puis posez les colliers sans écraser.
11. Branchez les câbles, et le bouton sur les broches `PWR_SW` (voir le manuel ASUS). Rien ne doit toucher les ventilateurs.

## Essais de charge (calculs, pas des essais réels)

PETG, charge maintenue un an, coefficient de sécurité visé : 2.

| Pièce | Coefficient estimé |
|---|---|
| Barre avant de la carte graphique | 2,3 (le point le plus faible) |
| Étagère d'alimentation | 6,1 |
| Plateau haut | 5,9 |

Le plateau bas et la plaque arrière n'ont pas été testés. Les vis, les chocs et la chaleur non plus. Aucune autre carte ne peut être installée sous la carte graphique : les renforts des barres gênent.
