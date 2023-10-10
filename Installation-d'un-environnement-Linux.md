## Contexte 

Les outils utilisés sur les robots, notamment le Robot Operating System (ROS) et le simulateur F1TENTH, sont basés sur le système d'exploitation Linux. Afin de garantir le fonctionnement de ces outils sur votre machine, veuillez suivre les instructions suivantes afin d'installer Linux sur votre ordinateur. Pour une brève introduction, voici une [courte vidéo](https://youtu.be/zA3vmx0GaO8) décrivant ce qu'est Linux.

On vous offre différentes options d'installations, vous choisirez votre préféré en fonction de votre ordinateur. L'option 1 est la plus fiable si vous avez **au moins 60-80 GB** d'espace libre sur votre disque dur et êtes prêt à tenter l'expérience Linux à fond. L'option 2 est la plus simple si vous êtes sur Windows et préférez y rester. 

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
    - Cocher 'Sous-système Windows pour Linux'
    - Redémarrer l'ordinateur
  3. Ouvrir le Microsoft Store, chercher 'WSL' et installer 'Windows Subsystem for Linux' et 'Ubuntu 20.04'.
  4. Démarrer le programme Ubuntu 20.04

### [additional information on WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment?source=recommendations)
## 1. Overview
Windows Subsystem for Linux (WSL) allows you to install a complete Ubuntu terminal environment in minutes on your Windows machine, allowing you to develop cross-platform applications without leaving windows.

## Prerequisites - WARNING - If you don't do this hell will fall on you, trust me, Do it!

1. Ensure you have at least 1GB of free space for WSL and Ubuntu distribution.
2. Update your Windows system and restart your computer.

### Step 1: Enable WSL (WINDOWS 10 Only)

1. Open the Start menu and search for "Turn Windows features on or off."
2. Scroll down to "Virtual Machine Platform" and check the box.
2. Scroll down to "Windows Subsystem for Linux" and check the box.
3. Click "OK" and restart your computer.
### Alternative way
```
	- Go in | Control Panel | Programs | Turn Windows feature on or off.
	- Click "OK" and restart your computer.
```

### Step 2: Install WSL2

1. Open the Microsoft Store.
2. Search for "Windows Subsystem for Linux."
3. Install it.

### Step 3: Install Ubuntu distribution

1. In the Microsoft Store, search for "Ubuntu 20.04.6 LTS."
2. Install it.

## Configuration

### Step 1: Configure Ubuntu

1. Open the Ubuntu app and wait for the initial setup to complete.
2. Create a username and password (this does not need to match your Windows user credentials).

### Step 2: Update Ubuntu

1. Run the following commands to update your system:

```bash
sudo apt update
sudo apt full-upgrade
```

## Good to know 

[Set up VSCODE](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode)

[Set up Git](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-git)

Don't forget to read the other [additional information on WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment?source=recommendations). The link is here for your be able to configure your personnal preference and to learn the basic of linux environment in a windows user POV approch.