## Contexte 

Les outils utilisés sur les robots, notamment le Robot Operating System (ROS) et le simulateur F1TENTH, sont basés sur le système d'exploitation Linux. Afin de garantir le fonctionnement de ces outils sur votre machine, veuillez suivre les instructions suivantes afin d'installer Linux sur votre ordinateur. Pour une brève introduction, voici une [courte vidéo](https://youtu.be/zA3vmx0GaO8) décrivant ce qu'est Linux.

On vous offre différentes options d'installations, vous choisirez votre préféré en fonction de votre ordinateur. L'option 1 est la plus fiable si vous avez **au moins 60-80 GB** d'espace libre sur votre disque dur et êtes prêt à tenter l'expérience Linux à fond. L'option 2 est pratique si vous êtes sur Windows et préférez y rester. L'option 3 est la plus simple, mais demande beaucoup de ressources à l'ordinateur. 

## Option 1 : Dual Boot (Avancé)

La meilleure option pour garantir le fonctionnement des logiciels est d'installer Linux (ou plutôt Ubuntu), directement sur votre machine. *Dual Boot* signifie que vous aurez 2 systèmes d'exploitation installés en même temps sur votre ordinateur. Cette méthode fonctionne autant sur Windows que MacOS. Notez que vous aurez besoin d'**au moins 60-80 GB** d'espace libre sur votre disque dur et d'une clé USB vide de plus de 8GB.

L'installation de Linux est sécuritaire, mais il est préférable de faire une sauvegarde de vos fichiers au préalable au cas où cela tournerait mal.

Une fois que c'est fait, suivez l'un des guides suivants : 

  - Windows 10/11 : [How To Dual Boot Linux and Windows 11](https://www.tomshardware.com/how-to/dual-boot-linux-and-windows-11)
  - MacOS : [How to Install and Dual Boot Linux on Your Mac](https://www.makeuseof.com/tag/install-linux-macbook-pro/)


## Option 2 : WSL2 (Windows 10/11 seulement)

Windows Subsystem for Linux (WSL) est un environnement Linux intégré à Windows, ce qui permet aux deux systèmes d'exploitation de cohabiter et évite de devoir constamment redémarrer pour changer entre Windows et Linux. L'installation est très simple : 

  1. Faire toutes les mises à jour dans Windows Update.
  2. Activer la fonctionnalité WSL : 
    - Ouvrir Panneau de configuration > Programmes > Activer ou désactiver des fonctionnalités Windows
    - Cocher 'Sous-système Windows pour Linux' et 'Virtual Machine Platform'
    - Redémarrer l'ordinateur
  3. Ouvrir le Microsoft Store, chercher 'WSL' et installer 'Windows Subsystem for Linux' et 'Ubuntu 20.04'.
  4. Démarrer le programme Ubuntu 20.04 et choisir un nom d'utilisateur et mot de passe.

En cas d'erreur suite à l'installation de WSL2, veuillez vous référer à la [page suivante](https://learn.microsoft.com/fr-fr/windows/wsl/troubleshooting). 
Des ressources supplémentaires de configuration sont disponibles [ici](https://learn.microsoft.com/en-us/windows/wsl/setup/environment?source=recommendations).


## Option 3 : Machine virtuelle 

Une machine virtuelle Ubuntu 20.04 est aussi disponible