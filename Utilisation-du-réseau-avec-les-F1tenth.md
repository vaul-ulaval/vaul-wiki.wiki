# Setup réseau

## Vue d'ensemble

Nous utilisons un routeur qui créé un réseau local avec les deux bolides et un Network Access Storage (NAS). Un NAS est simplement un système de fichiers disponibles à tout le monde sur le réseau pour faciliter le transfert de fichiers des cartes par exemple. Afin d'avoir accès à Internet, le routeur bridge vers un autre réseau wifi (Dans notre cas eduroam). Voici un schéma du setup réseau avec les différentes adresses IP importantes:
  
![setup-reseau](https://github.com/vaul-ulaval/vaul-wiki/assets/45368061/65a3ad16-985d-4bef-b846-ae9671278695)

## Démarrer le routeur

1. Trouver la boîte à outil noir avec le routeur et le Raspberry Pi dedans
2. Brancher les deux prises d'alimentation
3. Appuyer sur le bouton power derrière le routeur et allumer la switch sur la fil d'alimentation du Raspberry Pi
4. À partir de votre ordinateur, se connecter sur le réseau wifi `vaul-router_5G` (Le mot de passe est le même que sur l'ancien access point)
5. Pour vérifier que le routeur fonctionne, aller sur http://192.168.1.1 et se connecter avec le user `vaul` et le même mot de passe que le réseau wifi
6. Vérifier que vous avez bien accès à Internet quand vous êtes branché sur le wifi du routeur

## Se connecter sur un véhicule

1. S'assurer que le [routeur est bien démarré](#démarrer-le-routeur)
2. Mettre la batterie dans le bolide (Et attendre quelque temps pour qu'il démarre et setup son réseau comme il faut)
3. Regarder le sticker sur le robot pour avoir son adresse IP
4. Utiliser cette adresse IP pour se ssh dessus. Par exemple `ssh vaul-f1tenth@192.168.1.217` (Le mot de passe est écris sur le sticker)

## Suite
Bien connecter sur le véhicule? [[Démarrons le|Démarrer et piloter un F1tenth]]!