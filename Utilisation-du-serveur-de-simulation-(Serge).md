# Serveur de simulation (Serge)

Grâce au Fond d'Investissement Étudiant (FIÉ), le VAUL a pu se procurer un serveur de simulation performant afin de pouvoir compétitionner et former la relève. La page qui suit expliquera comment y accéder et s'en servir.

## Spécifications du serveur

CPU: Intel Ultra 9 285K (24) @ 5.000GHz

GPU: NVIDIA RTX 5090

RAM: 192 Gb DDR5

Disque: 1 To NVME SSD

Avec un Network Accessible Storage (NAS) de 16 To.

## Premiers pas

D'abord, vous devez vous connecter au routeur du vaul. Connectez vous au réseau wifi `vaul-router`. Ensuite, en fonction de votre système d'exploitation, allez à la section qui vous concerne

### Windows

1. Télécharger [Git Bash](https://git-scm.com/downloads)
2. Ouvrir un terminal Git Bash
3. Poursuivre les étapes de la section Linux en entrant les commandes dans le terminal Git bash

### Linux

1. Créer une clé ssh (Si vous n'en possédez pas déjà une)
```bash
ssh-keygen -f ~/.ssh/vaul -N "" 
```
2. Prendre connaissance de votre clé publique
```bash
cat ~/.ssh/vaul.pub
```
3. Remplir [ce formulaire](https://forms.office.com/Pages/ResponsePage.aspx?id=1Yt3Vj9q00uiZZMWPk1b_tYqGvnvpRhOmxLB9uBsYPtUOTBZMlMwRDVCT0NZRlBBQkI3UlJSWlVQUyQlQCN0PWcu) et demander à l'admin système (William Fecteau) de créer votre compte
4. Créer la configuration SSH pour s'y connecter 
```bash
nano ~/.ssh/config
```

Entrer le texte suivant (Prenez soin de remplacer le placeholder par votre IDUL):
```
Host serge
  HostName 192.168.1.69
  User <IDUL - CHANGE ME> 
  IdentityFile ~/.ssh/vaul
  ForwardX11 yes
  ForwardX11Trusted yes
```
5. Assurez vous d'être connecté au réseau wifi `vaul-router`.
6. Tester la connexion (Pour que cela fonctionne, votre compte doit avoir été créé)
```bash
ssh serge
```

## Connexion avec VSCode

1. Télécharger [VSCode](https://code.visualstudio.com/download) sur votre poste
2. Ourvrir VSCode
3. Télécharger les extensions VSCode suivantes:

![Screenshot from 2025-06-26 15-24-38](https://github.com/user-attachments/assets/8998e8d1-7900-439f-802d-a48e1face3f9)

4. Redémarrer VSCode
5. Faire `Ctrl+Shift+P` et taper 'connect host'. Sélectionner 'Remote-SSH: Connect to host...':

![image](https://github.com/user-attachments/assets/d96ec9e0-17f5-494f-b2cd-f79b2530be21)

6. Dans le dialogue, sélectionner 'serge'. Si tout va bien, VSCode devrait ouvrir une session sur le serveur (Remarquer en bas en gauche SSH: serge):

![Screenshot from 2025-06-26 15-29-39](https://github.com/user-attachments/assets/137b4048-3ae4-41a8-b466-7698297b4b1d)

## Utilisation du simulateur Autodrive

1. Installer [Foxglove Studio](https://foxglove.dev/download) sur votre poste (Outil de visualisation ROS)
2. Ouvrir une session VSCode SSH sur serge (Voir section précédente)
3. File > Open Folder > Sélectionner "/shared_ws/autodrive_roboracer_ws"

![Screenshot from 2025-06-26 15-38-42](https://github.com/user-attachments/assets/f63d5d61-4fed-48ba-a007-894f30789f96)

4. Une fois ouvert, faire `Ctrl+Shift+P` et taper 'dev container rebuild'. Sélectionner 'Dev Containers: Rebuild and Reopen in devcontainer'.

![Screenshot from 2025-06-26 15-42-34](https://github.com/user-attachments/assets/e0e964fd-7349-43c2-9a09-26b8ddc27220)

5. VSCode devrait vous connecter dans le devcontainer de simulation (Remarquer en bas à gauche Dev container):

![Screenshot from 2025-06-26 15-45-02](https://github.com/user-attachments/assets/33aaa2d7-426f-4205-8b50-c9ea5e264ce3)

6. Ouvrir un terminal dans VSCode et faire cette commande pour obtenir le port de Foxglove (Prenez en note):
```bash
echo $FOXGLOVE_PORT
```
7. Encore dans un terminal VSCode, démarrer une noeud de suivi de mur
```bash
ros2 run test_pkg wall_follow_node
```
8. Sur votre machine, ouvrir Foxglove et faire `Shift+Ctrl+O`. Ensuite, y entrer l'url suivant: `ws://192.168.1.69:<VOTRE PORT FOXGLOVE>`.

![Screenshot from 2025-06-26 15-49-14](https://github.com/user-attachments/assets/7a566c26-b4e9-4c2d-be15-ff06a2a6b592)

8. Afficher le scan lidar du topic '/autodrive/roboracer_1/lidar' et observer le véhicule bouger

![Screencast from 06-26-2025 03_52_20 PM](https://github.com/user-attachments/assets/5d34e956-9613-4bb0-95c7-79710bb2800c)

9. Vous êtes maintenant prêt à faire les labs!

> [!IMPORTANT]
> Prenez note que vous devez effectuer vos développement dans le dossier `dev_ws`. Tout travail en dehors de ce répertoire sera perdu

### Laboratoires Roboracer

Pour effectuer les laboratoires vous allez avoir besoin de connaissances de bases sur ROS2 humble. Robot Operating System (ROS) est un middleware s'installant sur Ubuntu permettant de distribuer un système robotique en plusieurs parties. Celui-ci fourni également plusieurs outils indispensable pour le déboguage comme Rviz ou l'enregistrement de rosbags. Pour s'introduire, vous pouvez consulter le [séminaire d'introduction](https://www.youtube.com/watch?v=vAb5SnaJbF0&list=PL125ARjD2GAQM5pfGsJEozWxafsucLw1G&index=4).

Sinon voici quelques liens de notions importantes avant de commencer les labs:
- [Nodes](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html)
- [Topics](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html)
- [Workspace](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html)
- [Package](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html)
- [Pub/Sub Nodes with Python](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)

Pour les laboratoires, chaque lab vient avec une vidéo explicative (En anglais) et avec des instructions et du code template sur Github. Vous pouvez cloner les répertoires dans votre `dev_ws` et essayer de faire les labs

#### Lab 1 - Wall Follow

Apprentissages importants:
- Contrôle PID
- Objectif de contrôle (Suivre le mur à une distance de `d` mètres)

[Vidéo explicative](https://www.youtube.com/watch?v=qIpiqhO3ITY&list=PL7rtKJAz_mPdFDJtufKmqfWRNu55s_LMc&index=6)

[Instructions](https://github.com/f1tenth/f1tenth_lab3_template)

[Solution](https://github.com/vaul-ulaval/wall_following_node/blob/main/src/wall_follow_node.cpp)

Dans votre `dev_ws`:
```bash
git clone https://github.com/f1tenth/f1tenth_lab3_template
colcon build --symlink-install
```

#### Lab 2 - Gap Follow

Apprentissages importants:
- Algorithme réactif
- Évitement d'obstacle de base

[Vidéo explicative](https://www.youtube.com/watch?v=5asfD-_Z9x8&list=PL7rtKJAz_mPdFDJtufKmqfWRNu55s_LMc&index=7)

[Instructions](https://github.com/f1tenth/f1tenth_lab4_template)

[Solution](https://github.com/vaul-ulaval/gap_following/blob/dev/scripts/gap_following_node.py)

Dans votre `dev_ws`:
```bash
git clone https://github.com/f1tenth/f1tenth_lab4_template
colcon build --symlink-install
```