# Configuration d'un environnement de développement ROS

## Objectif

Les outils utilisés sur les robots, notamment le Robot Operating System (ROS) et le simulateur F1TENTH, sont basés sur le système d'exploitation Linux.
Afin de garantir le fonctionnement de ces outils sur votre machine, nous vous avons préparez un tutoriel vous permettant d'avoir un environnement de développement fonctionnel sans avoir à installer ROS ainsi que le simulateur sur votre machine.


## 1. Configuration de WSL2 (Windows 10/11 seulement)

Cette étape va vous permettre d'utiliser Linux directement à partir de Windows.
En effet, Windows Subsystem for Linux (WSL) est un environnement Linux intégré à Windows, ce qui permet aux deux systèmes d'exploitation de cohabiter et d'éviter de devoir constamment redémarrer pour changer entre les deux.

Voici les étapes à suivre: 

1. Faites toutes les mises à jour dans Windows Update.
1. Activez la fonctionnalité WSL:
	- Ouvrir `Panneau de configuration` > `Programmes` > `Activer ou désactiver des fonctionnalités Windows`
	- Cocher `Sous-système Windows pour Linux` et `Virtual Machine Platform`
	- Redémarrer votre ordinateur
1. Ouvrir le Microsoft Store
	- Chercher `WSL` et installer `Windows Subsystem for Linux`
	- Chercher `Ubuntu` et installer `Ubuntu 20.04`
	- Chercher `Terminal` et installer `Windows Terminal`
1. Démarrer `Ubuntu 20.04` et choisir un nom d'utilisateur et un mot de passe

