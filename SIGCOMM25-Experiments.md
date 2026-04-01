[Wiki Documentation Home](Home) > [SIGCOMM25 Home](SIGCOMM25-Home) > Experiments

**UNetyEmu** offers a versatile platform for assessing drone behavior, physics interactions, and network performance. To highlight different features of our tool, we present three scenarios with and without network emulation. The first scenario focuses on basic maneuvering and sensor functionality, the second extends to multi-drone simulation for tasks such as package delivery and obstacle avoidance, and the third scenario integrates network emulation on a drone package delivery. 

## First Scenario Demo (Continued from Page [g. Minimum Tests](https://github.com/intrig-unicamp/UNetyEmu/wiki/g.-Minimum-test))

### Drones Configuration JSON File

Below is the initial configuration JSON file for the first scenario, which can be found at `UNetyEmu\Assets\Resources\FirstScenario.json`. 

First, there is a reference to a prefabricated 3D object named `prefabDrone1CameraLidar`, which will be instantiated. Then, there is only one group of drones (group `A`), which contains essential features to perform its movement during the scene (`unladenWeight`, `maxThrust`, etc.). In addition, it uses a `target object` (white sphere in the scene), a script dedicated to its dynamics of movement (`DroneDynamics`), and another one that provides the functionalities to use the keyboard keys (`MoveDroneFromKeyboard`). In addition to other Scripts for `animations`, the characteristics of the `LiDAR` and `Depth Camera` sensors are also detailed:

```
{
    "players": [
    {
        "prefabName": "prefabDrone1CameraLidar",
        "group": "A",
        "type": "Drone",
        "playerFeatures": {
            "unladenWeight": 14,
            "maxThrust": 294,
            "maxSpeedManufacturer": 30,
            "maximumTiltAngle": 15,
            "propellerMaxRPM": 7000
        },
        "addTargetGameObject": true,
        "dynamicScripts":[
            "DroneDynamics",
            "MoveDroneFromKeyboard"
        ],
        "algorithmScripts":[
            "DronePIDControlled"
        ],
        "otherInternalScripts":[
            "Drone1Animation"
        ],
        "lidarFeatures":{
            "scriptName": "LidarSensor",
            "lidarRange": 50.0,
            "numRaysHorizontal": 360,
            "numRaysVertical": 1,
            "verticalFOV": 5.0,
            "pointsPerSecond": 10000
        },
        "depthCameraFeatures":{
            "scriptName": "DepthCamera",
            "nearClipPlane": 0.3,
            "farClipPlane": 60,
            "fieldOfView": 60,
            "pixelWidth": 256,
            "pixelHeight": 256
        }
    }
    ]
}
```

> All the scripts/algorithms mentioned in this and other scenarios are in subfolders within `Assets -> Scripts`

> The prefabricated models are available in `Assets -> Resources -> Prefabs`. In addition, all 3D objects belonging to the scene can be found in `Assets -> Models`



### Scene Configuration in Unity

In order to identify the scene configurations in Unity, we must pay attention to the `Hierarchy` and `Inspector` windows. In the `Hierarchy`, we can find all the created objects (GameObjects in Unity) that are part of the scene. Each of them fulfills a specific function within the simulation:
- `UISettings`, for instance, is the object assigned to display the Menu at the bottom right corner; 
- Other objects such as `Main Camera`, `CityViewObject`, `CityLight` and `Ground`, are objects destined to display the 3D objects in the `Game` window;
- Also, the `City` object contains all the 3D objects in the scene, except the drones, which will be instantiated with the characteristics defined in the JSON file.

There is also the `ObjectsSetup`, which is one of the main objects of **UNetyEmu**. This object has attached to it the script named `Object Setup Script` available at `UNetyEmu\Assets\Scripts\GeneralSettings\ObjectSetupScript.cs`, which is responsible for identifying and loading all the features from the configuration JSON file as well as instantiating the drones in the scene. The following Figure identifies the key variables that are used to configure the scene:

