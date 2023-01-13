# Installation de Jetpack et de ROS 2 Foxy
1. Flash Jetpack sur le Jetson Xavier NX : https://f1tenth.readthedocs.io/en/foxy_test/getting_started/software_setup/optional_software_nx.html#flash-jetson-nx-with-software
2. Transférer le rootfs sur le SSD après avoir booté sur le eMMC : https://github.com/vaul-ulaval/sbts-boot-from-SSD
3. Pour le reste, suivre les étapes sur : https://f1tenth.org/build.html

# Connexion SSH par un autre ordi
1. Se connecter sur le réseau hotspot ```vaul-f1tenth```
2. Ouvrir une connexion SSH avec le user ```vaul-f1tenth``` sur l'IP qui est stické sur la fan du Xavier

# Démarrage du véhicule
Le véhicule démarre automatiquement au démarrage du jetson grâce à un service systemd nommé ```f1tenth.service```. Ce service appel le script ```~/f1tenth_ws/startup.bash```.

Pour arrêter le véhicule : ```$ sudo systemctl stop f1tenth```

Pour démarrer le véhicule : ```$ sudo systemctl start f1tenth```

Pour redémarrer le véhicule : ```$ sudo systemctl restart f1tenth```

# Simulateur
1. Cloner ce repo : https://github.com/f1tenth/f1tenth_gym_ros
2. Suivre les étapes du README en fonction de votre environnement