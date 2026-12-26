# Supports Lab Rax 10″ pour un PC micro-ATX

> Version 2 : plateaux imprimés à plat. Ce dossier est complet ; la [première version](../README.md) est conservée telle quelle.

Des pièces imprimables pour monter les composants d'un ancien PC tour dans un rack 10 pouces Lab Rax (créé par mklements).

> ⚠️ **Prototype jamais monté en entier.** Les pièces 1, 2, 5 et 6 ont été imprimées ; les pièces 3, 4, 7 et 8 ne l'ont jamais été. Faites vérifier la conception par une personne qualifiée avant de l'utiliser.
>
> - Le montage contient une alimentation secteur. Ne l'ouvrez jamais.
> - Un rack ouvert en PETG n'est **pas** un boîtier coupe-feu : posez-le sur une surface non inflammable, avec un détecteur de fumée à proximité.
> - Tenez les enfants, les animaux et les objets métalliques à distance.
> - Vérifiez l'état d'une alimentation d'occasion avant de la laisser tourner en permanence.

## Qu'est-ce qu'on imprime ?

**6 supports, plus 6 plots et 6 bagues** (dossier `3mf/`). Les 4 montants gris et les cadres visibles sur le résultat final sont **ceux du Lab Rax** : ne les imprimez pas depuis ici, ils s'impriment avec les fichiers de son créateur. Les composants du PC ne s'impriment pas non plus.

![Les pièces à imprimer](vue/pieces_a_imprimer.png)

