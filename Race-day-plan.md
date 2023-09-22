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
1. Télécharger [FoxGlove Studio](https://foxglove.dev/download)
2. Lancer FoxGlove
3. Cliquer sur Open connection>Ros bridge et changer "localhost" pour l'adresse Ip du robot (Exemple pour le robot 2: "ws://192.168.102:8765")
4. Cliquer sur le frame 3D
5. Cliquer sur le petit oeil à côté du `/map` pour afficher la map
6. Faire rouler le robot lentement autour de la piste (La map devrait update en temps réel sur rviz)

### Étape sur le bolide
Une fois que la map est complète, retourner sur le terminal du bolide et faire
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
cd /mnt/nas/maps/<map-name>.yaml ~/f1tenth_ws/src/localization/particle_filter/maps/
sudo ln -s <map-name>.yaml current.yaml
```

## 3. Tuning du pure_pursuit
TODO