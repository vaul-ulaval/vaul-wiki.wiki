### ➡️ [Lien vers le code](https://github.com/vaul-ulaval/pure_pursuit)

# En bref
Le [pure pursuit](https://github.com/vaul-ulaval/pure_pursuit) est un algorithme de contrôle à haute vitesse. Le principe est simple, il permet au robot de suivre une ligne de course de manière très précise. Cette ligne de course est en fait une liste de waypoint. À chaque itération, l'algorithme choisi un waypoint devant le robot de manière stratégique et oriente le robot dans cette direction.

# Les mathématiques
Cette lecture du cours F1TENTH explique très bien le fonctionnement de l'algorithme d'un point de vue mathématique.
- [liens vers la lecture](https://f1tenth-coursekit.readthedocs.io/en/latest/lectures/ModuleD/lecture13.html)

# Implémentation du VAUL

## Choix de design
L'algorithme [pure pursuit](https://github.com/vaul-ulaval/pure_pursuit) du VAUL dépend de 2 noeuds:

1. Le [waypoint_publisher_node](https://github.com/vaul-ulaval/waypoint_publisher_node) qui s'occupe de charger la liste de waypoints en mémoire et la publier sur un topic.

2. Le [pure_pursuit](https://github.com/vaul-ulaval/pure_pursuit) qui contient la logique de contrôle.

## Utilisation du pure pursuit
Pour utiliser le pure pursuit, il est nécessaire de faire une carte de l'environnement. Par la suite, on peut générer une raceline pour le robot à l'aide du [gui de génération de racelines](https://github.com/vaul-ulaval/f1tenth-raceline-gui). Finalement, on peut utiliser l'algorithme pour suivre cette raceline.

### ➡️ [Protocole de déploiement](https://github.com/vaul-ulaval/vaul-wiki/wiki/Protocole-de-d%C3%A9ploiement-%28F1TENTH%29)

## Documentation des fonctions

### `to_radians`, `to_degrees` et `p2pdist`
C'est 3 fonctions utilitaires.

### `get_waypoint`
Récupère le waypoint qui est le plus près du `lookahead_distance`. Cette opération se fait en 2 temps:
1. On trouve le waypoint le plus près du robot.
2. On itère vers l'avant jusqu'à ce que l'on trouve le waypoint qui se rapproche le plus de la distance `lookahead_distance` du robot.

### `quat_to_rot`
Permet de convertir un quaternion en une matrice de rotation.

### `transformandinterp_waypoint`
Permet de transformer un waypoint du référenciel monde vers le référenciel du robot.

### `pid_controller`
Permet de calculer le `steering_angle` depuis le goal point selon les maths décrite plus haut. La fonction applique aussi un pid à l'angle pour une conduite plus fluide.

### `get_velocity`
Récupère la vitesse du goal point et la multiplie par le `velocity_percentage`.

### `publish_message`
Publie une commande de vitesse et d'angle de direction sur le topic drive.
De plus, elle s'assure que l'angle de direction est contenu dans une intervalle raisonable.

### `odom_callback`
Permet la mise à jour de la raceline.

### `waypoints_callback`
C'est la fonction qui est appelée à chaque fois que la position du robot change. C'est ici qu'on calcule le steering_angle et la vitesse à envoyer comme commande au robot.

### `visualize_goal`
Visualise le goal point dans Rviz et foxglove.

### `update_parameters`
Mets à jour périodiquement tous les paramètres du noeud.