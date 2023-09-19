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
  3. Brancher un câble micro-USB entre le Jetson et l'ordinateur, puis branchez l'alimentation. 
  4. Si tout va bien, vous devriez voir votre module connecté dans NVIDIA SDK Manager.
  5. Le SDK Manager devrait ressembler à ça : 

**IMAGE**