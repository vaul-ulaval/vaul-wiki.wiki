# En bref
Le pure pursuit est un algorithme de contrôle à haute vitesse. Le principe est simple, il permet au robot de suivre une ligne de course de manière très précise. Cette ligne de course est en fait une liste de waypoint. À chaque itération, l'algorithme choisi un waypoint devant le robot de manière stratégique et oriente le robot dans cette direction.
# Implémentation du VAUL
## Documentation des fonctions
### `update_parameters`
Mets à jour périodiquement tous les paramètres du noeud.

### `publish_message`
Publie une commande de vitesse et d'angle de direction sur le topic drive.
De plus, elle s'assure que l'angle de direction est contenu dans une intervalle raisonable.

### `get_velocity`
Récupère la vitesse du goal point et la multiplie par le `velocity_percentage`.

### `visualize_goal`
Visualise le goal point dans Rviz et foxglove

### `get_waypoint`
Récupère le waypoint qui est le plus près du `lookahead_distance`.

### `visualize_goal`