- JSON Setup File Name / `JSON File`: This variable must contain the name of the `JSON` configuration file belonging to this scene.
- Objects to add Box or Mesh Collider / `Parent Object Name To Add Collider`: This is a list of parent objects containing individual 3D objects that need a `Collision` Component to be detected by others.
- Objects to add Box or Mesh Collider / `True For Box Collider False For Mesh Collider`: It is a list of `bool` variables that relates one by one to the previous list. That is, the first value of this list identifies if the first group of objects mentioned in the last list needs a `Box Collider` or if it needs a `Mesh Collider`. Likewise, the second value of this list aggregates the collisions for the second group of objects mentioned in the previous list.
- Object General Features / `Player Group Names`: This variable is very important as it must match the `group` name that was set in the JSON file. In the following scenarios, this variable helps to separate the characteristics of the different groups mentioned in the `JSON` file.
- Object General Features / `Number Of Players Per Group`: This variable stores the `number` of drones that will be instantiated according to their group characteristics. In the following scenarios, you will notice that more than one drone can be in the scene.
- Object General Features / `Parent Object Name To Instantiate Players Per Group`: This is the name of the `parent` object where all DronePads for instantiating drones are located. In the following scenarios, you can identify more than one DronePad to instantiate several drones in the same scene.

![hierarchyInspector1](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/hierarchyInspector1.png)

> All public variables of a Script can be observed and edited from the Unity `Inspector`, before and during simulation time.

> You can identify what happens if you do not add the collision components to a city object. Surely, the drone will be able to pass through them, which would not be ideal in the real world. You can also test what happens if you change the colliders from box to mesh. To better observe this difference, you can reactivate the `Gizmo` called `BoxCollider`.


### Start simulation

1. Once the simulation has started, click on the `Menu` in the lower right corner of the `Game` window. This will open a series of important functionalities for this scenario. This will show the possible actions with the keyboard keys, both to move the target object of the drone and to pan the image of the Main Camera;

![drone1Menu](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/drone1Menu.png)

> NOTE: All UNetyEmu scenarios contain a Menu that shows different functionalities and supports before and during the execution of the scenarios. You will be able to click on the Menu anytime a simulation has been started

2. In addition, the `Menu` displays guidelines for enabling the operation of the sensors. For instance, to display the LiDAR sensor's detection rays, go to the `Hierarchy` window, find the `DRO001A` object, expand its child objects, and select the `LidarHolder` object;

![dro1Lidar](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/dro1Lidar.png)

3. Then, go to the `Inspector` window and activate the `Show All Point Clouds` variable;

![dro1Lidar2](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/dro1Lidar2.png)

4. As shown in the following Figure, the 360-degree LiDAR sensor operates by showing green rays when it does not find a detected object and red rays when it detects an object:

![dro1Lidar3](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/dro1Lidar3.png)

5. Additionally, we can identify the functionality of the depth camera sensor. To do so, go to the `Hierarchy` window, find the `DRO001A` object, expand its child objects, and select the `DepthCameraHolder` object;

![dro1Camera](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/dro1Camera.png)

6. Then, go to the `Inspector` window and activate the `Capture Image` variable. You should see a message in the `Console` window showing the path where the drone image capture you just made was saved;

![dro1Camera3](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/dro1Camera3.png)

7. For quick access to the captured image, you can go to `Assets -> DepthCameraImages` and then select the name of the Drone currently in the scene. In this case, the images of the First Scenario will be stored in a folder with the name DRO001A:

![dro1Camera2](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/dro1Camera2.png)


This scenario aims to understand sensor functionality, PID control, and drone maneuvering by landing on red DronePads. Replacing the keyboard keys, and with a trajectory and speed defined by the drone, think of the research possibilities in this simple scenario, such as obstacle avoidance and path tracking. 


### About Unity's operation

It is important to mention that all C# scripts attached to an object will be executed in parallel during the simulation. The `void Start()` function is called before the first frame update. The `void FixedUpdate()` function is called at fixed time intervals and is ideal for physical changes in objects. And the `void Update()` function is called once per frame. 

In this way, adding several components (Scripts) to the same object (i.e., a drone) is possible. By doing so, we can divide the actions performed by the drone (dynamics, sensors, algorithms) into independent Scripts and then call the variables or functions of other Scripts as needed.