[Tourner les pièces en 3D, en couleur](https://3dviewer.net/#model=https://raw.githubusercontent.com/devidodu55/labrax-matx/main/v2/vue/pieces_a_imprimer.glb)

## Le résultat final

![Le rack terminé avec le PC](vue/resultat_final.png)

[Tourner le rack terminé en 3D, en couleur](https://3dviewer.net/#model=https://raw.githubusercontent.com/devidodu55/labrax-matx/main/v2/vue/resultat_final.glb)

C'est une **illustration** : le Lab Rax et les composants sont simplifiés, leur forme réelle diffère. Seules les pièces à imprimer viennent du modèle de conception.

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
| `3mf/` | Fichiers prêts à trancher (les plots et les bagues partagent le même) |
| `stl/` | Les mêmes, orientées pour l'impression |
| `step/` | Les pièces au format CAO |
| `sources/` | Sources de conception (langage CAO Partdown) |
| `vue/` | Images et modèles 3D en couleur, **à regarder seulement** |

## Voir les modèles

- Sur GitHub : les images ci-dessus, et un clic sur un fichier `.stl` pour le voir en 3D (sans couleurs).
- En couleur : les deux liens 3D ci-dessus (site 3dviewer.net), ou glissez-y n'importe quel STL, 3MF, STEP ou GLB.
- Pour imprimer : Bambu Studio, avec les fichiers `3mf/`.

## Impression

PETG, couches de 0,2 mm, **4 parois, 30 % de remplissage, sans supports**. Vérifiez ces réglages dans le trancheur.

| Ordre | Fichier | Temps estimé | Sur le plateau |
|---|---|---|---|
| 1 | `1_plaque_arriere` | 1 h 30 | droite, sans bordure |
| 2 | `2_etagere_alim` | 6 h | droite, sans bordure |
| 3 | `3_plateau_bas` | environ 2 h 15 | à plat, brides en l'air, droit |
| 4 | `4_plateau_haut` | environ 2 h 15 | à plat, brides en l'air, droit |
| 5 | `5_barre_gpu_avant` | 1 h 20 | en diagonale, bordure 5 mm |
| 6 | `6_barre_gpu_arriere` | 1 h 20 | en diagonale, bordure 5 mm |
| 7 + 8 | `7_plots_et_bagues` (6 + 6) | environ 40 min | tels quels, sans bordure |

Total : environ **15 h 30 et 570 à 600 g** de PETG (estimation PrusaSlicer ; Bambu Studio peut différer).

L'étagère mesure 252 × 249 mm : il ne reste que 2 mm de marge de chaque côté. Sur une imprimante avec une zone exclue dans un coin du plateau (séries X1 et P1 de Bambu Lab, par exemple), elle risque de ne pas passer.

Les plateaux mesurent environ 249 × 127 mm et 250 × 133 mm. Gardez-les droits et centrés ; une bordure, si vous en voulez une, de 3 mm au plus.

**Pourquoi les plateaux ont changé.** Imprimés debout sur la tranche, ils se décollaient en cours d'impression. Ils s'impriment maintenant à plat sur toute la face côté carte, ce qui doit les empêcher de se décoller (pas encore essayé). Les plots de la carte mère, qui dépassaient de cette face, sont devenus des pièces séparées : 6 plots (7) et 6 bagues (8). Le plateau haut a aussi une bride arrière un peu plus épaisse.

**Si vous avez déjà imprimé les pièces 1, 2, 5 et 6 :** elles n'ont pas changé. Tout ancien plateau 3 ou 4 est remplacé.

## Quincaillerie

- 14 vis M6 × 10 ou 12 mm, tête bombée (+ écrous si Lab Rax en version boulonnée)
- 10 vis M6 × 16 mm
- 6 vis de carte mère 6-32 × 6 mm
- 4 vis d'alimentation 6-32 × 6 mm
- 2 sangles velcro d'environ 60 cm
- 2 colliers de serrage en plastique
- 1 bouton poussoir momentané 16 mm avec fils à 2 broches

Outils : clé Allen M6, tournevis cruciforme, mètre ou pied à coulisse.

Aussi : du ruban adhésif, deux livres ou cales plates, dont deux cales de 2 cm.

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
6. Posez chaque plateau à plat sur deux livres, brides en haut. Enfoncez les plots, tête dans le creux hexagonal (4 en bas, 2 en haut), et retenez chaque tête avec un bout de ruban.
7. Glissez le plateau bas par le haut (à droite vu de face, U3 à U5) : en bas au trou du milieu de U3, en haut au trou du haut de U5. Gardez le trou du milieu de U4 pour les barres.
8. Glissez le plateau haut de la même façon (U6 à U8) : 3 vis devant, 3 derrière.
9. Montez processeur, ventirad et RAM sur la carte mère à plat. Couchez le rack sur le côté droit, avec une **cale de 2 cm** sous chaque plateau : elle retient aussi les têtes des plots. Enfilez une bague sur chaque plot. Entrez la carte par le haut du rack, un peu au-dessus des bagues, puis posez-la : ports à l'arrière, processeur en haut, 6 vis sans forcer.
10. Rack toujours couché, la cale du plateau bas derrière le grand port (sans elle il plie) : entrez la carte graphique par l'avant, enfoncez-la jusqu'au clic et tenez-la.
11. Posez les deux barres sous la carte (M6 × 16 au trou du milieu de U4), poussez-les contre la carte sans la soulever, serrez, puis posez les colliers sans écraser.
12. Branchez les câbles, et le bouton sur les broches `PWR_SW` (voir le manuel ASUS). Rien ne doit toucher les ventilateurs.

## Essais de charge (calculs, pas des essais réels)

PETG, charge permanente (calculée sur dix ans), coefficient de sécurité visé : 2.

| Pièce | Coefficient estimé |
|---|---|
| Barre avant de la carte graphique | **1,5 : sous la cible** |
| Plateau haut | 2,1 (juste au-dessus) |
| Étagère d'alimentation | 3,7 |
| Plateau bas | 4,7 |

**La barre avant est le point faible.** Le calcul suppose qu'elle porte seule toute la carte graphique (1 kg) pendant des années. Un coefficient de 1,5 prévoit qu'elle tient, mais avec moins de marge que voulu : vérifiez de temps en temps qu'elle ne s'affaisse pas et ne se fissure pas, surtout près de la vis de droite. La pièce n'a pas changé ; les anciens chiffres comptaient une durée plus courte.

La plaque arrière, les plots et les bagues n'ont pas été testés. Les vis, les chocs et la chaleur non plus. Aucune autre carte ne peut être installée sous la carte graphique : les renforts des barres gênent.
