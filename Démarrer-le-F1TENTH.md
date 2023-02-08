## Premiers pas

### 1. Brancher la batterie

Afin de démarrer le F1TENTH il faut :

* Prendre une batterie disponible dans le placard **inflammable** jaune dans le **workshop**
* Brancher le ... aux deux broches de la batterie avant de le brancher au **robot** :

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step0.jpg" />
</p>
<br/>

* Brancher la batterie avec le .. au robot :

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step1_2.jpg" />
</p>
<br/>

### ! Ne PAS oublier de remettre la batterie dans le placard une fois terminé !

### 2. Allumer la switch sur le power board

* Appuyer sur le bouton pour démarrer le power board, une LED rouge devrait s'allumer :
<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step2.jpg" />
</p>
<br/>

### 3. Se connecter au wifi du F1TENTH

* Démarrer l'ordinateur du VAUL dans le **workshop**
* Entrer le mot de passe : `macaroni`
* Attendre une minute après avoir démarré la switch pour se connecter au **wifi**
* Se connecter au réseau `vaul-f1tenth` et rentrer le mot de passe `macaroni`.

### 4. Se connecter au secure shell (ssh)

* Ouvrir un terminal (ctrl + alt + T)
* Entrer la commande : `ssh vaul-f1tenth@10.42.0.1` et appuyer sur `Enter`
* Répondre au terminal par le mot de passe du ssh : `vaul`

### 5. Ajouter le ssh dans l'éditeur de code

* Ouvrir VS CODE dans le terminal via la commande : `code`
* Clicker sur l'onglet **Remote** dans le menu à gauche:

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step4_0.png" />
</p>
<br/>

* Cliker sur ajouter un ssh et rentrer le ssh :

<br/>
<br/>

<p align="center">
  <img src="https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/step5_0.png" />
</p>
<br/>

*Revenir sur l'onglet fichier et Sélectionner Open folders, appuyer sur `Entrer`








### Pour en apprendre plus sur les fonctionnalités de ROS tu peux suivre la vidéo : [Introduction à ROS](https://www.youtube.com/watch?v=vAb5SnaJbF0&list=PL125ARjD2GAQM5pfGsJEozWxafsucLw1G&index=3) et suivre d'autres [Séminaires de robotique](https://github.com/vaul-ulaval/vaul-wiki/wiki/S%C3%A9minaires-de-robotique-mobile).