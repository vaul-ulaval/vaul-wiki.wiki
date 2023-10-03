# Canadian Automated Snow Plow Initiative (CASPI)
<br/>
<br/>


<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_presentation_robot.png" /><br/>
  Figure: Robot de la compétition du 15 mai 2021.
</p><br/>
<br/>
<br/>


## Introduction
La compétition CASPI (Canadian Automated Snow Plow Initiative) [1] est une compétition de chasse-neige autonome crée en 2019 et organisé par [Cavcoe](https://www.cavcoe.com/) [2]). Cette compétition est divisée en deux épreuves: la rédaction d’un rapport technique présentant le design du véhicule utilisé, ainsi qu’une épreuve de déneigement. L’épreuve comporte quatre tâches différentes, soit le déneigement d’une bande de neige, l’évitement d’obstacle sur une portion de circuit, la détection de cônes bleus avec des numéros et le retour à la position de départ.
<br/>
<br/>


## Objectif
Tout comme la compétition américaine de Chasse-Neige Autonome (ASC), la compétition canadienne CASPI a pour but de mettre au défi les étudiants et individus à concevoir, construire et exploiter un chasse-neige entièrement autonome en les encourageant à utiliser l'état de l'art dans la technologies de navigation et de contrôle pour dégager rapidement, avec précision et en toute sécurité un chemin de neige désigné.
<br/>
<br/>


## Règles
- Déneigement d'une bande de neige,
- Évitement d'obstacle sur une portion de circuit,
- Détection de cônes bleus avec des numéros,
- Retour à la position de départ.
<br/>
<br/>

<!--
## Prix
- ...
<br/>
<br/>
-->

## Résultats
- Mai 2020 : Meilleur rapport technique
<br/>
<br/>


## Sommaire
- Partie 1: Design
- Partie 2: Perception
- Partie 3: Prediction
- Partie 3: Planification
<br/>
<br/>
<br/>



## Partie 1: Design

### Conception et composants du véhicule

  - Design mécanique

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_design_mecanique.png" />
  Figure: Design du véhicule et emplacement des composants clés.
</p><br/>

  - Composants électroniques

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_design_composantes_electroniques.png" />
  Figure: Principaux composants électriques.
</p><br/>

  - Capacité de labour et contrôle de la température

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_design_capacite_labour_et_controle_temperature.png" />
  Figure: Capacité de labour et contrôle de la température
</p><br/>

  - Capteurs et boitier de composants

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_design_capteurs_et_boitiers_composants.png" />
  Figure: Emplacements des capteurs clés & Logement de composants
</p><br/>
<br/>
<br/>

### Navigation et guidage

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_navigation.png" />
  Figure: Schéma du système de guidage de navigation.
</p><br/>
<br/>
<br/>



## Partie 2: Perception

### Approche générale

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_approche_generale.png" />
  Figure: Presentation AI
</p><br/>

### Détection de caméra

#### Approche générale

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_camera_approche.png" />
  Figure: Détection d'approche générale
</p><br/>

#### Base de données & Models

- Plus de 382 000 images pour la formation
- 145 classes pour la détection
- Réseau de neurones réentraîné avec plus de classes
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_camera_dataset1.png" /><br/>
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_camera_dataset2.png" /><br/>
  Figure: Model YoloV3 & Base de données COCO et Cônes de signalisation
</p><br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_camera_dataset3.png" />
  Figure: Model ResNet34 & Jeu de données de panneaux allemands (GTRSB) et de panneaux de signalisation Québecois
</p><br/>

#### Entraînement

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_camera_training.png" />
  Figure: Entrainement avec YOLOv3 et ResNet34.
</p><br/>
<br/>
<br/>



#### Résultats

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_camera_resultats1.png" />
  Figure: Résultats de détection de caméra pour les objets et les piétons avec YoloV3.
</p><br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_camera_resultats2.png" />
  Figure: Résultats de détection de caméra pour les panneaux de signalisation au Québec avec Resnet 34.
</p><br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_camera_resultats3.mp4" />
  Figure: Simulation de détection de caméra.
</p><br/>
<br/>
<br/>


### Détection Lidar

#### Approche générale

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_lidar_approche.png" />
  Figure: Approche générale pour la détection lidar.
</p><br/>

### Jeu de données

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_lidar_dataset.png" />
  Figure: Détection Lidar avec le jeu de données LeddarTech PixSet
</p><br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_lidar_simulation.mp3" />
  Figure: Simulation de détection lidar et caméra
</p><br/>
<br/>
<br/>


### Résultats

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_perception_detection_lidar_simulation.mp3" />
  Figure: Résultats de la détection Lidar jusqu'à présent
</p><br/>
<br/>
<br/>



## Partie 3: Prediction

### Approche générale et limites

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_prediction_approche_generale.png" />
  Figure: Approche générale de la prédiction
</p><br/>
<br/>
<br/>



### Exemples

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_prediction_exemple1.png" />
  Exemple 1: Suivi des piétons sur le trottoir.
</p><br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_prediction_exemple2.png" />
  Figure: Prédiction de la trajectoire de la voiture.
</p><br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_prediction_exemple3.png" />
  Figure: Prediction de collision
</p><br/>
<br/>
<br/>



## Partie 4: Planification

### Approche générale

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_planification_approche_generale.png" />
  Figure: Approche générale
</p><br/>
<br/>
<br/>

### Exemples

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_planification_exemple1.png" />
  Exemple 1: Simulation de déneigement sur un trottoir.
</p><br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_planification_exemple2.png" />
  Exemple 2: Simulation d'évitement d'obstacles sur un trottoir.
</p><br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_planification_exemple3.png" />
  Exemple 3: Simulation de planification de déneigement dans un stationnement.
</p><br/>
<br/>
<br/>



## Conclusion

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_conclusion_module_localisation.png" />
  Figure: Module de localisation.
</p><br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/CASPI/caspi_conclusion_systeme_modulaire.png" />
  Figure: Systeme modulaire.
</p><br/>
<br/>
<br/>



## Ressources

[1] Competition Canadienne de chasse-neige automatisé ([CASPI](https://www.cavcoe.com/avupdate/AV_Update_2020-02.html))<br/>
[2] Site web de l'organisateur [Cavcoe](https://www.cavcoe.com/) de la compétition CASPI.
<br/>
<br/>


