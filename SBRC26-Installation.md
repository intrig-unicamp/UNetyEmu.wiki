[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Installation

On this page, you will find the following information:

| Table of Contents |
|------|
| [Quick Demo Installation (no Unity Editor required)](#quick-demo-installation-no-unity-editor-required) | 
| - [Step 1 — Install ROS2 Humble](#step-1--install-ros2-humble) | 
| - [Step 2 — Install gnome-terminal, xterm, and pip](#step-2--install-gnome-terminal-xterm-and-pip) | 
| - [Step 3 — Install Python libraries](#step-3--install-python-libraries) | 
| - [Step 4 — Clone the repository](#step-4--clone-the-repository) | 
| [Full Project Installation (with Unity Editor)](#full-project-installation-with-unity-editor) | 
| - [Step 5 — Install Unity Hub](#step-5--install-unity-hub) | 
| - [Step 6 — Creating a new user and activating the license](#step-6--creating-a-new-user-and-activating-the-license) | 
| - [Step 7 — Install Unity Editor 2022.3.62f2](#step-7--install-unity-editor-2022362f2) | 
| - [Step 8 — Open the Unity project](#step-8--open-the-unity-project) | 

## Quick Demo Installation (no Unity Editor required)

Follow these steps to run the demo using the pre-built Unity executable. *No Unity installation is needed*.

### Step 1 — Install ROS2 Humble

If ROS2 Humble is not yet installed, follow the [Official ROS2 Installation Guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) or use the commands below.

1. Set locale:

```bash
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```

2. Setup Sources — Enable the Ubuntu Universe repository:

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

3. Setup Sources — Install the ros2-apt-source:

```bash
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F'"' '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

4. Install ROS2 packages — Update apt repository:

```bash
sudo apt update
sudo apt upgrade
```

5. Install ROS2 packages — Desktop Install (this includes RViz2):

```bash
sudo apt install ros-humble-desktop
```

6. Install ROS2 packages — ROS-Base Install:

```bash
sudo apt install ros-humble-ros-base
```

7. Install ROS2 packages — Development tools:

```bash
sudo apt install ros-dev-tools
```

8. Environment setup:

```bash
source /opt/ros/humble/setup.bash
```

9. Add ROS2 to your shell permanently:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

[↑ Back to top](#)



### Step 2 — Install gnome-terminal, xterm, and pip

`./launchDemo.sh` uses `gnome-terminal` to open separate terminal windows for Unity, the ROS2 bridge, and RViz2. Then, install these packages with the following command (`xterm` is just the fallback if gnome-terminal fails, recommended for VMs):

```bash
sudo apt update
sudo apt install gnome-terminal xterm python3-pip
```

[↑ Back to top](#)




### Step 3 — Install Python libraries

This will install all dependencies with their required versions.

- Simulator core:

```bash
pip install numpy==1.26.4
pip install opencv-python==4.8.1.78 --no-deps
pip install readchar
```

- For the demo with object detection using YOLO:

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install ultralytics==8.4.36 --no-deps
pip install polars ultralytics-thop
```


> **Note:** `ultralytics` is installed with `--no-deps` to avoid version conflicts with `numpy` and `opencv`. `torch` and its companions are installed separately for the same reason. In addition, if you see a warning that the install path is not in `PATH`:
> ```bash
> echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
> source ~/.bashrc
> ```



### Step 4 — Clone the repository

```bash
git clone https://github.com/intrig-unicamp/UNetyEmu.git
cd UNetyEmu
```

Alternatively, download the [zipped project](https://github.com/intrig-unicamp/UNetyEmu/archive/refs/heads/main.zip) and navigate to the project's root folder `UNetyEmu-main/`.



The installation is now complete for the quick demo. Proceed to [Minimum Test](SBRC26-Minimum-Test) to run `launchDemo.sh`.

[↑ Back to top](#)


---

## Full Project Installation (with Unity Editor)

Follow the steps above, then complete the additional steps below to open and modify the Unity project.

### Step 5 — Install Unity Hub

Follow the [Official Unity Hub Installation Guide for Linux](https://docs.unity.com/en-us/hub/install-hub-linux) or use the commands below.

1. Install dependencies:

```bash
sudo apt update
sudo apt install curl
```

2. Add the public signing key:

```bash
sudo install -d /etc/apt/keyrings
curl -fsSL https://hub.unity3d.com/linux/keys/public | sudo gpg --dearmor -o /etc/apt/keyrings/unityhub.gpg
```

3. Add the Unity Hub repository:

```bash
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/unityhub.gpg] https://hub.unity3d.com/linux/repos/deb stable main" | sudo tee /etc/apt/sources.list.d/unityhub.list
```

4. Install Unity Hub:

```bash
sudo apt update
sudo apt install unityhub
```

5. Launch Unity Hub:

```bash
unityhub
```
or launch from Applications menu.

[↑ Back to top](#)



### Step 6 — Creating a new user and activating the license

Unity Hub requires a **Unity account** to install and run the editor. You can create a free Unity Personal license during the first login. If you already have an account, **Sign in** and proceed to Step 7.

1. Click the **Create account** button in the **Unity Hub** welcome screen and continue with the account creation process. If you encounter any issues, you can refer to the [Unity documentation](https://docs.unity.com/en-us/cloud/accounts/create-account). After that, go back to **Unity Hub** and **Sign in** with your account;

2. If this is your first time in `Unity Hub`, you will probably see a recommendation to install the latest version of Unity that we don't need it, therefore, simply select `Skip installation`;

3. Go to **Licenses** section and make sure you have [activated your license](https://support.unity.com/hc/en-us/articles/211438683-How-do-I-activate-my-license) to be able to install the correct version of the **Unity Editor** that **UNetyEmuROS** simulator requires.

[↑ Back to top](#)



### Step 7 — Install Unity Editor 2022.3.62f2

> **Important:** Use exactly version **2022.3.62f2**. Other versions may be incompatible with the project packages.

1. In Unity Hub, go to **Installs** → **Install Editor** → **Archive** tab.

2. In the section that says *Visit our download archive*, open the **download archive** link.

3. A window should have opened in your default browser at: https://unity.com/releases/editor/archive. Navigate to the year **2022** and look for version **2022.3.62f2**. Click the **Install** button, and you will be redirected to Unity Hub.

4. You only need to add the **Linux Build Support** module to be able to download the project's executable files.

5. Start the installation and wait for it to finish (it may take a few minutes).

[↑ Back to top](#)




### Step 8 — Open the Unity project

1. In Unity Hub, go to **Projects** → **Add** → **Add project from disk**.

2. Navigate to `UNetyEmu/UNetyEmuROS/` and select that folder.

3. Unity will import all packages automatically on first open (this may take a few minutes)

> If this is the first time you open a `Unity` project, you will notice that `Unity Editor` contains important toolbars and windows. On the left side is the `Hierarchy`, in the center are the `Scene` and `Game` windows, while on the right side is the `Inspector`. Also, at the bottom left are the `Project` folders, and to the right is the `Console` where messages will be displayed.

4. In the `Project` window, find the `Assets / Scenes` folder and open scene **SmallCity1** by double-clicking.

> **Note:** The ROS-TCP-Connector package is already included in the Unity project's `Packages/` folder. No separate installation is needed.
> In the top bar, you will find the `Robotics / ROS Settings` tab. Here, you can see the preconfigured protocol as **ROS2**, as well as the local **IP address** and the **port** used for communication.

[↑ Back to top](#)

The full installation is now complete. Proceed to [Experiments](SBRC26-Experiments) to run the four interactive experiments.
