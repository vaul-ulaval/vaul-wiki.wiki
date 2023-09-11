## Démarrer un F1tenth

**Pré-requis:**
* [[Démarrer le routeur et  se connecter sur un bolide|Utilisation du réseau avec les F1tenth]]


1. Une fois connecté via SSH sur un bolide, faites les commandes suivantes
```bash
cd f1tenth_ws
./startup.bash 
```
2. Afin de vérifier que tout est démarrer, faire `screen -r startup` (Valider qu'il n'y a pas de messages d'erreurs)
* Note: Pour sortir du screen, faire `Ctrl+a` suivi de `d` 

## Arrêter un F1tenth
1. Sortir du screen de startup (Si ce n'est pas déjà fait) et faire `killall screen`.

## Contrôles avec la manette du F1tenth

Pour contrôler le F1tenth, démarrer la mannette correspondante avec le # du F1tenth démarré.


Boutons:
* `B`: Deadman switch (Toujours enfoncer ce bouton pour pouvoir piloter le bolide, aussitôt qu'il n'est plus enfoncé, tout est arrêté)
* `RB`: Avancer
* `LB`: Reculer
* `Joystick gauche`: Faire tourner les roues