The following Figure shows all the Scripts attached to the Drone `DRO001A` object, once the simulation has started. As you can see, the object has several components such as the `Transform`, which contains the object's position, rotation and scale information. The `Rigidbody` component is used to add physical characteristics to the object, such as weight and gravity. The `Animator` object is used to see the effects of the drone's propellers. And after several `colliders` added to the Prefab object, we find all the `Scripts` attached to the object, according to the features added in the initial configuration JSON file:

![allDroneComponents1](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/allDroneComponents1.png)






## Second Scenario Demo (also only in Unity)

The second scenario features four blue DronePads, where drones with different sensors, algorithms, and tasks will be instantiated. It uses only Unity and showcases UNetyEmu’s capability to simultaneously simulate multiple drones with distinct behaviors. 

The first two drones handle package deliveries by receiving locations for pickup and delivery, a predefined route, and speed/altitude constraints. They follow their assigned paths autonomously without using sensor feedback. The third drone, equipped with a depth camera, follows a predefined path while capturing images every 30 seconds. Finally, using a 360-degree LiDAR sensor, the fourth drone follows a trajectory while performing real-time obstacle avoidance by shifting right when it detects objects in any direction at a distance of less than 10 meters. 

### Drones Configuration JSON File

Below is the initial configuration JSON file for the second scenario, which can be found at `UNetyEmu\Assets\Resources\SecondScenario.json`. 

Unlike the first scenario, more features have been added to the drone group `A`, such as `maximum flight time`, `maximum battery capacity`, and `initial battery percentage`, among others. In addition, new algorithms are used to perform `route planning` stages and handle `internal` tasks to perform the `pickup` and `delivery` of a package autonomously. Finally, a `communication` script was added to simulate the sending and receiving messages with a base station.

Another important aspect in this `JSON` file is that four different groups of drones have been added (groups `A`, `B`, `C`, and `D`), with different 3D models, different weight and allowed flight altitude characteristics, and different algorithm Scripts. In this way, we enable two drones (belonging to group `A` and `B`, respectively) to deliver packages autonomously, while another drone (group `C`) is taking pictures for further processing, and another drone (group `D`) is following a trajectory while performing obstacle avoidance:

