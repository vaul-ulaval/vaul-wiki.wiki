# Serveur de simulation (Serge)

Grâce au [Fond d'Investissement Étudiant (FIÉ)](https://www.flsh.ulaval.ca/philanthropie/philanthropie-au-coeur-lettres-et-sciences-humaines/fonds-dinvestissement-etudiant), le VAUL a pu se procurer un serveur de simulation performant afin de pouvoir compétitionner et former la relève. La page qui suit expliquera comment y accéder et s'en servir. Par la suite, vous serez en mesure d'effectuer des laboratoires d'introduction à la robotique.

<details><summary><strong>Spécifications du serveur</strong></summary>

Pour les intéressés, voici un résumé des spécifications du serveur:

- CPU: Intel Ultra 9 285K (24) @ 5.000GHz

- GPU: NVIDIA RTX 5090

- RAM: 192 Gb DDR5

- Disque: 1 To NVME SSD

- Avec un Network Accessible Storage (NAS) de 16 To.
</details>

## Séminaire 1

Pour référence lors du séminaire 1, voici les [slides présentés](https://ulavaldti.sharepoint.com/:p:/r/sites/VAUL/Documents%20partages/General/VAUL%20Documents/Formations/2025-2026/06%20-%20Simulation.pptx?d=w14795a386a2744daa3c24bc96d8ff919&csf=1&web=1&e=xeQTT3)

## Premiers pas

> [!IMPORTANT]  
> Connectez vous au réseau wifi `vaul-router` ou `vaul-router_5G` dans le local du VAUL. Ensuite, en fonction de votre système d'exploitation, allez à la section qui vous concerne.

<details>
<summary><strong>MacOS (Cliquez pour dérouler)</strong></summary>

1. Télécharger et installer [XQuartz](https://www.xquartz.org/)
2. Redémarrer votre ordinateur
3. Ouvrir XQuartz
4. Poursuivre les étapes de la section Linux
</details>

<details>
<summary><strong>Windows (Cliquez pour dérouler)</strong></summary>

1. Télécharger et installer [Git Bash](https://git-scm.com/downloads)
2. Ensuite, télécharger et installer [VcXSrv](https://vcxsrv.com/) (X server pour Windows)
3. Ouvrir un terminal `Git bash` et exécuter les commandes ci-dessous (Pour coller dans un terminal `Git Bash`, il faut faire `Shift+Insert`, pour coller il faut faire `Ctrl+Shift+C`)
```bash
echo "export DISPLAY=localhost:0.0" >> ~/.bashrc
source ~/.bashrc
```
4. Dans la barre de recherche windows, taper 'terminal'. Clique droit sur terminal et choisir "Exécuter en tant qu'administrateur")
```
setx DISPLAY "localhost:0.0" /M
```
5. Redémarrer votre ordinateur
6. Ouvrir VcXSrv et un terminal Git Bash. (Il est possible que VcXSrv démarre tout seul alors vous pouvez recevoir un message d'erreur disant qu'il est déjà démarré)
7. Poursuivre les étapes de la section Linux en entrant les commandes dans le terminal `Git bash` (Pour coller dans un terminal `Git Bash`, il faut faire `Shift+Insert`. Pour copier il faut faire `Ctrl+Shift+C`)
</details>

<details>
<summary><strong>Linux (Cliquez pour dérouler)</strong></summary>

1. Créer vos clés ssh
```bash
ssh-keygen -f ~/.ssh/vaul -N "" 
```
2. Prendre connaissance de votre clé publique. Copier le résultat de cette commande
```bash
cat ~/.ssh/vaul.pub
```
3. Remplir [ce formulaire](https://forms.office.com/Pages/ResponsePage.aspx?id=1Yt3Vj9q00uiZZMWPk1b_tYqGvnvpRhOmxLB9uBsYPtUOTBZMlMwRDVCT0NZRlBBQkI3UlJSWlVQUyQlQCN0PWcu) et demander à l'admin système (William Fecteau) de créer votre compte
4. Créer la configuration SSH pour s'y connecter 
```bash
nano ~/.ssh/config
```

Entrer le texte suivant (Prenez soin de remplacer le placeholder par votre **idul en minuscule** et bien **retirer les <>**). Pour sauvegarder, faire `Ctrl+X`, puis `y`, puis `Enter`
```
Host serge
  HostName 192.168.1.69
  User <idul>
  IdentityFile ~/.ssh/vaul
  ForwardX11 yes
  ForwardX11Trusted yes
```
5. Assurez vous d'être connecté au réseau wifi `vaul-router` ou `vaul-router_5G`.
6. Tester la connexion (Pour que cela fonctionne, votre compte doit avoir été créé par l'admin système)
```bash
ssh serge
```
7. Si la commande précédente c'est bien exécuté, vous devriez voir `idul@serge` apparaître dans votre terminal.
8. Changez le mot de passe. Par défaut votre mot de passe est votre type de pâte favori :)
```bash
passwd
```
9. Dans le même terminal, on va tester une interface graphique. Vous devriez voir apparaître une fenêtre avec des yeux
```
xeyes
```
10. Si tout se passe bien, vous pouvez ignorer la section problèmes fréquents et aller à [Ouverture d'une session VSCode via SSH](#ouverture-dune-session-vscode-via-ssh)
</details>

### Problèmes fréquents

#### xauth: (argv):1:  bad "add" command line

Après la commande `ssh serge`, si vous voyez `xauth: (argv):1:  bad "add" command line`, assurez vous que votre config `~/.ssh/config` contienne bien 
```
  ForwardX11 yes
  ForwardX11Trusted yes
```

#### no such identity: <path>: No such file or directory

Après la commande `ssh serge`, si vous voyez `no such identity: <path>: No such file or directory`, assurez vous que le chemin vers votre clé SSH soit bon dans votre config `~/.ssh/config`
```
  IdentityFile ~/.ssh/vaul
```

## Ouverture d'une session VSCode via SSH

Avec ces accès SSH, nous allons maintenant ouvrir une session VSCode via SSH sur le serveur.

1. Télécharger [VSCode](https://code.visualstudio.com/download) sur votre poste
2. Ourvrir VSCode
3. Télécharger les extensions VSCode suivantes:

![Screenshot from 2025-06-26 15-24-38](https://github.com/user-attachments/assets/8998e8d1-7900-439f-802d-a48e1face3f9)

4. Redémarrer VSCode
5. Faire `Ctrl+Shift+P` et taper 'connect host'. Sélectionner 'Remote-SSH: Connect to host...':

![image](https://github.com/user-attachments/assets/d96ec9e0-17f5-494f-b2cd-f79b2530be21)

6. Dans le dialogue, sélectionner 'serge'. Si tout va bien, VSCode devrait ouvrir une session sur le serveur (Remarquer en bas en gauche SSH: serge):

![ssh-serge](https://github.com/user-attachments/assets/33cb6cd2-f9ce-4ca8-8c18-73a361a4e489)

## Utilisation du simulateur Autodrive

Une fois VSCode ouvert sur le serveur, nous allons maintenant faire une inception 🤯. Nous allons ouvrir une autre session dans un devcontainer à partir de cette connexion. **Gardez cette hiérarchie en-tête** afin de bien exécuter vos commandes au bon endroit! `Votre poste > VSCode SSH > VSCode Devcontainer via SSH`.

1. Installer [Foxglove Studio](https://foxglove.dev/download) sur votre poste (Outil de visualisation ROS). Vous allez devoir vous créer un compte: **Utilisez votre adresse ULaval**.
2. Ouvrir une session VSCode SSH sur serge
3. File > Open Folder > Sélectionner "shared_ws/autodrive_roboracer_ws"

![Screenshot from 2025-06-26 15-38-42](https://github.com/user-attachments/assets/f63d5d61-4fed-48ba-a007-894f30789f96)

4. Une fois ouvert, faire `Ctrl+Shift+P` et taper 'dev container rebuild'. Sélectionner 'Dev Containers: Rebuild and Reopen in devcontainer'.

![Screenshot from 2025-06-26 15-42-34](https://github.com/user-attachments/assets/e0e964fd-7349-43c2-9a09-26b8ddc27220)

5. VSCode devrait vous connecter dans le devcontainer de simulation (Remarquer en bas à gauche Dev container):

![devcontainer](https://github.com/user-attachments/assets/d0702adf-f8a1-49e2-a3d4-559649b35610)

6. Ouvrir un terminal dans le devcontainer et faire cette commande pour obtenir le port de Foxglove (Prenez en note):
```bash
echo $FOXGLOVE_PORT
```
7. Encore dans un terminal dans le devcontainer, démarrer un noeud de suivi de mur.
```bash
ros2 run reactive_control wall_follow_node
```
8. Sur votre poste, ouvrir Foxglove et faire `Shift+Ctrl+O`. Ensuite, y entrer l'url suivant: `ws://192.168.1.69:<VOTRE PORT FOXGLOVE>`.

![foxglove](https://github.com/user-attachments/assets/7450a3f6-a3c4-49ea-9087-fe400f5c5e0a)

9. Afficher le scan lidar du topic '/autodrive/roboracer_1/lidar' et observer le véhicule bouger

![Screencast from 06-26-2025 03_52_20 PM](https://github.com/user-attachments/assets/5d34e956-9613-4bb0-95c7-79710bb2800c)

10. Vous êtes maintenant prêt à faire les [[Laboratoires Roboracer]]!
