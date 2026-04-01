[Wiki Documentation Home](Home) > [SBRC25 Home](SBRC25-Home) > Download First and Second Scenarios

In this page we will explain how to observe and test the capabilities of UNetyEmu in the first two available scenarios, thanks to a `Built` files that can run independently on both Windows and Linux.

> NOTE: As they are `Built` files (do not need the Unity Editor), it will not be possible to edit the scene settings. However, it will be possible to interact in the scenarios and obtain the simulation results

## For Windows users

1. Download the [First Scenario Built](https://drive.google.com/file/d/1ciC7w5fMT5zVJVwEO26BnHb1CTM-9kNM/view?usp=sharing) file and the [Second Scenario Built](https://drive.google.com/file/d/1h6A50hM-3NWOLjaXGgvBBv9bqLKrJZ0K/view?usp=sharing) file for Windows.
2. Unzip the folders, and double click on the executable file `FirstScenarioWindows\UNetyEmu.exe` or `SecondScenarioWindows\UNetyEmu.exe`, to open the first or second scenario respectively.

## For Linux users

1. Download the [First Scenario Built](https://drive.google.com/file/d/1yl7nYzNG5331p8GiArvxjAKyX3Eu8zoY/view?usp=sharing) file and the [Second Scenario Built](https://drive.google.com/file/d/1pUbwZrQGn2YMi7wy0mTqAygstjedNRUE/view?usp=sharing) file for Linux.
2. Unzip the folders, right click on the executable file `FirstScenarioLinux/FirstScenario.x86_64` or `SecondScenarioLinux/SecondScenario.x86_64`. Then, select `Properties`, and activate the `Executable as Program` option. Or you can also activate the permissions through the console by running: 
```
chmod +x FirstScenario.x86_64
chmod +x SecondScenario.x86_64
```


## Simulation features

### First Scenario

As you can see, this scenario shows a small environment with buildings, trees, and other static objects. A blue DronePad marks the drone's starting position and orientation, while the red DronePads indicate landing targets:

![FirstScenarioBuild](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/FirstScenarioBuild.png)

Click anywhere inside the window. You can use the `arrows` on your keyboard to move the drone's target position (white sphere) to up, down, left rotation, and right rotation. In addition, you can use the `U, J, H, and K` keyboard keys to move the target position forward, backward, left, and right, respectively. 

> Can you find all the red DronePads in the scene? Try to land on them. Remember that the keys on the keyboard change only the position and orientation of the `target` (white sphere), i.e. we do not change the position of the drone directly. The drone uses a `PID controller` to follow the target.

> NOTE: Remember that being an exported file, it is not possible to interact with the Unity Editor, therefore, it will not be possible to observe the detection rays of the lidar sensor neither the camera. However, all the scripts are running internally, so the sensors are operating at runtime in the background.

This scenario aims to understand sensor functionality, PID control, and drone maneuvering by landing on red DronePads. Replacing the keyboard keys, and with a trajectory and speed defined by the drone, think of the research possibilities in this simple scenario, such as obstacle avoidance and path tracking. 

>If you are interested in looking in more detail all the initial settings of this scenario, you can refer to Page Experiments.

### Second Scenario

The second scenario features four blue DronePads, where drones with different sensors, algorithms, and tasks will be instantiated. It showcases UNetyEmu’s capability to simultaneously simulate multiple drones with distinct behaviors. 

The first two drones handle package deliveries by receiving locations for pickup and delivery, a predefined route, and speed/altitude constraints. They follow their assigned paths autonomously without using sensor feedback. The third drone, equipped with a depth camera, follows a predefined path while capturing images every 30 seconds. Finally, using a 360-degree LiDAR sensor, the fourth drone follows a trajectory while performing real-time obstacle avoidance by shifting right when it detects objects in any direction at a distance of less than 10 meters. 

![SecondScenarioBuild](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/SecondScenarioBuild.png)

Once the simulation has started, the first two drones (`DRO001A` and `DRO002B`) will receive, with a delay of 5 seconds, their respective missions to pick up and deliver a package. During the simulation, you can follow the different states during the mission (take-off, move to the target, pick-up, delivery, and return to hub, among others). Also, **UNetyEmu** provides real-time indicators such as `signal strength`, `battery level`, `time`, `speed`, `altitude`, `drone name`, and `mission status`.

> The battery consumption increases with motor usage, causing the drone to lose all motor power when the battery runs out.

Furthermore, the `DRO003C` drone follows a set trajectory while taking pictures of the scene. Finally, the `DRO004D` drone continues to use an obstacle avoidance algorithm;

Remember that, like the first scenario, the second scenario also has a `Menu` with important information on changing the camera to observe each drone.

This scenario enables research on route planning, obstacle avoidance, dynamic object detection, depth image analysis, and battery optimization. 

>If you are interested in looking in more detail all the initial settings of this scenario, you can refer to Page Experiments.
