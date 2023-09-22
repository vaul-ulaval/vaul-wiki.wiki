Cette page présente les étapes à suivre lors d'un déploiement du robot.

## Préalables 
Avant de commencer : 
1. Brancher le router et le NAS (voir [[Utilisation du réseau avec les F1tenth]])
2. Allumer le robot et valider qu'il fonctionne avec la manette (voir [[Utilisation du réseau avec les F1tenth]])
3. Connecter votre ordinateur au réseau Wi-Fi de router (vaul-router)
4. Installer [Foxglove Studio](https://foxglove.dev/download) ou avoir RViz fonctionnel sur Linux
5. Monter une piste de course

> **Warning** 
> La méthode pour démarrer le bolide a changé récemment voir [[Démarrer et piloter un F1tenth]] pour les détails

## 1. Connexion au robot et visualisation
Pour se connecter au robot, ouvrir un terminal sur votre ordinateur et exécuter : 
```bash
ssh vaul-f1tenth@<ip-robot>
```
> Note: l'adresse IP est écrite sur chaque robot.

Pour visualiser le nuage de points, ouvrir Foxglove et cliquer sur *Open Connection* > *Rosbridge* et changer "localhost" pour l'adresse IP du robot. 
> Exemple pour le robot 2: "ws://192.168.102:9090")
 
Cliquer ensuite sur le panel 3D au centre, puis dans le panneau de gauche, activer la visualisation du point cloud en cliquant sur l'oeil près du topic \scan. 

**Alternativement**, vous pouvez visualiser avec RViz (si vous êtes sur Linux) en exécutant: 
```bash
rviz2
```
Dans RViz, vous pouvez voir le point cloud en cliquant sur *Add* (en bas à gauche), onglet *By Topic* et sélectionnez \scan.
> Suggestion : sauvegardez vos config RViz ou Foxglove pour sauver du temps la prochaine fois. Des configs préfaites seront bientôt disponibles dans un repo près de chez vous.

## 2. Cartographie de la piste
Avant de faire la carte, s'assurer que le bolide est démarré et qu'on peut le contrôler avec la manette.
### Étapes sur le bolide (dans le terminal SSH)
```bash
ros2 launch vaul_f1tenth_system mapping.launch.py
```

### Étapes sur votre poste:
1. Ouvrir FoxGlove ou RViz
2. Ajouter le topic \map à la visualisation (vous devriez voir la carte apparaître)
3. Maintenir le bouton "A" de la manette pour faire rouler le robot lentement autour de la piste
4. Valider que la carte est cohérente (vous pouvez faire plusieurs tours de pistes)

### Étape sur le bolide
Une fois que la carte est complète, retourner sur le terminal SSH du bolide et faire
```bash
~/f1tenth_ws/scripts/save_map.bash /mnt/nas/maps/<map-name>
```

## 3. Génération de racelines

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

## 4. RACE ! 
TODO