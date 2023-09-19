N.B. Cette page a été rédigée lors de la mise en route d'un Jetson Orin NX. Ces étapes peuvent s'appliquer à d'autres modules Jetson à condition de s'assurer de prendre des versions compatibles des différents logiciels. 

Ce que nous allons faire : 
  - Flasher Jetpack 5.1.1 (Linux 35.3.1) sur le Jetson
  - Transférer le bootfs sur le disque SSD
  - Installer ROS Foxy
  - Définir des règles udev pour le VESC
  - Configurer le réseau ethernet pour le lidar
  - Installer les pilotes de la manette Xbox One
  - Cloner le workspace F1TENTH du VAUL
  - Créer un service de démarrage

## Flasher Jetpack
Pour flasher le Jetson, le plus simple est d'utiliser le [NVIDIA SDK Manager](https://developer.nvidia.com/sdk-manager). 
  1. Se connecter à son compte NVIDIA Developper (ou en créer un).
  2. Pour mettre le Jetson en mode Recovery, court-circuiter les pins FC-REC et GND du header sous le SOC. (Voir image ou [lien](https://www.waveshare.com/wiki/JETSON-ORIN-NX-16G-DEV-KIT)). 

**IMAGE**

  3. Brancher un câble micro-USB entre le Jetson et l'ordinateur, puis branchez l'alimentation. 
  4. Si tout va bien, vous devriez voir votre module connecté dans NVIDIA SDK Manager.
  5. Étape 1 devrait ressembler à ça : (Si c'est le cas, appuyez sur "Continuer") 

**IMAGE**

  6. À l'étape 2, sélectionnez les packages à installer (laisser par défaut), cochez la case "Accept" et appuyez sur "Continue". Le téléchargement prend un certain temps, puis une fenêtre apparait pour flasher le Jetson. Important, sélectionnez les mêmes paramètres que ci-dessous :  

**IMAGE**

  7. Par la suite, une autre fenêtre demandant d'installer les SDK Components apparaît, si cela fonctionne, tant mieux, sinon on les installera par la suite. 


## Démarrer le Jetson

Branchez maintenant un écran, un clavier et une souris dans le Jetson. Débranchez le court-circuit du mode Recovery et le câble micro-USB, puis débranchez et rebranchez l'alimentation. L'ordinateur devrait démarrer normalement, suivez les étapes de mise en route initiale d'Ubuntu. Quelques étapes à faire, peut importe l'ordre :+1: 
  - Mettre le power mode au maximum (MAXN) dans le menu en haut à droite. 
  - Configurer le réseau Wi-Fi pour que le F1TENTH soit connecté à internet.

## Installer les SDK Components
*Faire cette étape seulement si l'installation des SDK Components par le SDK Manager n'a pas fonctionné.



