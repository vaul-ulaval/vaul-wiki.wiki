# Installation du simulateur

## Installation

Pour l'installation, deux options s'offrent à vous: Utiliser une machine virtuelle ou tout installer sur Ubuntu 22.

### Natif Ubuntu 22

Si vous êtes sur Ubuntu 22, vous pouvez directement installer le simulateur. Voici comment:

1. S'assurer d'avoir accès à l'organisation du VAUL
2. Installer [ROS2 humble](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
3. Installer [Gazebo Hamonic](https://gazebosim.org/docs/harmonic/install_ubuntu/)
4. Installer vos clés ssh pour avoir accès au repos privées du VAUL (Voir https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
5. Cloner le repo de [weasel_sim_ws](https://github.com/vaul-ulaval/weasel_sim_ws/tree/master)
```bash
cd ~
git clone git@github.com:vaul-ulaval/weasel_sim_ws.git --recurse-submodules
```
6. Installer les rosdep
```bash
cd ~/weasel_sim_ws
rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```
7. Installer [libpointmatcher](https://github.com/norlab-ulaval/libpointmatcher)
```bash
mkdir -p ~/libs
cd ~/libs
git clone https://github.com/norlab-ulaval/libpointmatcher --recurse-submodules
cd libpointmatcher
git checkout 1.4.3
sudo bash libpointmatcher_dependencies_installer.bash
mkdir build && cd build
cmake ..
make
sudo make install
```
8. Installer [norlab_icp_mapper](https://github.com/norlab-ulaval/norlab_icp_mapper)
```bash
git checkout 2.0.0
mkdir build && cd build
cmake ..
make
sudo make install
```
9. Installer [norlab_controllers](https://github.com/norlab-ulaval/norlab_controllers)
```bash
cd ~/weasel_sim_ws/src/norlab_controllers_ros/norlab_controllers/
pip install -e .
``` 
10. Build le workspace
```bash
cd ~/weasel_sim_ws
./symlink_build.bash
```
11. Setup pour sourcer ROS automatiquement
```bash
echo "source ~/weasel_sim_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
12. Vous êtes prêt à lancer la simulation!

### Machine virtuelle

Si vous êtes sur Windows ou Mac, nous avons une VM avec Ubuntu 22 avec le simulateur déjà installé dessus. Voici comment l'utiliser:

1. S'assurer d'avoir accès à l'organisation du VAUL
2. Télécharger [Virtual Box](https://www.virtualbox.org/)
3. Télécharger l'image de la machine virtuelle 
4. Installer vos clés ssh pour avoir accès au repos privées du VAUL (Voir https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
5. S'assurer que le workspace build bien
```bash
cd ~/weasel_sim_ws/
./symlink_build.bash
```
6. Vous êtes prêt à lancer la simulation!

## Lancer la simulation

```bash
ros2 launch vaul_robot sim2.launch.py
```



