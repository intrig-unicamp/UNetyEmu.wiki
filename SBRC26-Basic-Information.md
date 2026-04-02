[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Basic Information


On this page, you will find the following information:

| Table of Contents |
|------|
| [Demo Scenario](#demo-scenario) | 
| [Vehicle Configurations](#vehicle-configurations) | 
| - [Drone 1 — Autonomous delivery with 360-LiDAR](#drone-1--autonomous-delivery-with-360-lidar) |
| - [Drone 2 — Depth camera and position control](#drone-2--depth-camera-and-position-control) |
| - [Drone 3 — RGB camera, object detection, and teleoperation](#drone-3--rgb-camera-object-detection-and-teleoperation) |
| - [Car 1 — Ground vehicle teleoperation](#car-1--ground-vehicle-teleoperation) |
| [Execution Modes](#execution-modes) |
| [Hardware Requirements](#hardware-requirements) |
| [Operating System](#operating-system) |
| [Running the Demo](#running-the-demo) |
| - [Execute everything using the`./launchDemo` bash file](#execute-everything-using-thelaunchdemo-bash-file) |
| - [Execute stages separately](#execute-stages-separately) |
| [In-Scene Keyboard Shortcuts (Unity)](#in-scene-keyboard-shortcuts-unity) |
| - [Change Camera View](#change-camera-view) |
| - [Camera Navigation in City View Mode](#camera-navigation-in-city-view-mode) |
| - [Drone Movement using Keyboard](#drone-movement-using-keyboard) |
| - [Car Movement using Keyboard](#car-movement-using-keyboard) |




## Demo Scenario

To validate both contributions from UNetyEmuROS, we designed an urban delivery scenario that simultaneously tests the flight dynamics engine and the ROS2 sensor integration. The scene represents a simple urban environment with roads, buildings, and trees, in which **4 ground vehicles and 3 drones** of different types operate simultaneously within the same Unity scene. 

The first ground vehicle is teleoperated from ROS2 using keyboard inputs. The other three ground vehicles are parked and remain stationary, using their dynamic components to interact with the scene (they respond physically to collisions).

[↑ Back to top](#)





## Vehicle Configurations

| Vehicle | Size | Sensor (Unity → ROS2) | Control (ROS2 → Unity) | ROS2 Topic |
|---------|------|----------------------|------------------------|------------|
| **Drone 1** | Medium | 360-LiDAR | `LoadMission()` | `PointCloud2` |
| **Drone 2** | Large | Depth Camera | `SetTarget()` | `Image (32FC1)` |
| **Drone 3** | Small | RGB Camera | Keyboard teleop | `Image (rgb8)` |
| **Car 1** | Medium | GPS + IMU | Keyboard teleop | `NavSatFix, Imu` |

### Drone 1 — Autonomous delivery with 360-LiDAR
A medium-sized blue quadcopter that receives a complete mission plan via `LoadMission()` from a ROS2 node. The mission consists of: picking up a package, taking off, cruising through waypoints, landing at the delivery point, delivering the package, flying back, and landing at the origin. Payload pickup is the key physical demonstration: when the drone picks up the package, the increase in total mass reduces vertical acceleration, and the altitude PID compensates by increasing the throttle as an emergent behavior of the physical motor. Simultaneously, the LiDAR sensor publishes a `PointCloud2` stream visualized live in RViz2.

### Drone 2 — Depth camera and position control
A large, heavier green quadcopter that receives individual position targets via `SetTarget()` from a ROS2 terminal. Its greater mass results in a noticeably slower attitude response compared to the other drones, perceived as a more gradual turn between targets. Its depth camera streams `32FC1` frames in real time to RViz2.

### Drone 3 — RGB camera, object detection, and teleoperation
A small, lightweight brown quadcopter without a package-carrying mechanism, controlled through ROS2 using keyboard teleoperation. Its low mass gives it the highest acceleration response of the three drones. The RGB camera stream is processed by a YOLOv8 node trained on a custom dataset of 470 simulated images of trees and ground vehicles (mAP50 = 0.986 over 100 training epochs). Detection results are visualized in real-time.

### Car 1 — Ground vehicle teleoperation
A medium-sized blue truck equipped with GPS and IMU sensors publishing `sensor_msgs/NavSatFix` and `sensor_msgs/Imu` to ROS2. It is teleoperated in real-time via keyboard commands, demonstrating that the same sensor and control pipeline available for drones also applies to ground vehicles.


[↑ Back to top](#)






## Execution Modes

| Mode | Description | Unity Editor required? |
|------|-------------|----------------------|
| **Quick demo** | Uses a pre-built Linux executable downloaded automatically on first run | No |
| **Full project** | Opens the Unity project for editing and recompiling | Yes — Unity 2022.3.62f2 |


[↑ Back to top](#)





## Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | 4 cores | 8 cores |
| RAM | 8 GB | 16 GB |
| GPU | Integrated | Dedicated (NVIDIA or AMD) |
| Disk | 5 GB free | 10 GB free |

> A dedicated GPU is recommended for smooth rendering of the Unity scene with multiple active vehicles and sensors running concurrently.


[↑ Back to top](#)





## Operating System

- **Ubuntu 22.04 LTS (Linux x86_64)**
- `gnome-terminal` must be available, as `launchDemo.sh` uses it to open separate terminal windows.

```bash
sudo apt update
sudo apt install gnome-terminal
```

[↑ Back to top](#)






## Running the Demo

### Execute everything using the`./launchDemo` bash file

To run the quick demo using the Pre-built Unity executable, make sure you're in the project root directory `UNetyEmu`, and execute the following: 

```bash
./launchDemo.sh
```

This bash script will build the ROS 2 workspace and open 3 terminals:

- **Terminal 1** — Download and launch the Unity executable
- **Terminal 2** — Run ROS-Unity bridge
- **Terminal 3** — Launch RViz

In summary, the connection between ROS and Unity has been established, and you will see both the Unity scene window and the RViz window, where you can view the sensor output.

Check out the [Minimum Test](SBRC26-Minimum-Test) page to understand what you're seeing, or skip ahead to the [Experiments](SBRC26-Experiments) to run the four interactive experiments.



### Execute stages separately

To run the demo step by step, whether using the **Pre-built Unity executable** or the **Unity Editor**, do the following:

1. Open a new terminal, go to the project root directory `UNetyEmu`, and build the ROS2 workspace:

```bash
./buildWorkspace.sh
```

2. Open a new terminal and start ROS-TCP-Endpoint:

```bash
fuser -k $TCP_PORT/tcp || true
source /opt/ros/humble/setup.bash
source $PWD/$ROS_WS/install/setup.bash
cd $PWD
./runROS.sh;
```

3a. If you want to use the **Pre-built Unity executable** file, run the following:

```bash
python3 loadUNetyEmu.py;
```
On the first run, the build is downloaded from the [GitHub Release](https://github.com/intrig-unicamp/UNetyEmu/releases/tag/sbrc26-release) and extracted to `built_up_UNetyEmuROS/`. After that, delete the downloaded file and open the executable from the extracted folder.

> You can modify the Unity project and create your own executable from within the **Unity Editor** by going to `File / Build Settings` and clicking the `Build` button. If you don't change the name, the executable will overwrite the existing one, and you can use this same `loadUNetyEmu.py` script to open the new executable.

3b. If you want to use the **Unity Editor**, open the scene in the [Unity project](SBRC26-Installation#step-8--open-the-unity-project) and start the simulation by pressing the **Play** button.

4. Finally, Start RViz2:

```bash
source /opt/ros/humble/setup.bash
source $PWD/$ROS_WS/install/setup.bash
cd $PWD/$ROS_WS
source install/setup.bash;
rviz2 -d ../$RVIZ_CONFIG;
```

Check out the [Minimum Test](SBRC26-Minimum-Test) page to understand what you're seeing, or skip ahead to the [Experiments](SBRC26-Experiments) to run the four interactive experiments.

[↑ Back to top](#)







## In-Scene Keyboard Shortcuts (Unity)

Once the Unity scene is running, press the **menu button** in the bottom-right corner of the Unity window to display available shortcuts. Key shortcuts include:

### Change Camera View
| Key | Action |
|-----|--------|
| `C` | Cycle camera to the next player/vehicle |
| `V` | Cycle camera to the previous player/vehicle |
| `N` | City View Mode |
| `M` | Player View Mode |

### Camera Navigation in City View Mode
| Key | Action |
|-----|--------|
| `W` `A` `S` `D` | Navigate (move camera) |
| `R` | Mouse rotation |
| `Q` | Move Up |
| `E` | Move Down |
| `SHIFT` | Sprint (faster movement) |

### Drone Movement using Keyboard
| Key | Action |
|-----|--------|
| `T` | Throttle Up |
| `G` | Throttle Down |
| `F` | Yaw Left |
| `H` | Yaw Right |
| `I` | Pitch Forward |
| `K` | Pitch Backward |
| `J` | Roll Left |
| `L` | Roll Right |

### Car Movement using Keyboard
| Key | Action |
|-----|--------|
| `▲` (Up Arrow) | Drive Forward |
| `▼` (Down Arrow) | Drive Backward |
| `◄` (Left Arrow) | Steer Left |
| `►` (Right Arrow) | Steer Right |
| `SPACE` | Brake |

> Use `C` or `V` to switch the view to a specific drone or car before running the corresponding ROS2 [Experiment](SBRC26-Experiments).

[↑ Back to top](#)


