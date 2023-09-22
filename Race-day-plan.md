# Race day plan

Avant de suivre le plan, vous devriez être familier avec les sujets suivants:
- [[Utilisation du réseau avec les F1tenth]]
- [[Démarrer et piloter un F1tenth]]

> **Warning** 
> La méthode pour démarrer le bolide a changé récemment voir [[Démarrer et piloter un F1tenth]] pour les détails

## 1. Cartographier la piste
S'assurer que le bolide est démarré et qu'on peut le contrôler avec la manette
### Étapes sur le bolide
```bash
ros2 launch vaul_f1tenth_system mapping.launch.py
```

### Étapes sur votre poste:
```bash
export ROS_DOMAIN_ID=<numéro du domain id> # 8 pour le robot #1 et 9 pour le #2
rviz2
```

### Étapes sur rviz
1. Se placer sur le frame `map`
2. Ajouter by topic `/map`
3. Si rviz n'affiche pas la maps, arrêter et relancer la commande pour lancer la carto sur le robot
4. Faire rouler le robot lentement autour de la piste (La map devrait update en temps réel sur rviz)
5. Une fois satisfait, faire
```bash
~/f1tenth_ws/scripts/save_map.bash /mnt/nas/maps/<map-name>
```

## 2. Génération de racelines

### Étapes sur votre poste
1. Mounter le NAS sur votre ordi
```bash
sudo apt install cifs-utils # Si ce n'est pas déjà fait
sudo mkdir -p /mnt/nas
# Mounter le NAS sur le filesystem de votre ordi
sudo mount -t cifs //192.168.1.10/f1tenth /mnt/nas -o gid=$(id -g),uid=$(id -u) 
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
Effectuer ces étapes uniquement si on veut utiliser la map sur le robot
```bash
# Créé un lien pour que pure_pursuit utilise la map dans le futur
cp /mnt/nas/maps/<map-name>.raceline ~/f1tenth_ws/src/control/pure_pursuit/racelines/
sudo ln -s <map-name>.raceline current.raceline 

# Créé un lien pour que particle_filter utilise la map dans le futur
```bash
cd /mnt/nas/maps/<map-name>.yaml ~/f1tenth_ws/src/localization/particle_filter/maps/
sudo ln -s <map-name>.yaml current.yaml
```

## 3. Tuning du pure_pursuit
TODO