```
{
    "players": [
    {
        "prefabName": "prefabDrone1CameraLidar",
        "group": "A",
        "type": "Drone",
        "playerFeatures": {
            "unladenWeight": 14,
            "approxMaxFlightTime": 20,
            "maxBatteryCapacity": 3000,
            "batteryVoltage": 11.1,
            "batteryStartPercentage": 100,
            "maxAltitude": 80,
            "maxThrust": 294,
            "maxSpeedManufacturer": 30,
            "maximumTiltAngle": 15,
            "propellerMaxRPM": 7000
        },
        "addTargetGameObject": true,
        "dynamicScripts":[
            "DroneDynamics"
        ],
        "algorithmScripts":[
            "DronePIDControlled",
            "DroneRouthPlanning",
            "DroneCurrentState",
            "DroneInternalLogistics2"
        ],
        "otherInternalScripts":[
            "Drone1Animation",
            "DroneJoinedToPackage"
        ],
        "lidarFeatures":{
            "scriptName": "LidarSensor",
            "lidarRange": 50.0,
            "numRaysHorizontal": 360,
            "numRaysVertical": 1,
            "verticalFOV": 5.0,
            "pointsPerSecond": 7000
        },
        "depthCameraFeatures":{
            "scriptName": "DepthCamera",
            "nearClipPlane": 0.3,
            "farClipPlane": 60,
            "fieldOfView": 60,
            "pixelWidth": 256,
            "pixelHeight": 256
        },
        "communicationFeatures":{
            "scriptName": "DroneSimpleCommunication"
        }
    },
    {
        "prefabName": "prefabDrone2CameraLidar",
        "group": "B",
        "type": "Drone",
        "playerFeatures": {
            "unladenWeight": 16,
            "approxMaxFlightTime": 20,
            "maxBatteryCapacity": 3000,
            "batteryVoltage": 11.1,
            "batteryStartPercentage": 80,
            "maxAltitude": 90,
            "maxThrust": 294,
            "maxSpeedManufacturer": 30,
            "maximumTiltAngle": 15,
            "propellerMaxRPM": 7000
        },
        "addTargetGameObject": true,
        "dynamicScripts":[
            "DroneDynamics"
        ],
        "algorithmScripts":[
            "DronePIDControlled",
            "DroneRouthPlanning",
            "DroneCurrentState",
            "DroneInternalLogistics2"
        ],
        "otherInternalScripts":[
            "Drone2Animation",
            "DroneJoinedToPackage"
        ],
        "lidarFeatures":{
            "scriptName": "LidarSensor",
            "lidarRange": 50.0,
            "numRaysHorizontal": 360,
            "numRaysVertical": 1,
            "verticalFOV": 5.0,
            "pointsPerSecond": 7000
        },
        "depthCameraFeatures":{
            "scriptName": "DepthCamera",
            "nearClipPlane": 0.3,
            "farClipPlane": 60,
            "fieldOfView": 60,
            "pixelWidth": 256,
            "pixelHeight": 256
        },
        "communicationFeatures":{
            "scriptName": "DroneSimpleCommunication"
        }
    },
    {
        "prefabName": "prefabDrone2Camera",
        "group": "C",
        "type": "Drone",
        "playerFeatures": {
            "unladenWeight": 16,
            "batteryStartPercentage": 60,
            "maxThrust": 294,
            "maxSpeedManufacturer": 30,
            "maximumTiltAngle": 15,
            "propellerMaxRPM": 7000
        },
        "addTargetGameObject": true,
        "dynamicScripts":[
            "DroneDynamics"
        ],
        "algorithmScripts":[
            "DronePIDControlled",
            "DroneSimpleRoutePlanning"
        ],
        "otherInternalScripts":[
            "Drone1Animation"
        ],
        "depthCameraFeatures":{
            "scriptName": "DepthCamera",
            "nearClipPlane": 0.3,
            "farClipPlane": 60,
            "fieldOfView": 60,
            "pixelWidth": 256,
            "pixelHeight": 256
        }
    },
    {
        "prefabName": "prefabDrone1Lidar",
        "group": "D",
        "type": "Drone",
        "playerFeatures": {
            "unladenWeight": 14,
            "batteryStartPercentage": 30,
            "maxThrust": 294,
            "maxSpeedManufacturer": 30,
            "maximumTiltAngle": 15,
            "propellerMaxRPM": 7000
        },
        "addTargetGameObject": true,
        "dynamicScripts":[
            "DroneDynamics"
        ],
        "algorithmScripts":[
            "DronePIDControlled",
            "DroneSimpleRoutePlanningAndObstacleAvoidance"
        ],
        "otherInternalScripts":[
            "Drone1Animation"
        ],
        "lidarFeatures":{
            "scriptName": "LidarSensor",
            "lidarRange": 50.0,
            "numRaysHorizontal": 360,
            "numRaysVertical": 1,
            "verticalFOV": 5.0,
            "pointsPerSecond": 7000
        }
    }
    ]
}
```


### Scene Configuration in Unity

Once the `JSON` file has been configured, open **UNetyEmu** in the `Unity Editor`, go to `Projects` window, find the `Assets / Scenes` and open the `Second Scenario` scene by double clicking.

![Scenario2](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/Scenario2.png)

Following the explanation in the first scenario, the second scenario also uses the `Object Setup Script` to read the information from the `JSON` file corresponding to this scenario. The following Figure shows some of the differences; for instance, in the `Hierarchy`, it can be identified that four groups of objects (`PlayerStartGroup` A, B, C, and D) have been created with their respective blue `DronePads`. These object groups are added in the `Inspector`, so that the drones are instantiated there according to the group to which they belong.

Additionally, it is possible to observe other groups of `DronePads` with other colors (`orange` and `red`) that are inside of the objects `PlayerPickUpPackage` and `Customers`. These objects are used by Script `LogisticCenter` to create the packages to be delivered and to identify the position and orientation of the customer. At the end, there is an invisible object named `Packages`. This object is also used by Script `LogisticCenter` to group the objects of the packages once they are instantiated.

