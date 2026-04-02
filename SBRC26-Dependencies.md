[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Dependencies

On this page, you will find the following information:

| Table of Contents |
|------|
| [Required — Quick Demo (pre-built Unity executable)](#required--quick-demo-pre-built-unity-executable) | 
Internal ROS2 Packages (included in the workspace)
Optional — Unity Editor (to modify the scene settings)




## Required — Quick Demo (pre-built Unity executable)

| Dependency | Version | Purpose |
|------------|---------|---------|
| Ubuntu | 22.04 LTS | Operating system |
| ROS2 | Humble | Robot middleware and topic system |
| RViz2 | Included with ROS2 Desktop | Sensor data visualization |
| Python | 3.10+ | ROS2 node scripts |
| gnome-terminal | Any | Used by `./launchDemo.sh` to open separate windows |
| pip | 22.0.0+ | Python package manager |

### Python packages

| Package | Purpose |
|---------|---------|
| ultralytics | YOLOv8 model inference for object detection (`applyYolo.py`) |
| numpy | Array operations for image and point cloud processing |
| readchar | Single-keypress capture for real-time keyboard teleoperation |

These dependencies are sufficient to run the full demo without opening the Unity Editor.

To install all of this correctly, refer to the [Installation](SBRC26-Installation) page.

[↑ Back to top](#)





## Internal ROS2 Packages (included in the workspace)

These packages are already included in the `ros2_ws/src/` workspace and do not require separate installation.

| Package | Description |
|---------|-------------|
| ROS-TCP-Endpoint | TCP bridge node that connects Unity to ROS2 |
| examplePackage | All Python ROS2 nodes: keyboard control, mission publisher, waypoint publisher, camera receiver, and YOLOv8 detection |

[↑ Back to top](#)





## Optional — Unity Editor (to modify the scene settings)

| Dependency | Version | Notes |
|------------|---------|-------|
| Unity Hub | Latest | Required to manage Unity Editor installations |
| Unity Editor | **2022.3.62f2** | Must be this exact version for compatibility |
| ROS-TCP-Connector | Included in Unity packages | Unity-side TCP bridge package (already in the project) |

See the [Installation](SBRC26-Installation#step-5--install-unity-hub) page for step-by-step instructions on installing Unity Hub and Unity Editor.

Also, refer to the [System Architecture](SBRC26-System-Architecture) page for a better understanding of how the simulator works and how to configure the scene

[↑ Back to top](#)






## ROS2 Humble Installation

If ROS2 Humble is not yet installed on your system, follow the official guide or use the step-by-step instructions in [Installation](SBRC26-Installation).

A quick reference:
```bash
# Add ROS2 apt repository
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
    -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) \
    signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
    http://packages.ros.org/ros2/ubuntu \
    $(. /etc/os-release && echo $UBUNTU_CODENAME) main" \
    | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Install ROS2 Desktop (includes RViz2)
sudo apt update
sudo apt install ros-humble-desktop python3-colcon-common-extensions
```

After installation, add ROS2 to your shell:
```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
