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

## Good to know 

[Set up VSCODE](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode)

[Set up Git](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-git)

Don't forget to read the other [additional information on WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment?source=recommendations). The link is here for your be able to configure your personnal preference and to learn the basic of linux environment in a windows user POV approch.