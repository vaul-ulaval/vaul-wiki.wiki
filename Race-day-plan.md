# Race day plan

Avant de suivre le plan, vous devriez être familier avec les sujets suivants:
- [[Utilisation du réseau avec les F1tenth]]
- [[Démarrer et piloter un F1tenth]]

## 1. Cartographier la piste
### Étapes sur le bolide
```bash
cd ~/f1tenth_ws
./startup.bash
cd /mnt/nas/maps
ros2 launch slam_toolbox online_async_launch.py  params_file:=/home/vaul-f1tenth/f1tenth_ws/src/main/vaul_f1tenth_system/config/f1tenth_online_async.yaml
```

### Étapes sur votre poste:
```bash
export ROS_DOMAIN_ID=9
rviz2
```

### Étapes sur rviz
1. Aller dans panels>add new panel et ajouter le panel de slam_toolbox (S'il n'est pas là, installer le package de slam_toolbox pour rviz).
2. Se place sur le frame `map`
3. Ajouter by topic `/map`
4. Arrêter et relancer la commande pour lancer la carto sur le robot (Sinon rviz n'affichera pas la map)
5. Faire rouler le robot lentement autour de la piste (La map devrait update en temps réel sur rviz)
7. Une fois satisfait, sur le panel slam_toolbox, sauvegarder la map sur le nas `/mnt/nas/maps/<map-name>`

## 2. Génération de racelines
TODO

## 3. Tuning du pure_pursuit
TODO