![hierarchyInspector2](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/hierarchyInspector2.png)




### Start simulation

1. Run the simulation by clicking the `Start button` above the `Game` window;

![Start2](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/Start2.png)

2. Once the simulation has started, the first two drones (`DRO001A` and `DRO002B`) will receive, with a delay of 5 seconds, their respective missions to pick up and deliver a package. During the simulation, you can follow the different states during the mission (take-off, move to the target, pick-up, delivery, and return to hub, among others). Also, **UNetyEmu** provides real-time indicators such as `signal strength`, `battery level`, `time`, `speed`, `altitude`, `drone name`, and `mission status`;

![scenario2DroneDelivery](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/scenario2DroneDelivery.png)

> The battery consumption increases with motor usage, causing the drone to lose all motor power when the battery runs out. Then, you can find the function `UpdateBatteryConsumption()` responsible for the battery consumption at the Script `UNetyEmu\Assets\Scripts\PlayersDynamics\DroneDynamics.cs` 

3. Additionally, you can check the position and orientation of `DronePads`, intended for picking up and delivering packages, by observing these objects in the `Scene` window. Also, you will notice that the object group named `Packages` now contains two child objects that were instantiated by the Script `LogisticCenter`; 

![scenario2Logistic](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/scenario2Logistic.png)

4. Furthermore, the `DRO003C` drone follows a set trajectory while taking pictures of the scene. Finally, the `DRO004D` drone continues to use an obstacle avoidance algorithm;

![scenario2DronePicturesAviodCollision](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/scenario2DronePicturesAviodCollision.png)

5. Remember that, like the first scenario, the second scenario also has a `Menu` with important information on changing the camera to observe each drone in the `Game` window.

![drone2Menu](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/drone2Menu.png)


This scenario enables research on route planning, obstacle avoidance, dynamic object detection, depth image analysis, and battery optimization. 








## Third Scenario Demo (Unity + Mininet-WiFi)

The third scenario uses Unity and integrates network emulation into a package delivery simulation involving two drones in a city. It includes new static objects in the scene, such as benches, a car, and a base station. The experiment begins with the `mininet_topo.py` script running in the virtual machine. `Unity` then sends the base station and drone positions to `Mininet-WiFi`, which processes the data and returns the coverage radius. After Unity receives the coverage signal from Mininet-WiFi, the drones are notified of their missions and start delivering packages throughout the city.

### Drones Configuration JSON File

Below is the initial configuration JSON file for the third scenario, which can be found at `UNetyEmu\Assets\Resources\ThirdScenario.json`. 

In this scenario, we are using the same characteristics as the first two drones of the second scenario, with some small differences because in this case we use Scripts that use `communication` with the base station, and then send this information to `Mininet-WiFi`:

