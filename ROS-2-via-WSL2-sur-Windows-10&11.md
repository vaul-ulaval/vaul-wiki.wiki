# Installation WSL2 on windows 11 & Simulator of F1Tenth on ROS2 Foxy
## Installation WSL2 on windows 11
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




## [ROS installation](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html)

Follow these steps to install ROS on your WSL2 Ubuntu 20.04 environment:

### Step 1: Set Locale
```bash
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
locale
```

### Step 2: Set Up Repositories
```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```
### Step 3: Install ROS 2 Packages
```bash
sudo apt update
sudo apt upgrade
sudo apt install ros-foxy-desktop python3-argcomplete
sudo apt install ros-dev-tools
```
### Step 4: Environment Setup
```bash
source /opt/ros/foxy/setup.bash
echo "source /opt/ros/foxy/setup.bash" >> ~/.bashrc
```
### Step 5: Test ROS Installation
### Terminal 1, run a C++ talker
```bash
ros2 run demo_nodes_cpp talker
```
### Windows key - Search for : Ubuntu 20.04 - Open another session
```bash
ros2 run demo_nodes_py listener
```
### Alternative via Terminal or Powershell for entrypoint
```bash
wsl -d Ubuntu-20.04
ros2 run demo_nodes_py listener
```
You should see the talker saying that it’s Publishing messages and the listener saying I heard those messages. This verifies both the C++ and Python APIs are working properly. Hooray!

## [Installation of F1TENTH Gym environment](https://github.com/f1tenth/f1tenth_gym)

### Step 1: Install Pip
```bash
sudo apt update
sudo apt install python3-pip
```
### Step 2: Install Gym Dependencies
```bash
git clone https://github.com/f1tenth/f1tenth_gym.git
cd f1tenth_gym
pip install -e .
```

### Step 3: Test Run
```bash
cd examples
python3 waypoint_follow.py
```

## [Installation of F1TENTH Gym ROS](https://github.com/f1tenth/f1tenth_gym_ros)

### Step 1: Create a Workspace
```bash
cd $HOME && mkdir -p sim_ws/src
```
### Step 2: Clone the Repository
```
cd $HOME/sim_ws/src
git clone https://github.com/f1tenth/f1tenth_gym_ros
```
### Step 3: Update Map Path in sim.yaml

```bash
nano $HOME/sim_ws/src/f1tenth_gym_ros/config/sim.yaml
```
Change the map_path parameter to correct location. I try $HOME and it did not work put an absolute path

	'<your_home_dir>/sim_ws/src/f1tenth_gym_ros/maps/levine'

### Step 4: Install Dependencies with rosdep
```bash
source /opt/ros/foxy/setup.bash
sudo apt update
sudo apt install python3-rosdep2
```
rosdep
```bash
rosdep init
rosdep update --include-eol-distros
cd $HOME/sim_ws
rosdep install -i --from-path src --rosdistro foxy -y
```
### Step 5: Build the Workspace
```bash
colcon build --symlink-install
```
### Step 6: Source the Workspace in your terminal and add it to .bashrc
```bash
source install/setup.bash
echo "source $HOME/sim_ws/install/setup.bash" >> ~/.bashrc
```

## Test run
### Step 1: Run the Simulator
```bash
ros2 launch f1tenth_gym_ros gym_bridge_launch.py
```
often bug is a bad path for the map in the sim.yaml

### Step 2: Open Another Terminal and Run Teleop
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```
Check the instruction for driving with the keyboard. Enjoy!

## Good to know 

[Set up VSCODE](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode)

[Set up Git](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-git)

Don't forget to read the other [additional information on WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment?source=recommendations). The link is here for your be able to configure your personnal preference and to learn the basic of linux environment in a windows user POV approch.