> :spiral_notepad: **Note**  
> * En cas d'erreur suite à l'installation de WSL2, veuillez vous référer à la [page suivante](https://learn.microsoft.com/fr-fr/windows/wsl/troubleshooting).  
> * Des ressources supplémentaires de configuration sont également disponibles [ici](https://learn.microsoft.com/en-us/windows/wsl/setup/environment?source=recommendations).

## 2. Configuration de l'environnement de développement

Cette étape  va vous permettre d'avoir un environnement de développement complet dans un conteneur *`Docker`* à même *`vscode`*.

### 2.1 Installation de Visual Studio Code (vscode)

La première étape consiste à installer *`vscode`* sur votre machine.
Pour ce faire, suivez le lien suivant et installer la version qui correspond à votre système.

https://code.visualstudio.com/#alt-downloads

### 2.2 Installation de Docker

La deuxième étape consiste à installer *`Docker`* sur votre machine.
Pour ce faire, utilisez le lien correspondant à votre système.

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
  - Suivi par [Linux post-installation steps for Docker Engine](https://docs.docker.com/engine/install/linux-postinstall/) (Faire seulement les deux premières étapes)
- [Install Docker Desktop on Mac](https://docs.docker.com/desktop/install/mac-install/)
- [Install Docker Desktop on Windows](https://docs.docker.com/desktop/install/windows-install/)

> :spiral_notepad: **Note**  
> * Assurez-vous d'avoir les exigences système avant l'installation.


### 2.3 Installation des extensions dans *`vscode`*

À partir de l'onglet *`Extensions`* de *`vscode`*, installez les extensions suivantes:

- *`Docker`*
- *`Dev Containers`*

### 2.4 Création d'un workspace de développement

Vous allez maintenant créer votre propre répertoire, qui servira de workspace, à partir de ce [template](https://github.com/vaul-ulaval/vscode_ros2_workspace/tree/vaul-foxy) et en suivant les instructions à partir de la section [How to use this template](https://github.com/vaul-ulaval/vscode_ros2_workspace/tree/vaul-foxy#how-to-use-this-template):

> :warning: ***Attention!***  
> * Nous vous suggérons également de nommez votre répertoire `f1tenth_dev_ws` et de le rendre `Private`.

<!-- Après avoir cloné votre répertoire et avant de l'ouvrir dans *`vscode`*, changez la branche de celui-ci pour *`foxy`* ou *`foxy-nvidia`* dépendamment si votre machine possède ou non un GPU *`nvidia`*.

> :spiral_notepad: ***Note***  
> Même si votre machine possède un GPU *`nvidia`*, il n'est pas obligatoire d'utiliser la branche *`foxy-nvidia`*.

Vous allez ensuite apporter certaines modifications aux deux fichiers qui se trouvent dans le dossier `.devcontainer`:

`Dockerfile`
```Dockerfile
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update \
	&& apt-get -y install --no-install-recommends \
	bash-completion \
	micro \
	python3-pip \
	python3-numba \
	ros-${ROS_DISTRO}-ackermann-msgs \
	ros-${ROS_DISTRO}-foxglove-* \
	ros-${ROS_DISTRO}-joint-state-publisher \
	ros-${ROS_DISTRO}-rqt-tf-tree \
	ros-${ROS_DISTRO}-tf-transformations \
	ros-${ROS_DISTRO}-twist-mux \
	ros-${ROS_DISTRO}-xacro \
	&& apt-get autoremove -y \
	&& apt-get clean -y \
	&& rm -rf /var/lib/apt/lists/*
ENV DEBIAN_FRONTEND=dialog

# Upgrade python packages
RUN pip3 install -U \
	colcon-common-extensions \
	numpy \
	numba \
	pip \
	rosdep \
	transforms3d

# Add pip completion
RUN pip3 completion --bash >> ~/.bashrc

# Rosdep update
RUN rosdep update --rosdistro ${ROS_DISTRO}

# Set up auto-source of workspace for ros user
ARG WORKSPACE
RUN echo "if [ -f /opt/ros/${ROS_DISTRO}/setup.bash ]; then source /opt/ros/${ROS_DISTRO}/setup.bash; fi" >> ~/.bashrc \
	&& echo "if [ -f /${WORKSPACE}/install/setup.bash ]; then source /${WORKSPACE}/install/setup.bash" >> ~/.bashrc \
	&& echo "if [ -f /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash ]; then source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash" >> ~/.bashrc \
	&& echo "if [ -f /usr/share/colcon_cd/function/colcon_cd.sh ]; then source /usr/share/colcon_cd/function/colcon_cd.sh" >> ~/.bashrc \
	&& echo "export _colcon_cd_root=/${WORKSPACE}" >> ~/.bashrc
```

`devcontainer.json`
```json
{
	"dockerFile": "Dockerfile",
	"build": {
		"args": {
			"WORKSPACE": "${containerWorkspaceFolder}"
		}
	},
	"remoteUser": "ros",
	"runArgs": [
		"--network=host",
		"--cap-add=SYS_PTRACE",
		"--security-opt=seccomp:unconfined",
		"--security-opt=apparmor:unconfined",
		"--volume=/tmp/.X11-unix:/tmp/.X11-unix",
		"--volume=/mnt/wslg:/mnt/wslg"
	],
	"containerEnv": {
		"DISPLAY": "${localEnv:DISPLAY}", // Needed for GUI try ":0" for windows
		"WAYLAND_DISPLAY": "${localEnv:WAYLAND_DISPLAY}",
		"XDG_RUNTIME_DIR": "${localEnv:XDG_RUNTIME_DIR}",
		"PULSE_SERVER": "${localEnv:PULSE_SERVER}",
		"LIBGL_ALWAYS_SOFTWARE": "1" // Needed for software rendering of opengl
	},
	// Set *default* container specific settings.json values on container create.
	"customizations": {
		"vscode": {
			"extensions": [
				"althack.ament-task-provider",
				"DotJoshJohnson.xml",
				"jaehyunshim.vscode-ros2",
				"kevinrose.vsc-python-indent",
				"ms-azuretools.vscode-docker",
				"ms-iot.vscode-ros",
				"ms-python.python",
				"ms-vscode.cmake-tools",
				"ms-vscode.cpptools",
				"redhat.vscode-yaml",
				"robbowen.synthwave-vscode",
				"smilerobotics.urdf",
				"streetsidesoftware.code-spell-checker",
				"twxs.cmake",
				"visualstudioexptteam.vscodeintellicode",
				"yzhang.markdown-all-in-one",
				"zachflower.uncrustify"
			]
		}
	},
	"features": {
		"ghcr.io/devcontainers/features/git:1": {}
	},
	"postCreateCommand": "rosdep install --rosdistro ${ROS_DISTRO} --from-paths src --ignore-src -qy"
}
``` -->

### 2.5 Utilisation du workspace de développement

Voilà! Vous êtes maintenant prêt à développer dans votre nouvel environnement ROS! :tada:

> :spiral_notepad: ***Note***  
> * Si vous avez des problèmes, vous pouvez consulter les sections [FAQ](https://github.com/athackst/vscode_ros2_workspace/tree/foxy#faq) et [Error handling for GPU acceleration](https://github.com/athackst/vscode_ros2_workspace/tree/foxy-nvidia#error-handling-for-gpu-acceleration) pour vous dépanner.

<!-- `devcontainer.json`
```json
{
  "name": "foxy desktop",
  "context": "../",
  "dockerFile": "Dockerfile",
  "remoteUser" : "ros",
  "build": {
	"args": {
	  "WORKSPACE_NAME": "${localWorkspaceFolderBasename}"
	}
  },
  "runArgs": [
	"--privileged",
	"--network=host",
	"--cap-add=SYS_PTRACE",
	"--security-opt",
	"seccomp=unconfined",
  ],
  "workspaceMount": "source=${localWorkspaceFolder},target=/${localWorkspaceFolderBasename},type=bind",
  "workspaceFolder": "/${localWorkspaceFolderBasename}",
  "mounts": [
	"source=${localEnv:HOME}${localEnv:USERPROFILE}/.bash_history,target=/home/vscode/.bash_history,type=bind"
  ],
  "customizations": {
	"vscode": {
	  "extensions": [
		"jaehyunshim.vscode-ros2",
		"kevinrose.vsc-python-indent",
		"ms-azuretools.vscode-docker",
		"ms-iot.vscode-ros",
		"ms-python.python",
		"ms-vscode.cmake-tools",
		"ms-vscode.cpptools",
		"redhat.vscode-yaml",
		"robbowen.synthwave-vscode",
		"smilerobotics.urdf",
		"twxs.cmake",
		"visualstudioexptteam.vscodeintellicode"
	  ]
	}
  }
}
```

`Dockerfile`
```dockerfile
FROM osrf/ros:foxy-desktop

# Add vscode user with same UID and GID as your host system
# (copied from https://code.visualstudio.com/remote/advancedcontainers/add-nonroot-user#_creating-a-nonroot-user)
ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=$USER_UID
RUN groupadd --gid $USER_GID $USERNAME \
	&& useradd -s /bin/bash --uid $USER_UID --gid $USER_GID -m $USERNAME \
	&& apt-get update \
	&& apt-get install -y sudo \
	&& echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
	&& chmod 0440 /etc/sudoers.d/$USERNAME
# Switch from root to user
USER $USERNAME

# Install packages
ENV DEBIAN_FRONTEND=noninteractive
RUN sudo apt-get update \
	&& sudo apt-get -y upgrade \
	&& sudo apt-get --no-install-recommends -y install \
	bash-completion \
	build-essential \
	git \
	micro \
	python3-pip \
	ros-${ROS_DISTRO}-ackermann-msgs \
	ros-${ROS_DISTRO}-foxglove-* \
	ros-${ROS_DISTRO}-joint-state-publisher \
	ros-${ROS_DISTRO}-slam-toolbox \
	ros-${ROS_DISTRO}-tf-transformations \
	ros-${ROS_DISTRO}-twist-mux \
	ros-${ROS_DISTRO}-urdf-test \
	ros-${ROS_DISTRO}-xacro \
	&& sudo apt-get clean -y
ENV DEBIAN_FRONTEND=dialog

# Upgrade pip
RUN pip3 install -U \
	colcon-common-extensions\
	numpy \
	pip \
	rosdep

# Add pip completion
RUN pip3 completion --bash >> ~/.bashrc

# Rosdep update
RUN rosdep update

# ROS workspace name argument
ARG WORKSPACE

# Source the ROS setup file
RUN echo "source /opt/ros/${ROS_DISTRO}/setup.bash" >> ~/.bashrc \
	&& echo "source /${WORKSPACE}/install/setup.bash" >> ~/.bashrc \
	&& echo "source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash" >> ~/.bashrc \
	&& echo "source /usr/share/colcon_cd/function/colcon_cd.sh" >> ~/.bashrc \
	&& echo "export _colcon_cd_root=/${WORKSPACE}" >> ~/.bashrc
``` -->

### Pour en savoir plus...

- https://dev.to/koheikawata/devcontainer-for-ros2-project-31ng
- https://docs.ros.org/en/foxy/How-To-Guides/Setup-ROS-2-with-VSCode-and-Docker-Container.html
- https://www.allisonthackston.com/articles/vscode-docker-ros2
- https://github.com/athackst/vscode_ros2_workspace
- https://github.com/athackst/dockerfiles
- https://code.visualstudio.com/docs/devcontainers/containers
- https://code.visualstudio.com/docs/devcontainers/tutorial
- https://code.visualstudio.com/docs/devcontainers/create-dev-container
- https://containers.dev/implementors/spec/
- https://containers.dev/features
- https://containers.dev/templates