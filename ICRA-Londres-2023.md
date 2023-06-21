# Résultats
Placement des qualifications : 5ème 

Défaite en quart de finale contre l'équipe PUT-PPI

# Leçons apprises
* La majorité des équipes apportent leur propre équipement réseau, ce qui cause donc beaucoup d'interférence dans la pièce. On a eu beaucoup de difficultés avec le réseau car il était difficile de lancer des commandes sur le robot, les transferts étaient lent et il était impossible de lancer rviz. 
* Une de nos erreurs les plus coûteuses a été une erreur de signe entre l'odométrie en simulation et sur le bolide. **Ne plus jamais faire des inversements de signes à même le code!!!**. 
* Les règlements sur le site web de la compétition semble beaucoup plus stricts que dans la réalité. Par exemple, il était écrit : "The teams need to demonstrate that they are able to compete in a time trial on the map without any obstacles as well as finish the laps without collision on the same map with obstacles that are unknown prior to run time". La partie d'évitement d'obstacle inconnu n'a jamais été testée (Beaucoup d'équipes roulait des pure pursuit sans aucun évitement d'obstacles)
* Lors des périodes de pratique, toutes les équipes sont sur la piste en même temps, il faut donc être prêt à réparer le bolide à tout moment car les accidents sont fréquents
* On peut créer plus d'une équipe provenant du même lab/école
* Pendant les head-to-head, chaque véhicule démarre à un endroit différent sur la piste
* Toujours trainer les outils et les pièces de rechange avec nous sur le site

# Pistes d'amélioration pour la prochaine compétition
* Avoir un setup réseau plus solide avec un routeur et des solutions de backup en cas de problèmes 
* Vérifier l'utilisation des différentes bandes Wi-Fi et sélectionner le meilleur canal sur le routeur
* Prévoir un écran externe pour debug sur le robot
* Installer une switch pour pouvoir se plugger en Ethernet sur le robot sans débrancher le lidar
* Corriger le problème d'inversion de l'odométrie directement sur le robot (Voir [ici](https://f1tenth.readthedocs.io/en/foxy_test/getting_started/driving/drive_calib_odom.html#calibrating-the-steering-and-odometry))
* Améliorer la loop de génération des racelines, ce serait bien de générer les racelines directement sur le robot pour éviter les transferts inutiles
* Regarder plus en détails les paramètres de la génération de racelines
* Se développer un outil pour pouvoir manipuler manuellement nos racelines (position des points + vitesse)
* Utiliser le même repo git autant sur le bolide qu'en simulation (Pour chaque algo/stratégie, avoir un launch file pour la simulation et un pour le vrai bolide)
* Solidifier notre processus de debugging par exemple avec l'utilisation de rviz/foxglove avec des rosbags. (Voir [ici](https://www.youtube.com/watch?v=_RB63z6lUEE))
* Pour avoir une localisation plus solide, il serait intéressant d'explorer la possibilité d'utiliser un filtre de Kalman
* Implémenter un MAP controller au lieu du pure pursuit (Voir [ici](https://github.com/ETH-PBL/MAP-Controller))
* Se créer un repo git avec des fonctions utils qui reviennent souvent (Setup de params, calcul index->rad/rad->index, visualisation de waypoints, etc.)
* Utiliser des pneus qui sont mieux adaptés à la piste
* Positionner le centre de gravité le plus bas possible
* Prévoir un support à gopro ou une façon simple d'enregistrer avec la caméra embarquée
* Utiliser des suspensions plus dures
* Prévoir des pièces de rechange pour tout ce qui pourrait casser

