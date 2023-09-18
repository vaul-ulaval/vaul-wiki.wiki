# Race day plan

Avant de suivre le plan, vous devriez être familier avec les sujets suivants:
- [[Utilisation du réseau avec les F1tenth]]
- [[Démarrer et piloter un F1tenth]]

> **Warning** 
> La méthode pour démarrer le bolide a changé récemment voir [[Démarrer et piloter un F1tenth]] pour les détails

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
export ROS_DOMAIN_ID=<numéro du domain id> # 8 pour le robot #1 et 9 pour le #2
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

### Étapes sur votre poste
1. Mounter le NAS sur votre ordi
```bash
sudo apt install cifs-utils # Si ce n'est pas déjà fait
sudo mkdir -p /mnt/nas
sudo mount -t cifs //192.168.1.106/f1tenth /mnt/nas -o gid=$(id -g),uid=$(id -u) # Mounter le NAS sur le filesystem de votre ordi
```
2. Aller dans le dossier avec le repo de génération de raceline sur votre ordi (https://github.com/vaul-ulaval/f1tenth-raceline-optim)
```bash
# S'assurer d'avoir suivi l'installation dans le README.md du repo 
source ./.venv/bin/activate # Activer l'environnement virtuel python
cd wrappers
python gen-centerline.py --map-path /mnt/nas/maps/<map-name>.pgm
python gen-raceline.py --track-path /mnt/nas/maps/<map-name>.csv
```
Note: S'assurer que la deuxième commande, le graphique n'ai pas de 'hairy line'. Sinon éditer l'image dans Gimp ou modifier le thresold en passant le paramètre `python gen-centerline.py --map-path /mnt/nas/maps/<map-name>.pgm --thresold 0.6`

### Étapes sur le bolide
Effectuer ces étapes uniquement si on veut l'utiliser sur le robot
```bash
cd ~/f1tenth_ws/src/control/pure_pursuit/racelines/
cp /mnt/nas/maps/<map-name>.raceline .
sudo ln -s <map-name>.raceline current.raceline # Créé un lien pour que pure_pursuit utilise la map dans le futur
```

## 3. Tuning du pure_pursuit
TODO