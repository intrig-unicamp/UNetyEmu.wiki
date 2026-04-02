[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Repository Structure

On this page, you will find the following information:

| Table of Contents |
|------|
| [Full UNetyEmuROS Repository structure](#full-unetyemuros-repository-structure) | 
| [Key Directories Explained](#key-directories-explained) | 




## Full UNetyEmuROS Repository structure

```
UNetyEmu-main/
├── UNetyEmuROS/                                           # Unity project root
│   └── Assets/Scripts/                                    # Main folder containing all the scripts in the Unity project
│       ├── CameraView/                                    
│       │   ├── FollowCamera.cs                            # Script for tracking the camera to objects in the scene
│       │   └── UpdateUIText.cs                            # Script to update the values in the User-Interface
│       ├── Classes/                                       
│       │   ├── PID                                        # PID controller definition
│       │   ├── RatePD                                     # PD controller to control the drone's angular rates (pitch and roll)
│       │   ├── SetLogs                                    # Class to save new events to a CSV file
│       │   └── VectorPID                                  # PID controller to control the position and velocity in 3D space
│       ├── Components/                                    # All scripts that can be added to prefab objects
│       │   ├── Car/
│       │   │   ├── Dynamic/
│       │   │   │   └── CarDynamics.cs                     # Wheel forces and steering physics
│       │   │   ├── Inputs/
│       │   │   │   └── MoveCarKeyboard.cs                 # Manual car control from Unity keyboard
│       │   │   └── SaveLogs/
│       │   │       └── SaveCarLogs.cs                     # CSV telemetry logging for cars
│       │   └── Drone/
│       │       ├── Actuator/                              
│       │       │   ├── DronePickUpPackage.cs              # Activate the clamping arm mechanism
│       │       │   └── DronePropellersRotation.cs         # Rotates propellers proportional to motor force
│       │       ├── Controller/                      ← Layer 2 and Layer 3
│       │       │   ├── DroneStabilizationController.cs    # PID/Rate-PD attitude control (Layer 2)
│       │       │   └── DronePositionVelocityController.cs # Cascaded PID + Pure Pursuit (Layer 3)
│       │       ├── Dynamic/                         ← KEY CONTRIBUTION 1 | Layer 1
│       │       │   └── DroneDynamics.cs                   # Per-motor physics via PhysX
│       │       ├── EnergyConsumption/
│       │       │   └── DroneEnergyConsumption.cs          # Actuator disk power model
│       │       ├── Inputs/
│       │       │   ├── DroneControlInputs.cs              # Central command bus (throttle/pitch/roll/yaw)
│       │       │   ├── DroneSetTarget.cs                  # Waypoint data structure
│       │       │   └── MoveDroneKeyboard.cs               # Manual drone control from Unity keyboard
│       │       │   └── MoveDroneKeyboardWithPackage       # Manual drone control from Unity keyboard + extra key for pickup and drop-off
│       │       ├── Interaction/
│       │       │   └── AttachObject.cs                    # FixedJoint payload coupling
│       │       ├── Planning/
│       │       │   ├── DroneMissionPlanner.cs             # Mission finite-state machine
│       │       │   └── DroneWaypointFollower.cs           # Pure Pursuit path tracking
│       │       └── SaveLogs/
│       │           └── SaveDroneLogs.cs                   # CSV telemetry logging for drones
│       ├── MenuInfo/
│       │   └── InfoPanelController.cs                     # In-scene keyboard shortcut panel
│       ├── ROS2/                                    ← KEY CONTRIBUTION 2
│       │   ├── Publishers/
│       │   │   ├── LidarROS.cs                            # 360-LiDAR → PointCloud2
│       │   │   ├── RGBCameraROS.cs                        # RGB camera → Image (rgb8)
│       │   │   ├── DepthCamera.cs                         # Depth camera → Image (32FC1)
│       │   │   ├── IMUROS.cs                              # IMU → sensor_msgs/Imu
│       │   │   ├── GPSROS.cs                              # GPS → sensor_msgs/NavSatFix
│       │   │   └── TestPublisher.cs                       # Connection diagnostic publisher
│       │   └── Subscribers/
│       │       ├── MissionReceiver.cs                     # JSON mission → LoadMission()
│       │       ├── WaypointReceiver.cs                    # Float32MultiArray → SetTarget()
│       │       ├── MoveDroneROS.cs                        # [τ,p,r,y] → DroneControlInputs
│       │       ├── MoveCarROS.cs                          # [throttle,brake,steering] → CarDynamics
│       │       └── TestSubscriber.cs                      # Connection diagnostic subscriber
│       └── SensorsConfig/
│           └── LinearDepthShader.shader                   # Custom shader for linearized depth rendering
│
├── ros2_ws/                                               # ROS2 workspace
│   ├── src/
│   │   ├── ROS-TCP-Endpoint/                              # TCP bridge package (Unity ↔ ROS2)
│   │   └── examplePackage/                                # ROS2 Python nodes
│   │       └── examplePackage/
│   │           ├── applyYolo.py                           # YOLOv8 object detection on RGB camera stream
│   │           ├── cameraReceiver.py                      # Save camera frames to disk (dataset collection)
│   │           ├── carKeyboardControl.py                  # Real-time keyboard teleoperation of car
│   │           ├── droneKeyboardControl.py                # Real-time keyboard teleoperation of drone
│   │           ├── missionPublisher.py                    # Send JSON mission plan to drone
│   │           ├── waypointPublisher.py                   # Send individual waypoints interactively
│   │           └── missions/
│   │               └── mission.json                       # Mission definition for the delivery scenario
│   ├── config/
│   │   └── unity_ros2_visualTest.rviz                     # RViz2 config for testing the sensor visualization
│   └── connect.sh                                         # Sources ROS2 setup and launches ros_tcp_endpoint
│
├── rviz/
│   └── UNetyEmuROS_sensors.rviz                           # RViz2 config with all sensor topics pre-loaded
│
├── launchDemo.sh                                          # Launches the complete demo with the pre-built Unity executable (3 terminals)
├── runROS.sh                                              # Starts the ROS2–Unity TCP bridge only
├── buildWorkspace.sh                                      # Builds the ROS2 workspace with colcon
├── requirements.txt                                       # To install the Python dependencies (ultralytics, readchar, numpy)
└── loadUNetyEmu.py                                        # Downloads and launches the pre-built Unity executable
```

[↑ Back to top](#)





## Key Directories Explained

### `UNetyEmuROS/Assets/Scripts/Components/Drone/Dynamic/`
Contains `DroneDynamics.cs`, the core of the physically-grounded flight simulation. This is the script that applies independent forces per motor to Unity's `Rigidbody` via PhysX. See [System Architecture](SBRC26-System-Architecture) for more details.

### `UNetyEmuROS/Assets/Scripts/ROS2/`
Contains all publisher and subscriber components. Each script is a self-contained `MonoBehaviour` that registers its own ROS2 topic automatically when attached to a vehicle. See [ROS2-Interface](SBRC26-ROS2-Interface) for the full topic reference.

### `ros2_ws/src/examplePackage/`
Contains the Python ROS2 nodes used in the demo experiments. Each node is executable independently with `ros2 run examplePackage <node_name> <vehicle_id>`. See [Experiments](SBRC26-Experiments) for usage.

### `missions/mission.json`
Defines the step sequence for the autonomous delivery mission executed by **drone001** in the demo. See [Experiments](SBRC26-Experiments) for the full mission breakdown.
