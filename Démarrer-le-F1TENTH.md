## Premiers pas

### 0. Prérequis

* Avoir à proximité le **robot** F1TENTH
* Se procurer une batterie dans le placard inflammable jaune du **workshop** avec le **voltmètre** 
* Se procurer la **manette** dont le dessous indique `vaul`

### 1. Brancher la batterie

Afin de démarrer le F1TENTH il faut :

* **Brancher** le signe moins du **voltmètre** du côté du fil noir de la batterie avant de le brancher au **robot** :

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step0.jpg" width=750/>
</p>
<br/>

* **Brancher** la batterie avec le .. au robot :

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step1_2.jpg" width=750 />
</p>
<br/>

### ! Ne PAS oublier de remettre la batterie dans le placard une fois terminé !

### 2. Allumer la switch sur le power board

* **Appuyer** sur le bouton pour démarrer le **power board**, une LED rouge devrait s'allumer :
<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step2_0.png" width=750 />
</p>
<br/>

### 3. Se connecter au wifi du F1TENTH

* Démarrer l'ordinateur du VAUL dans le **workshop**
* Entrer le **mot de passe** : `macaroni`
* Attendre une minute après avoir démarré la switch pour se connecter au **wifi**
* Se connecter au réseau **wifi** `vaul-f1tenth` et rentrer le mot de passe `macaroni`.

### 4. Se connecter au secure shell (ssh)

* Ouvrir un **terminal** (ctrl + alt + T)
* **Copier** la commande : `ssh -X vaul-f1tenth@10.42.0.1`
* **Coller** la commande (ctrl + shift + V) dans le terminal puis appuyer sur `Enter`
* Répondre au terminal par le **mot de passe** du ssh : `vaul`

### 5. Ajouter le ssh dans l'éditeur de code

* Ouvrir l'éditeur de code **VS CODE** sur l'ordinateur
* Clicker sur l'onglet **Remote** dans le menu à gauche:

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step4_0.png" width=750 />
</p>
<br/>

* Cliker sur **ajouter un ssh** et rentrer le nom du ssh suivant :

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step5_0.png" width=750 />
</p>
<br/>

* Rentrer le **mot de passe** du ssh : `vaul`

* Clicker sur l'onglet **Explorer** et sélectionner **Open folder**, appuyer sur `Entrer`
* Rentrer à nouveau le **mot de passe** `vaul`

Te voilà maintenant dans les fichiers du robot F1TENTH.

### 6. Vérifier les commandes qui tournent sur le robot

* Retourner dans le **terminal** et lancer la commande `ros2 topic list`.
Cette commande affiche actuellement la liste des topics qui pemettent la **publication** et **l'abonnement** aux données qui contrôlent le F1TENTH.

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step8.png" width=750 />
</p>
<br/>

### 7. Piloter le robot

Finalement l'étape la plus intéressante celle de conduire le F1TENTH.

* Prendre la **manette** et appuyer sur le **bouton** mode pour éteindre la LED jaune
* Maintenir le bouton arrière **LB** et utiliser le **joystick gauche** pour accélerer et le **joystick droit** pour guider les roues.


<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step9_0.png" width=750 />
</p>
<br/>

### 8. Afficher les informations envoyées au robot

* Dans le **terminal** entrer la commande `ros2 topic echo /joy` 
* Bouger les **joysticks** pour afficher les informations envoyées au robot
* Faire **Ctrl + C** pour interrompre la commande

* **Entrer** la commande `rqt_graph` pour **afficher le graphique** de fonctionnement des noeuds et topics en cours
* Clicker sur **Nodes and topics** :

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step10.jpg" width=750 />
</p>
<br/>

* Entrer dans un nouveau **terminal** la commande `ros2 topic echo /teleop` pour voir les informations du joystick envoyé au commandes du robot

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step11.png" width=750 />
</p>
<br/>




### Pour en apprendre plus sur le fonctionnement du robot tu peux découvrir les divers fonctionnalités de ROS en suivant la vidéo : [Introduction à ROS](https://www.youtube.com/watch?v=vAb5SnaJbF0&list=PL125ARjD2GAQM5pfGsJEozWxafsucLw1G&index=3) et suivre d'autres [Séminaires de robotique](https://github.com/vaul-ulaval/vaul-wiki/wiki/S%C3%A9minaires-de-robotique-mobile).