[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Experiments

On this page, you will find the following information:

| Table of Contents |
|------|
| [Initialization](#initialization) |
| - [Adding ROS2 to your `.bashrc`](#adding-ros2-to-your-bashrc) |
| - [Use the Pre-built Unity executable or Unity Editor](#use-the-pre-built-unity-executable-or-unity-editor) |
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




## Initialization

In this demonstration, you can perform 4 different experiments in which various drones and cars interact within the same scene. 


### Adding ROS2 to your `.bashrc`

First, add ROS2 to your `.bashrc` so that **RViz2** works in any terminal:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```


### Use the Pre-built Unity executable or Unity Editor

To run the experiments, you need to have the scene open in Unity and communication with ROS2 established. To do this, check the [running options](SBRC26-Basic-Information#running-the-demo) depending on whether you are using the Pre-built Unity executable or Unity Editor.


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
| 2 | `Cruise` | Flies through 3 waypoints to (44.2, 30, −10.2) at 3 m/s (waits 1 s after) |
| 3 | `Landing` | Descends to y = 21 m over the delivery point (waits 5 s) |
| 4 | `DeliveringPackage` | Releases package (waits 1 s before, 2 s after) |
| 5 | `Takeoff` | Climbs back to y = 25 m at (44.2, 25, −10.2) (waits 1 s after) |
| 6 | `Cruise` | Returns through 2 waypoints to (−28.3, 25, −32.1) at 5 m/s |
| 7 | `Landing` | Descends to y = 0 at (−28.3, 0, −32.1) (waits 3 s after) |

> **Key physical observation:** In steps 1–3 (with package), the drone is heavier — the altitude PID must increase throttle to maintain the climb rate, and attitude changes are slower due to increased inertia. In steps 6–7 (without package), the drone responds faster.




### How to run

Open a new terminal. Go to the root folder of our project `UNetyEmu`, and run the following:

```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage missionPublisher drone001Lidar
```

> **Important:** Run this command **only once** during a session. The mission will start automatically.



### What to observe

The `PointCloud2` panel in RViz2 shows the 360-LiDAR point cloud updating in real time as the drone flies through the urban scene. Buildings, trees, and ground vehicles appear as point clusters at their respective distances from the sensor.


[↑ Back to top](#)





## Experiment 2 — Depth Camera and Position Control (Drone 2)

**Vehicle:** `drone002Camera` (large green quadcopter)  
**Sensor published:** `Image (32FC1)` on topic `drone002Camera_depth_camera`  
**Control method:** `SetTarget()` — individual waypoints sent interactively from terminal



### What happens

Drone 2 waits for position targets sent from a ROS2 terminal. The drone flies autonomously to each received position using the cascaded PID controller. Each target is a 5-value command:
```
>> X Y Z Orientation Speed
```


### How to run

First, in the Unity window, switch the [camera view](SBRC26-Basic-Information#in-scene-keyboard-shortcuts-unity) to Drone 2.

Open a new terminal. Go to the root folder of our project `UNetyEmu`, and run the following:

```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage waypointPublisher drone002Camera
```

This terminal will stay open to send new target positions to `drone002`. For example:

```bash
>> 5 10 5 90 3        # Fly to x=5, y=10, z=5 facing 90° at 3 m/s
>> 20 15 -10 0 5      # Fly to x=20, y=15, z=-10 facing 0° at 5 m/s
>> 0 10 0 0 3         # Return toward origin at altitude y=10
```

> **Note on coordinate system:** In Unity, Y is altitude (up), X is longitude (right), Z is latitude (forward). The coordinate origin is the starting position of drone001.




### What to observe

The `Image (32FC1)` panel shows the depth camera stream in real time. Closer objects appear darker (lower depth value), farther objects appear lighter. The image updates at 10 fps.

Refer to the [Minimum Tests](SBRC26-Minimum-Test#adding-the-visualization-of-both-cameras-in-rviz) page to display the depth camera in **RViz2** (if not already showing).

[↑ Back to top](#)






## Experiment 3 — RGB Camera, Object Detection, and Teleoperation (Drone 3)

**Vehicle:** `drone003Camera` (small brown quadcopter)  
**Sensor published:** `Image (rgb8)` on topic `drone003Camera_camera`  
**Control method:** Keyboard teleoperation via ROS2

### What happens

Drone 3 is controlled in real time via keyboard commands sent through ROS2. A separate YOLOv8 node subscribes to the RGB camera stream and detects trees and ground vehicles in real time with bounding boxes.

### How to run

First, in the Unity window, switch the [camera view](SBRC26-Basic-Information#in-scene-keyboard-shortcuts-unity) to Drone 3.

For this experiment, you will need to open two terminals. 

In the first terminal, go to the root folder of our project `UNetyEmu`, and run the following:

```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage droneKeyboardControl drone003Camera
```
This will allow you to enable remote control of `drone003`. Please refer to [Basic Information](SBRC26-Basic-Information#in-scene-keyboard-shortcuts-unity) page to see the Drone keyboard controls.

> **How controls work:** Throttle accumulates with each keypress and returns slowly to zero when released — simulating real RC throttle behavior. Pitch, roll, and yaw use a spring model: they ramp up while the key is held and return to zero quickly when released.



In the second terminal, go to the root folder of our project `UNetyEmu`, and run the following:


```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage yolo_detector drone003Camera
```

A window will open showing the RGB camera feed with bounding boxes drawn around detected objects. The model was trained on 470 synthetic images from the UNetyEmuROS scene itself (mAP50 = 0.986).

> **Note:** The YOLO node runs on CPU to avoid GPU/CUDA compatibility issues during the demo.



### What to observe

- The YOLOv8 window shows colored bounding boxes with class labels (`tree` and `car`) and confidence scores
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

First, in the Unity window, switch the [camera view](SBRC26-Basic-Information#in-scene-keyboard-shortcuts-unity) to Car 1.

Open a new terminal. Go to the root folder of our project `UNetyEmu`, and run the following:

```bash
cd ros2_ws
source install/setup.bash
ros2 run examplePackage carKeyboardControl car001
```

This will allow you to enable remote control of `car001`. Please refer to [Basic Information](SBRC26-Basic-Information#in-scene-keyboard-shortcuts-unity) page to see the Car keyboard controls.

> **How controls work:** Throttle increments by 0.1 per keypress (capped at ±1.0) and smoothly interpolates toward the target using a factor of 5.0. Pressing the opposite direction first resets the target to 0 before incrementing. Steering snaps to ±0.5 and returns to 0 when released, also interpolated at 5.0. A key-held state is auto-released after 0.6 s if no new keypress is detected. The brake immediately zeroes throttle, steering, and both targets, publishing [0, 1, 0].



### What to observe

- The car moves realistically through the urban scene, responding to buildings and terrain
- GPS and IMU topics publish continuously.

To view the output from the GPS sensor, open a new terminal and run:

```bash
ros2 topic echo /car001_GPS
```

To view the output from the IMU sensor, open a new terminal and run:

```bash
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
