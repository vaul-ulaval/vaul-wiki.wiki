## Objectif

Ce tutoriel vous accompagnera dans l'utilisation du simulateur F1TENTH. On verra comment lancer des noeuds ROS pour faire bouger le robot, puis comment ajouter nos propres packages et les tester en simulation. 


## Préalables

Assurez-vous d'avoir installé et démarré le simulateur en suivant le tutoriel suivant -> [[Installation du simulateur F1TENTH]] 


## Faire bouger le robot

Pour faire bouger le robot dans le simulateur, il suffit de publier des messages sur le topic `/drive`. Testez-le en envoyant le message suivant : 
```sh
ros2 topic 
```

> TODO: Ajouter une manette virtuelle ou un contrôle par clavier dans l'interface Foxglove.


## Disparity Extender

L'algorithme disparity extender est un algorithme réactif qui envoie des commandes au robot, basées seulement sur le dernier scan lidar reçu sur le topic `/scan`. Dans ce mode, le robot cherche la direction dans le scan permettant la plus longue ligne droite, modifie son orientation pour aller dans cette direction et ajuste sa vitesse en fonction de la longueur de la ligne droite. 

Vous pouvez lancer disparity extender avec la commande suivante : 

```sh
ros2 launch vaul_f1tenth_system disparity_extender.launch.py
```

Pour plus de détails, l'algorithme est très bien expliqué dans le [blog suivant](https://www.nathanotterness.com/2019/04/the-disparity-extender-algorithm-and.html). 

## Cartographie de la piste

TODO


## Génération de lignes de course

TODO
> Pour l'instant, voir le [[Protocole de déploiement (F1TENTH)]]


## COURSE !

Pour lancer le robot en mode course, exécutez la commande suivante : 

```sh
ros2 launch vaul_f1tenth_system race.launch.py
```

Vous devriez voir apparaître la ligne de course planifiée et le bolide devrait tenter de la suivre. 

