# Setup réseau

## Vue d'ensemble

Nous utilisons un routeur qui créé un réseau local avec les deux bolides et un Network Access Storage (NAS). Un NAS est simplement un système de fichiers disponibles à tout le monde sur le réseau pour faciliter le transfert de fichiers des cartes par exemple. Afin d'avoir accès à Internet, le routeur bridge vers un autre réseau wifi (Dans notre cas eduroam). Voici un schéma du setup réseau avec les différentes adresses IP importantes:
  
![Diagramme réseau](https://github.com/vaul-ulaval/vaul-wiki/blob/main/Images/Robots/F1TENTH/reseau_f1tenth.png)

## Démarrer le routeur

1. Trouver la boîte à outil noir avec le routeur et le Raspberry Pi dedans
2. Brancher les deux prises d'alimentation
3. Appuyer sur le bouton power derrière le routeur et allumer la switch sur le fil d'alimentation du Raspberry Pi
4. À partir de votre ordinateur, se connecter sur le réseau wifi `vaul-router_5G` (Le mot de passe est le même que sur l'ancien access point)
5. Pour vérifier que le routeur fonctionne, aller sur http://192.168.1.1 et se connecter avec le user `vaul` et le même mot de passe que le réseau wifi
6. Vérifier que vous avez bien accès à Internet quand vous êtes branché sur le wifi du routeur

## Se connecter sur un véhicule

1. S'assurer que le [routeur est bien démarré](#démarrer-le-routeur)
2. Mettre la batterie dans le bolide (Et attendre quelque temps pour qu'il démarre et setup son réseau comme il faut)
3. Regarder le sticker sur le robot pour avoir son adresse IP
4. Utiliser cette adresse IP pour se ssh dessus. Par exemple `ssh vaul-f1tenth@192.168.1.101` (Le mot de passe est écrit sur le sticker)

## Suite
Bien connecter sur le véhicule? [[Démarrons le|Démarrer et piloter un F1tenth]]!

## Archive (Hotspot) 
Avant l'achat du routeur, les 2 bolides généraient un hotspot réseau avec [linux-wifi-hotspot](https://github.com/lakinduakash/linux-wifi-hotspot). Cela permettait de créer un point d'accès depuis le F1TENTH, en plus d'être connecté à internet. Par contre, la puissance du réseau est beaucoup plus faible qu'avec le routeur et ce n'est pas viable en compétition. Pour activer/désactiver le hotspot, il faut faire : 

> `sudo systemctl enable create_ap.service`

> `sudo systemctl disable create_ap.service`