```
{
    "players": [
    {
        "prefabName": "prefabDrone1CameraLidar",
        "group": "A",
        "type": "Drone",
        "playerFeatures": {
            "unladenWeight": 14,
            "approxMaxFlightTime": 20,
            "maxBatteryCapacity": 3000,
            "batteryVoltage": 11.1,
            "batteryStartPercentage": 100,
            "maxAltitude": 100,
            "maxThrust": 294,
            "maxSpeedManufacturer": 30,
            "maximumTiltAngle": 15,
            "propellerMaxRPM": 7000
        },
        "addTargetGameObject": true,
        "dynamicScripts":[
            "DroneDynamics"
        ],
        "algorithmScripts":[
            "DronePIDControlled",
            "DroneRouthPlanning",
            "DroneCurrentState",
            "DroneInternalLogistics"
        ],
        "otherInternalScripts":[
            "Drone1Animation",
            "DroneJoinedToPackage"
        ],
        "lidarFeatures":{
            "scriptName": "LidarSensor",
            "lidarRange": 50.0,
            "numRaysHorizontal": 360,
            "numRaysVertical": 1,
            "verticalFOV": 5.0,
            "pointsPerSecond": 7000
        },
        "depthCameraFeatures":{
            "scriptName": "DepthCamera",
            "nearClipPlane": 0.3,
            "farClipPlane": 60,
            "fieldOfView": 60,
            "pixelWidth": 256,
            "pixelHeight": 256
        },
        "communicationFeatures":{
            "scriptName": "DroneCommunication"
        }
    },
    {
        "prefabName": "prefabDrone2CameraLidar",
        "group": "B",
        "type": "Drone",
        "playerFeatures": {
            "unladenWeight": 16,
            "approxMaxFlightTime": 20,
            "maxBatteryCapacity": 3000,
            "batteryVoltage": 11.1,
            "batteryStartPercentage": 80,
            "maxAltitude": 100,
            "maxThrust": 294,
            "maxSpeedManufacturer": 30,
            "maximumTiltAngle": 15,
            "propellerMaxRPM": 7000
        },
        "addTargetGameObject": true,
        "dynamicScripts":[
            "DroneDynamics"
        ],
        "algorithmScripts":[
            "DronePIDControlled",
            "DroneRouthPlanning",
            "DroneCurrentState",
            "DroneInternalLogistics"
        ],
        "otherInternalScripts":[
            "Drone2Animation",
            "DroneJoinedToPackage"
        ],
        "lidarFeatures":{
            "scriptName": "LidarSensor",
            "lidarRange": 50.0,
            "numRaysHorizontal": 360,
            "numRaysVertical": 1,
            "verticalFOV": 5.0,
            "pointsPerSecond": 7000
        },
        "depthCameraFeatures":{
            "scriptName": "DepthCamera",
            "nearClipPlane": 0.3,
            "farClipPlane": 60,
            "fieldOfView": 60,
            "pixelWidth": 256,
            "pixelHeight": 256
        },
        "communicationFeatures":{
            "scriptName": "DroneCommunication"
        }
    }
    ]
}
```


### Scene Configuration in Unity

Once the `JSON` file has been configured, open **UNetyEmu** in the `Unity Editor`, go to `Projects` window, find the `Assets / Scenes` and open the `Third Scenario` scene by double clicking.

![Scenario3](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/Scenario3.png)

This configuration is very similar to the second scenario, except that we have only two groups, `A` and `B`. In the `Hierarchy` and `Scene` windows it is possible to distinguish four `DronePads`. Although we are only using two of them, it is possible to add four drones in the scene, for that, simply edit the number of drones in the scene and place 2 for group `A` and 2 for group `B`. However, when doing this, we recommend increasing the size of RAM memory occupied by `Mininet-WiFi` VM, since the initial 2 GB will not be enough for the communication of more than 2 drones. We recommend keeping only two drones in the scene for the first tests.

![hierarchyInspector3](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/hierarchyInspector3.png)





### Start emulation


### In Mininet-WiFi:

1. Once the `Mininet-WiFi` VM is started, open a `Terminal`, go to the folder where the Script `mininet_topo.py` is located, and `run` the following command:

```
sudo python mininet_topo.py
```

> Remember that the password for this virtual machine is: `wifi`

2. The `mininet_topo.py` script will create the topology and wait for `Unity` messages:

![listen](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/listen.png)

### In Unity:

3. Run the simulation by clicking the `Start button` above the `Game` window;

![start3](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/start3.png)

> NOTE: After finishing these steps, on the first execution attempt, an error may occur because the image `ramonfontes/socket_position:python35` is not found and, consequently, downloaded automatically. So, stop the simulation in `Unity`, wait until all files have been downloaded in `Mininet-WiFi` (it may take a few minutes), close all open windows, and enter `Exit` to end the execution of the script. Then, re-run the `mininet_topo.py` script. Otherwise, download the docker images manually from DockerHub with `docker pull ramonfontes/socket_position:python35`.  


### In Mininet-WiFi VM:

4. Once the Docker images are downloaded and the emulation has been started, `Mininet-WiFi` will create the corresponding nodes and start the network consisting of the base station and the two drones. Then, Observe virtual drones appearing in the VM, with its positioning being dinamically modified as they move at `Unity` side. Here, `ap1` is the base station from `Unity`, represented as an access point object in `Mininet-WiFi`, while `DRO001A` and `DRO002B` are container objects representing the drones.

