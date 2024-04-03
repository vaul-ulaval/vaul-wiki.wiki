# PCB d'alimentation du véhicule (Powerboard)

Un circuit intégré (PCB) fait la gestion de l'alimentation de l'ensemble du véhicule. Deux modèles ont été proposés par les organisateurs du F1TENTH. Le premier a été utilisé longtemps sur les bolides, mais il comportait des défauts majeurs :
- Absence de protection électrique (ex. fusibles)
- Absence d'alimentation 5V
- Puissance de sortie 12V limitée
- Assemblage avec des composants "trough-hole" fragiles

En janvier 2024, le deuxième modèle a été proposés comme remplacement. Malheureusement, il n'était pas encore idéal :
- Absence de protection électrique (ex. fusibles)
- Présence de convertisseurs de tension SMD de basse puissance (possiblement instables et fragiles)

Le VAUL a décidé de produire son propre modèle de "Powerboard" pour éliminer ces défauts.

## Schéma général de fonctionnement
![gen_schematic](https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/c9c2a759-85b9-4d41-9ef1-5d39251e121b)

## Schéma électrique complet
![electric_schematic](https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/86e42d72-c242-4e86-a70b-b1cc4f69ce31)

## Couche Top et Bottom
<p float="left">
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/8b5f4b48-55a5-4c4b-a5d3-97254e3c8b28" width="400" height="400"/>
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/f0841c28-5a17-47c5-b997-430c39dedd04" width="400" height="400"/>
</p>

## Couche Top sans le polygone de GND (meilleure visibilité des connexions)
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/bb73ec71-59c0-4f11-9241-fbc51982b0af" width="400" height="400"/>

## Couche Top Overlay
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/82ea9c8c-d60f-4ad8-9d32-797a4cd0f701" width="400" height="400"/>

## Vue générale 2D et 3D
<p float="left">
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/e063d106-65e0-4aef-a4f9-355c9eba386d" width="400" height="400"/>
<img src="https://github.com/vaul-ulaval/vaul-wiki/assets/107147009/852e437c-47b2-4e95-86fd-43f2ccc32a61" width="400" height="400"/>
</p>

## Produit fini
TODO

### Version 1.0
- Mauvais footprint du convertisseur 5V
- Étiquettes AUX et BATT de l'interrupteur inversées sur le Top Overlay

### Version 1.1
Version actuelle.