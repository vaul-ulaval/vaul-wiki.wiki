## Objectif

Ce tutoriel vous accompagnera dans l'utilisation du simulateur F1TENTH. On verra comment lancer des noeuds ROS pour faire bouger le robot, puis comment ajouter nos propres packages et les tester en simulation. 


## Préalables

Assurez-vous d'avoir installé le simulateur en suivant le tutoriel suivant -> [[Installation du simulateur F1TENTH]] 

 
## Structure du workspace

Le dossier `f1tenth_dev_ws` que vous avez cloné dans le tutoriel précédent est un workspace ROS contenant différents packages utilisés par le robot. Vous y trouverez les dossiers suivants : 

* `src`: Contient tout le code source, donc le code Python et C++ qui peut être modifié.
* `build`: Contient les fichiers de compilation intermédiaires générés par la compilation du workspace.
* `install`: Contient les packages compilés, c.-à-d. la version du code qui sera exécutée par ROS. 
* `log`: Contient des journaux de compilation. 

En explorant le dossier `src`, vous trouverez les différents packages utilisés par le robot, sous-divisés dans des sous-dossiers. Le package principal se trouve dans `main/vaul_f1tenth_system`, il contient tous les fichiers de configurations et les fichiers de démarrage du robot. 


## Démarrage du simulateur

Ouvrez le workspace dans VSCode et lancez le Dev Container (F1 -> "Dev Containers: Reopen in Container")
  > Note: Sur Windows et Mac, vous devez toujours lancer l'application Docker Desktop avant de lancer le simulateur.

Pour démarrer le simulateur, lance le fichier `simulator.launch.py` contenu dans le package `vaul_f1tenth_system`, avec la commande suivante :

```sh
ros2 launch vaul_f1tenth_system simulator.launch.py
```

> Note : Par défaut, on simule un seul robot, mais il est possible d'en simuler plusieurs en changeant le paramètre `number_of_agent` dans le fichier `src/main/vaul_f1tenth_system/config/simulator.yaml`.


## Visualisation

1. Ouvrir Foxglove Studio > Open connection > Rosbridge > Open.

2. Cliquer sur Layout > Import from file et importer le layout dans src/main/vaul_f1tenth_system/visualization/foxglove.json

3. Vous devriez voir apparaître la voiture, le scan lidar et la piste de course. 

> Note: Demandez au directeur logiciel de vous ajouter à l'équipe Foxglove, vous aurez accès aux layouts créés par l'équipe. 


## Cartographie de la piste

TODO

## Génération de lignes de course

TODO
> Pour l'instant, voir le [[[Protocole de déploiement (F1TENTH)]]

## COURSE !

Pour lancer le robot en mode course, exécutez la commande suivante : 

```sh
ros2 launch vaul_f1tenth_system race.launch.py
```

Vous devriez voir apparaître la ligne de course planifiée et le bolide devrait tenter de la suivre. 