5. The image below shows the first message that is received from `Unity` after the objects are created with their initial positions for deployment.

> The `Mininet-WiFi` containernet objects are not created until this message with label `FirstSpecialMessage` is received.

![firstSpecialMessage](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/firstSpecialMessage.png)

6. As a result, the telemetry library from Mininet-WiFi is set to monitor the positions, as shown below:

![telemetry](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/telemetry.png)

7. Go to `Assets/Scripts/Network/mininet/mininet_topo.py` and look for the lines:

```python=
# Compute max distance from AP to drones
max_distance = calculate_max_distance(ap_position, drone_positions)

# Set power dynamically based on max distance
power_dbm = 10 + (10 * 1.5 * math.log10(max_distance + 10))  # Adjusted power
ap1.wintfs[0].txpower = min(power_dbm, 30)  # Cap at 30 dBm (max WiFi power)

info(f"Updated AP power to {ap1.wintfs[0].txpower} dBm for range {max_distance + 50}m\n")

# Send coverage radius back to Unity
send_coverage_range(max_distance + 10, client_socket)
```

The code section above shows the coverage radius computation. We leverage existing functions and attributes in `Mininet-WiFi` (e.g., `wintfs[0].txpower`) to compute the maximum initial distance from the drones to the base station and compute an appropriate coverage radius for the base station.

> NOTE: The way we compute is not mandatory, but it ensures (most of time) an appropriate value so the drones are still covered. Otherwise, they will not receive incoming messages.


### In Unity:

8. The first message sent to Mininet-WiFi always return the coverage radius to `Unity`, that is visually seen as an wired sphere -- see function `OnDrawGizmos()` in `BaseStationMininetWifi`.

![scenario3Coverage](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/scenario3Coverage.png)

```csharp=
void OnDrawGizmos()
{
    Gizmos.color = gizmoColor; // Set the color of the gizmo
    Gizmos.DrawWireSphere(transform.position, radius); // Draw the wire sphere
}
```

### Results:

Once the two drones have delivered their packages and returned to their starting blue DronePads, you can stop the simulation in `Unity` and end the emulation in `Mininet-WiFi` by entering `Exit` in the command line.

In both `Unity` and `Mininet-WiFi`, relevant information over time is stored. Here is how to display the results:

#### In Mininet-WiFi VM:

1. Go to the main folder where the `mininet_topo.py` file was executed. There, you will find new files created after running the experiment. The files named `DRO001A_rssi_XXXXXX_XXXXXX.csv` and `DRO002B_rssi_XXXXXX_XXXXXX.csv` store the Received Signal Strength Indication (RSSI) of each drone during its packet delivery trajectory;

![results1mf](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results1mf.png)

2. To display this data in a plot over time, open the `generate_rssi_graph.py` file and edit the `csv_filenames` variable to match the names of the `.csv` files that were just created;

![results2mf](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results2mf.png)

3. Run the `generate_rssi_graph.py` Script, and as a result, you will get an image like the one shown below:

![results3mf](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results3mf.png)

#### In Unity:

4. Go to folder `UNetyEmu\Assets\MissionsLogs`. Here, you will see the `MissionsLogs_XXXXXX_XXXXXX.csv` file that contains several indicators over time that were saved, such as Player Name, Current Time, Latitude, Longitude, and Altitude, among others;

![results1un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results1un.png)

5. To display this data, open the `plotMissionsLogsResult.py` file and edit the `csv_filename` variable to match the name of the `.csv` file that were just created;

![results2un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results2un.png)

6. Run the `plotMissionsLogsResult.py` Script, and as a result, you will get the following graphs:

![results3un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results3un.png)

![results4un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results4un.png)

![results5un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results5un.png)


This scenario combines physical simulation with network emulation to enable realistic comparisons and consistent result validation. This reproducibility accelerates research while enhancing reliability and robustness. The work significantly contributes to validating algorithms for future smart cities, particularly in logistics, planning, and air traffic management within 5G-enabled environments.
