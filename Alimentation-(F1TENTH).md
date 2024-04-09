# PCB d'alimentation du véhicule (Powerboard)

Un circuit intégré (PCB) fait la gestion de l'alimentation de l'ensemble du véhicule. Deux modèles ont été proposés par les organisateurs du F1TENTH. Le premier a été utilisé longtemps sur les bolides, mais il comportait des défauts majeurs :
- Absence de protection électrique (ex. fusibles)
- Absence d'alimentation 5V
- Puissance de sortie 12V limitée
- Assemblage avec des composants "trough-hole" fragiles
- Intégration complexe avec les batteries et le VESC

En janvier 2024, le deuxième modèle a été proposés comme remplacement. Malheureusement, il n'était pas encore idéal :
- Absence de protection électrique (ex. fusibles)
- Présence de convertisseurs de tension SMD de basse puissance (possiblement instables et fragiles)

Le VAUL a décidé de produire son propre modèle de "Powerboard" pour éliminer ces défauts.
Pour accéder au projet Altium : [Lien pour le CAD] (https://ulavaldti.sharepoint.com/:u:/r/sites/VAUL/Documents%20partages/General/VAUL%20Documents/%C3%89lectrique/Racecar/power_board_f1tenth.zip?csf=1&web=1&e=2savK8)

## Schéma général de fonctionnement
![gen_schematic](https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/c9c2a759-85b9-4d41-9ef1-5d39251e121b)

## Schéma électrique complet
![electric_schematic](https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/86e42d72-c242-4e86-a70b-b1cc4f69ce31)


## Couche Top et Bottom

<p float="left">
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/61977423/8c3e7505-ab49-4e68-a789-09d61238f127" style="max-width:100%;height:auto;">
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/61977423/8d6dc1b3-f341-4eb7-9c0e-a017b906f9c0" style="max-width:100%;height:auto;">
</p>

## Couche Top sans le polygone de GND (meilleure visibilité des connexions)
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/61977423/78d10e6d-a2f8-4000-9f2d-55244cac963c" style="max-width:100%;height:auto;">

## Couche Top Overlay
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/61977423/467eccc3-1e5e-4990-8be9-cd67b7fe37ac" style="max-width:100%;height:auto;">

## Vue générale 2D et 3D
<p float="left">
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/61977423/0f6fbbbc-a1d9-4069-96ea-4d5c59aeac6e" style="max-width:100%;height:auto;">
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/61977423/2fbf48fa-44ed-43bf-8376-c0151dc70fd4" style="max-width:100%;height:auto;">
</p>

## Produit fini
TODO

## Historique des versions

### Version 1.0
Première version avec connecteurs XT60 (batt) et XT90 (VESC) intégrés, régulateurs 12V + 5V, fusibles et sorties avec borniers à ressort. 

### Version 1.1
Ajustements mineurs à la version 1.0 :
- Mauvais footprint du convertisseur 5V
- Étiquettes AUX et BATT de l'interrupteur inversées sur le Top Overlay