[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Experiments

On this page, you will find the following information:

| Table of Contents |
|------|
| [Adding ROS2 to your `.bashrc`](#adding-ros2-to-your-bashrc) |
| [Experiment 1 — Autonomous Delivery with 360-LiDAR (Drone 1)](#experiment-1--autonomous-delivery-with-360-lidar-drone-1) |
| - [What happens](#what-happens) |
| - [How to run](#how-to-run) |
| - [What to observe](#what-to-observe) |
| [Experiment 2 — Depth Camera and Position Control (Drone 2)](#experiment-2--depth-camera-and-position-control-drone-2) |
| - [What happens](#what-happens-1) |
| - [How to run](#how-to-run-1) |
| - [What to observe](#what-to-observe-1) |
| [Experiment 3 — RGB Camera, Object Detection, and Teleoperation (Drone 3)](#experiment-3--rgb-camera-object-detection-and-teleoperation-drone-3) |
| - [What happens](#what-happens-2) |
| - [How to run](#how-to-run-2) |
| - [What to observe](#what-to-observe-2) |
| [Experiment 4 — Ground Vehicle Teleoperation (Car 1)](#experiment-4--ground-vehicle-teleoperation-car-1) |
| - [What happens](#what-happens-3) |
| - [How to run](#how-to-run-3) |
| - [What to observe](#what-to-observe-3) |
| [Running Multiple Experiments Simultaneously](#running-multiple-experiments-simultaneously) |




## Adding ROS2 to your `.bashrc`

In this demonstration, you can perform 4 different experiments in which various drones and cars interact within the same scene. 

First, add ROS2 to your `.bashrc` so that **RViz2** works in any terminal:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

[↑ Back to top](#)




## Experiment 1 — Autonomous Delivery with 360-LiDAR (Drone 1)

**Vehicle:** `drone001Lidar` (medium blue quadcopter)  
**Sensor published:** `PointCloud2` on topic `drone001Lidar_lidar`  
**Control method:** `LoadMission()` — full mission plan sent from ROS2 as JSON

### What happens

Drone 1 receives a complete 8-step mission plan and executes it autonomously:

| Step | Type | Description |
|------|------|-------------|
| 0 | `PickingUpPackage` | Activates gripping arm, attaches package (waits 2 s after) |
| 1 | `Takeoff` | Climbs to y = 10 m at 3 m/s |
| 2 | `Cruise` | Flies through 3 waypoints to (44.2, 30, −10.2) at 3 m/s |
| 3 | `Landing` | Descends to y = 21 m over the delivery point (hovers, waits 5 s) |
| 4 | `DeliveringPackage` | Releases package (waits 1 s before, 2 s after) |
| 5 | `Takeoff` | Climbs back to y = 25 m |
| 6 | `Cruise` | Returns to (−28.3, 25, −32.1) at 5 m/s ← faster without load |
| 7 | `Landing` | Descends to y = 0 at the origin point |

> **Key physical observation:** In steps 1–3 (with package), the drone is heavier — the altitude PID must increase throttle to maintain the climb rate, and attitude changes are slower due to increased inertia. In steps 6–7 (without package), the drone responds faster and flies at 5 m/s instead of 3 m/s. This difference is **emergent** — no controller parameters are changed between the two legs.

### How to run

Open a new terminal, navigate to the project root, and run:

```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage missionPublisher drone001Lidar
```

> **Important:** Run this command **only once** during a session. The mission will start automatically after a 1-second delay for topic discovery.

### What to observe

The `PointCloud2` panel in RViz2 shows the 360-LiDAR point cloud updating in real time as the drone flies through the urban scene. Buildings, trees, and ground vehicles appear as point clusters at their respective distances from the sensor.


[↑ Back to top](#)





## Experiment 2 — Depth Camera and Position Control (Drone 2)

**Vehicle:** `drone002Camera` (large green quadcopter)  
**Sensor published:** `Image (32FC1)` on topic `drone002Camera_depth_camera`  
**Control method:** `SetTarget()` — individual waypoints sent interactively from terminal

### What happens

Drone 2 waits for position targets sent from a ROS2 terminal. Each target is a 5-value command: `X Y Z Orientation Speed`. The drone flies autonomously to each received position using the cascaded PID controller.

### How to run

First, switch the Unity view to Drone 2:
- Click inside the Unity window, then press `C` once to switch to Drone 2's camera.

Open a new terminal and run:

```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage waypointPublisher drone002Camera
```

The terminal will stay open and prompt for input:
```
>> 
```

Enter waypoints as 5 space-separated numbers:
```
>> X Y Z Orientation Speed
```

**Examples:**
```bash
>> 5 10 5 90 3        # Fly to x=5, y=10, z=5 facing 90° at 3 m/s
>> 20 15 -10 0 5      # Fly to x=20, y=15, z=-10 facing 0° at 5 m/s
>> 0 10 0 0 3         # Return toward origin at altitude y=10
```

> **Note on coordinate system:** In Unity, Y is altitude (up), X is longitude (right), Z is latitude (forward). The coordinate origin is the initial spawn point of the scene.

### What to observe

The `Image (32FC1)` panel shows the depth camera stream in real time. Closer objects appear darker (lower depth value), farther objects appear lighter. The image updates at 10 fps.

To display the depth camera in RViz2 (if not already showing):
1. In RViz2, click **Add** → **By topic** → select `/drone002Camera_depth_camera`
2. Set **Image Transport** to `raw`


[↑ Back to top](#)






## Experiment 3 — RGB Camera, Object Detection, and Teleoperation (Drone 3)

**Vehicle:** `drone003Camera` (small brown quadcopter)  
**Sensor published:** `Image (rgb8)` on topic `drone003Camera_camera`  
**Control method:** Keyboard teleoperation via ROS2

### What happens

Drone 3 is controlled in real time via keyboard commands sent through ROS2. A separate YOLOv8 node subscribes to the RGB camera stream and detects trees and ground vehicles in real time with bounding boxes.

### How to run

Switch the Unity view to Drone 3:
- Click inside the Unity window, press `C` or `V` to cycle until Drone 3 appears.

**Terminal 1 — Keyboard teleoperation:**
```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage droneKeyboardControl drone003Camera
```

**Drone keyboard controls:**

| Key | Action |
|-----|--------|
| `T` | Throttle up (climb) |
| `G` | Throttle down (descend) |
| `I` | Pitch forward |
| `K` | Pitch backward |
| `L` | Roll right |
| `J` | Roll left |
| `H` | Yaw right |
| `F` | Yaw left |
| `Q` | Exit / stop publishing |

> **How controls work:** Throttle accumulates with each keypress and returns slowly to zero when released — simulating real RC throttle behavior. Pitch, roll, and yaw use a spring model: they ramp up while the key is held and return to zero quickly when released.

**Terminal 2 — YOLOv8 object detection:**
```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage yolo_detector drone003Camera
```

A window will open showing the RGB camera feed with bounding boxes drawn around detected objects. The model was trained on 470 synthetic images from the UNetyEmuROS scene itself (mAP50 = 0.986).

> **Note:** The YOLO node runs on CPU to avoid GPU/CUDA compatibility issues during the demo.

### What to observe

- The YOLOv8 window shows colored bounding boxes with class labels (`tree`, `car`, etc.) and confidence scores
- Detection runs in real time on the live camera feed at 10 fps
- Fly Drone 3 toward trees and parked vehicles to observe detection accuracy



[↑ Back to top](#)




## Experiment 4 — Ground Vehicle Teleoperation (Car 1)

**Vehicle:** `car001` (medium blue truck)  
**Sensor published:** `NavSatFix` and `Imu` on topics `car001_GPS` and `car001_IMU`  
**Control method:** Keyboard teleoperation via ROS2

### What happens

Car 1 is teleoperated in real time via keyboard commands sent through ROS2. Its GPS and IMU sensors publish continuously regardless of movement.

### How to run

Switch the Unity view to Car 1:
- Click inside the Unity window, press `C` or `V` to cycle until Car 1 appears.

Open a new terminal and run:

```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage carKeyboardControl car001
```

**Car keyboard controls:**

| Key | Action |
|-----|--------|
| `↑` (Up arrow) | Accelerate forward |
| `↓` (Down arrow) | Accelerate backward / reverse |
| `→` (Right arrow) | Steer right |
| `←` (Left arrow) | Steer left |
| `Space` | Brake (sets throttle and steering to zero) |
| `Q` | Exit / stop publishing |

> **How controls work:** Throttle increments by 0.1 per keypress and smoothly interpolates toward zero when no key is held. Steering snaps to ±0.5 and returns to 0 when released. The brake immediately zeroes all commands.

### What to observe

- The car moves realistically through the urban scene, responding to buildings and terrain
- GPS and IMU topics publish continuously — verify with:
```bash
ros2 topic echo /car001_GPS
ros2 topic echo /car001_IMU
```

[↑ Back to top](#)





## Running Multiple Experiments Simultaneously

All four experiments can run at the same time. Each vehicle has its own independent ROS2 topic namespace derived from its `GameObject` name, so there are no conflicts:

```bash
# Terminal 1: Drone 1 mission
ros2 run examplePackage missionPublisher drone001Lidar
```

```bash
# Terminal 2: Drone 2 waypoints
ros2 run examplePackage waypointPublisher drone002Camera
```

```bash
# Terminal 3: Drone 3 teleoperation
ros2 run examplePackage droneKeyboardControl drone003Camera
```

```bash
# Terminal 4: Drone 3 YOLO detection
ros2 run examplePackage yolo_detector drone003Camera
```

```bash
# Terminal 5: Car 1 teleoperation
ros2 run examplePackage carKeyboardControl car001
```
