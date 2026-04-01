[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Installation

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





### Step 2 — Install gnome-terminal and pip

`./launchDemo.sh` uses `gnome-terminal` to open separate windows for Unity, the ROS2 bridge, and RViz2. Then, install these packages with the following command:

```bash
sudo apt update
sudo apt install gnome-terminal python3-pip
```






### Step 3 — Clone the repository

```bash
git clone https://github.com/intrig-unicamp/UNetyEmu.git
cd UNetyEmu
```

Alternatively, download the [zipped project](https://github.com/intrig-unicamp/UNetyEmu/archive/refs/heads/main.zip) and navigate to the project's root folder `UNetyEmu-main/`.






### Step 4 — Install Python libraries

```bash
pip install -r requirements.txt
```

This installs: `ultralytics` (YOLOv8), `numpy`, and `readchar`.

> **Note:** If you see a warning that the install path is not in `PATH`:
> ```bash
> echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
> source ~/.bashrc
> ```

The installation is now complete for the quick demo. Proceed to [Minimum Test](SBRC26-Minimum-Test) to run `launchDemo.sh`.

---

## Full Project Installation (with Unity Editor)

Follow the steps above, then complete the additional steps below to open and modify the Unity project.

---

### Step 5 — Install Unity Hub

Download and install [Unity Hub](https://docs.unity.com/en-us/hub/install-hub-linux) for Linux:

```bash
# Add Unity package repository
wget -qO - https://hub.unity3d.com/linux/keys/unity.asc \
    | gpg --dearmor | sudo tee /usr/share/keyrings/Unity_Technologies_ApS.gpg > /dev/null
sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/Unity_Technologies_ApS.gpg] \
    https://hub.unity3d.com/linux/repos/deb stable main" \
    > /etc/apt/sources.list.d/unityhub.list'
sudo apt update
sudo apt install unityhub
```

Launch Unity Hub:
```bash
unityhub
```

---

### Step 6 — Install Unity Editor 2022.3.62f2

> **Important:** Use exactly version **2022.3.62f2**. Other versions may be incompatible with the project packages.

1. Open Unity Hub → **Installs** → **Install Editor**
2. Search for version `2022.3.62f2` (use the archive tab if not listed)
3. Install with the **Linux Build Support** module

Alternatively, install from the command line:
```bash
unityhub --headless install --version 2022.3.62f2 --changeset <changeset_id>
```

---

### Step 7 — Open the Unity project

1. Open Unity Hub → **Projects** → **Open**
2. Navigate to `UNetyEmu/UNetyEmuROS/` and select that folder
3. Unity will import all packages automatically on first open (this may take several minutes)

> **Note:** The ROS-TCP-Connector package is already included in the Unity project's `Packages/` folder. No separate installation is needed.

---

### Step 8 — Configure the ROS2 connection in Unity

Once the project is open in Unity Editor:

1. In the **Hierarchy**, find the `ROSConnectionPrefab` GameObject (or create one if missing)
2. In the **Inspector**, set:
   - **ROS IP Address:** `127.0.0.1` (localhost, or the IP of your ROS2 machine)
   - **ROS Port:** `10000` (default for ROS-TCP-Endpoint)
3. Press **Play** in Unity Editor to start the simulation

> The ROS-TCP-Endpoint must be running on the ROS2 side before pressing Play. See [Minimum Test](SBRC26-Minimum-Test) for the correct startup order.

---

## Startup Order (important)

Always start the components in this order to avoid connection errors:

```
1. Start ROS-TCP-Endpoint   →   ./runROS.sh  (or connect.sh inside ros2_ws)
2. Start Unity simulation   →   Press Play in Unity Editor, or run the pre-built executable
3. Start RViz2              →   rviz2 -d rviz/UNetyEmuROS_sensors.rviz
4. Run ROS2 experiment nodes →  ros2 run examplePackage <node> <vehicle_id>
```

If using `launchDemo.sh`, steps 1–3 are handled automatically.
