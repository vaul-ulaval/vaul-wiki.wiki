Voici un endroit où l'on répertorie les problèmes rencontrés et résolus par le passé. Ça pourrait vous sauver beaucoup d'heures de chercher ici avant de creuser l'internet. 

## Problème de connexion entre Manette Xbox et Jetson

**Symptômes** : La manette Xbox est bien connectée au robot, le driver [xone](https://github.com/medusalix/xone) est installé et [jstest](https://manpages.ubuntu.com/manpages/xenial/en/man1/jstest.1.html) permet bien de voir les inputs envoyés par la manette. Par contre, le joy topic de ROS n'arrive pas à s'y connecter et la commande `ros2 run joy joy_enumerate_devices` n'affiche pas la manette Xbox.

**Solution** : Le problème venait des permissions de /dev/input/eventX qui n'étaient pas accordées à $USER. La solution est d'ajouter "user" au groupe "input" avec la commande suivante : 

```
sudo usermod -a -G input $USER
```