## Contexte 

Les outils utilisés sur les robots, notamment le Robot Operating System (ROS) et le simulateur F1TENTH, sont basés sur le système d'exploitation Linux. Afin de garantir le fonctionnement de ces outils sur votre machine, veuillez suivre les instructions suivantes afin d'installer Linux sur votre ordinateur. Pour une brève introduction, voici une [courte vidéo](https://youtu.be/zA3vmx0GaO8) décrivant ce qu'est Linux.

On vous offre différentes options d'installations, vous choisirez votre préféré en fonction de votre ordinateur. L'option 1 est la plus fiable si vous avez **au moins 60-80 GB** d'espace libre sur votre disque dur et êtes prêt à tenter l'expérience Linux à fond. L'option 2 est pratique si vous êtes sur Windows et préférez y rester. L'option 3 est la plus simple, mais demande beaucoup de ressources à l'ordinateur. 

## Option 1 : Dual Boot (Avancé)

La meilleure option pour garantir le fonctionnement des logiciels est d'installer Linux (ou plutôt Ubuntu), directement sur votre machine. *Dual Boot* signifie que vous aurez 2 systèmes d'exploitation installés en même temps sur votre ordinateur. Cette méthode fonctionne autant sur Windows que MacOS. Notez que vous aurez besoin d'**au moins 60-80 GB** d'espace libre sur votre disque dur et d'une clé USB vide de plus de 8GB.

L'installation de Linux est sécuritaire, mais il est préférable de faire une sauvegarde de vos fichiers au préalable au cas où cela tournerait mal.

Une fois que c'est fait, suivez l'un des guides suivants : 

  - Windows 10/11 : [How To Dual Boot Linux and Windows 11](https://www.tomshardware.com/how-to/dual-boot-linux-and-windows-11)
  - MacOS : [How to Install and Dual Boot Linux on Your Mac](https://www.makeuseof.com/tag/install-linux-macbook-pro/)


## Option 2 : WSL2 (Intermédiaire - Windows 10/11 seulement)

Windows Subsystem for Linux (WSL) est un environnement Linux intégré à Windows, ce qui permet aux deux systèmes d'exploitation de cohabiter et évite de devoir constamment redémarrer pour changer entre Windows et Linux. Étapes à suivre : 

  1. Faire toutes les mises à jour dans Windows Update.
  2. Activer la fonctionnalité WSL : 
    - Ouvrir Panneau de configuration > Programmes > Activer ou désactiver des fonctionnalités Windows
    - Cocher 'Sous-système Windows pour Linux' et 'Virtual Machine Platform'
    - Redémarrer l'ordinateur
  3. Ouvrir le Microsoft Store, chercher 'WSL' et installer 'Windows Subsystem for Linux' et 'Ubuntu 20.04'.
  4. Démarrer le programme Ubuntu 20.04 et choisir un nom d'utilisateur et mot de passe.

En cas d'erreur suite à l'installation de WSL2, veuillez vous référer à la [page suivante](https://learn.microsoft.com/fr-fr/windows/wsl/troubleshooting). 
Des ressources supplémentaires de configuration sont disponibles [ici](https://learn.microsoft.com/en-us/windows/wsl/setup/environment?source=recommendations).


## Option 3 : Machine virtuelle (Débutant)

Une machine virtuelle Ubuntu 20.04 est aussi disponible dans le sharepoint en suivant [ce lien](https://ulavaldti.sharepoint.com/:u:/r/sites/VAUL/Documents%20partages/General/VAUL%20Documents/Logiciel/Machine%20Virtuelle%20ROS/Ubuntu%2020.04.zip?csf=1&web=1&e=EjW0Q5). Pour l'utiliser, vous devez installer VMWare : 
  - Sur Windows -> [VMWare Workstation Player](https://www.vmware.com/ca/products/workstation-player.html)
  - Sur Max -> [VMWare Fusion Player](https://customerconnect.vmware.com/en/evalcenter?p=fusion-player-personal-13)
  > Note : Vous devrez cependant vous [créer un compte](https://customerconnect.vmware.com/account-registration) avant de pouvoir procéder au téléchargement.

Une fois que vous avez téléchargé et décompressé la machine virtuelle et que **VMware** est installé, il suffit de cliquer sur `Open a Virtual Machine` dans **VMware** et de choisir le fichier `Ubuntu_20.04.vmx` qui se trouve dans le dossier `Ubuntu 20.04`. Avant de lancer la machine virtuelle, modifiez le nombre de processeurs et la quantité de mémoire vive que vous souhaitez donner à votre machine virtuelle en cliquant sur `Edit virtual machine settings`. En fonction des ressources disponibles sur votre machine hôte, donnez la moitié du nombre de processeurs et de la mémoire vive de celle-ci.

Au premier démarrage de la machine virtuelle, **VMware** vous demande si vous avez `déplacée (I moved it)` ou `copiée (I copied it)` celle-ci, veuillez choisir l'option `I copied it`.

* Le nom d'utilisateur est `VAUL`
* Le mot de passe est `vaul`

Voilà! Votre machine virtuelle est maintenant prête à être utlisée! 🎉


## Option 4 : Docker 

** TODO **

