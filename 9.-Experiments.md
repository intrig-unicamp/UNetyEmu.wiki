**UNetyEmu** offers a versatile platform for assessing drone behavior, physics interactions, and network performance. This work explores three distinct scenarios that highlight different aspects of drone operations. The first scenario focuses on basic maneuvering and sensor functionality; the second extends to multi-drone coordination for tasks such as package delivery and obstacle avoidance; and third integrates network emulation, allowing for the validation of drone communication and performance under realistic network conditions. Collectively, these scenarios illustrate the potential of **UNetyEmu** for research in drone navigation, smart city logistics, and 5G-enabled aerial networks.


## First Scenario Demo (complement to the minimum tests)

While the simulation continues to `run`, we will hide some `Gizmos` from the `Game` window for better visualization of the drone and the other objects. The `Gizmos` are located in the upper right corner of the `Game` window. It is important to keep the `Gizmos` activated for later viewing of the detection rays from the 360-degree LiDAR sensor. 

> If you don't see the `Gizmos` button in the `Game` window, simply try adjusting the width of the `Game` window by increasing its size.

![Gizmos1](https://hackmd.io/_uploads/SJ2qspHs1e.png)




In the `Scene` window you can see the position and orientation of each object in the scene. In addition, the `Game` window shows the view of the Main Camera belonging to the scenario.







This scenario showcases a 360-degree LiDAR sensor, and a depth camera sensor. In addition, we demonstrate the operation of a PID controller that allows the Drone to follow a white sphere representing its target position and orientation.

The goal of this Demo is to understand sensor functionality, PID control, and drone maneuvering by landing on red DronePads while avoiding obstacles. 




## Second Scenario Demo (only in Unity)


Once you have opened **UNetyEmu** in the `Unity Editor`, go to `Projects` window, find the `Assets / Scenes` and open the `Second Scenario` scene by double clicking.

![Scenario2](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Scenario2.png)

The second scenario features four blue DronePads, each hosting a drone equipped with unique sensors, algorithms, and route planning strategies. This scenario showcases UNetyEmu’s capability to simulate multiple drones with distinct behaviors simultaneously.

A logistics center assigns missions to the drones through simulated message exchanges, enabling dynamic coordination and task management. Two drones handle package deliveries, receiving pickup and drop-off locations, a predefined route, and speed/altitude constraints. They follow their assigned paths autonomously without using sensor feedback. The logistics center randomly selects pickup and delivery points. 

The third drone, equipped with a depth camera, follows a predefined path while capturing images every 30 seconds. Using a 360-degree LiDAR sensor, the fourth drone follows a trajectory while performing real-time obstacle avoidance by shifting right when detecting objects. 




## Third Scenario Demo (Mininet-WiFi + Unity)


Once you have opened **UNetyEmu** in the `Unity Editor`, go to `Projects` window, find the `Assets / Scenes` and open the `Third Scenario` scene by double clicking.

![Scenario3](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Scenario3.png)







### In Mininet-WiFi VM:

1. Run;
```
sudo python mininet_topo.py
```

2. The script will create the topology and wait for Unity messages;

![listen](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/listen.png)

> NOTE: After executing the following step on the first execution attempt, an error may occur because the image `ramonfontes/socket_position:python35` is not found and, consequently, downloaded automatically. If you want to avoid this, please download the docker images manually from DockerHub with `docker pull ramonfontes/socket_position:python35`. Otherwise, simply re-run  the above command after the automatic download procedure.


### In Unity:

3. Press **Start** in Unity:

![Start3](https://hackmd.io/_uploads/rJjbahSo1e.png)


### In Mininet-WiFi VM:

4. Observe virtual drones appearing in the VM, with its positioning being dinamically modified as they move at Unity-side

![unetyemu3](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/unetyemu3.png)
