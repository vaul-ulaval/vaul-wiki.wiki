# Accès
- Hotspot : ```vaul-f1tenth``` -> ```macaroni```
- Xavier : ```vaul-f1tenth``` -> ```vaul``` 

*Note: Forme username -> mdp*

# Installation de Jetpack et de ROS 2 Foxy
1. Flash Jetpack sur le Jetson Xavier NX : https://f1tenth.readthedocs.io/en/foxy_test/getting_started/software_setup/optional_software_nx.html#flash-jetson-nx-with-software
2. Transférer le rootfs sur le SSD après avoir booté sur le eMMC : https://github.com/vaul-ulaval/sbts-boot-from-SSD
3. Pour le reste, suivre les étapes sur : https://f1tenth.org/build.html

# Connexion SSH par un autre ordi
1. Se connecter sur le réseau hotspot (Voir section Accès)
2. Ouvrir une connexion SSH sur l'IP qui est stické sur la fan du Xavier (Voir section Accès)