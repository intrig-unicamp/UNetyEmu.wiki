## First Scenario Demo

Open the scene of the `First Scenario`, by double clicking on `Assets / Scenes / First Scenario` in the `Projects` window:

![OpenScenarios1](https://hackmd.io/_uploads/B1J1vcMokl.png)

In the `Scene` window you can view and edit all objects belonging to the scene. If you cannot see them, you can double-click on any object in the `Hierarchy` window, which will zoom in on that object. On the other hand, the `Game` window shows the final result that will be displayed when starting the simulation, according to the main camera view of the scene.

![Scenario_1_1](https://hackmd.io/_uploads/Hy43O9Mokg.png)

As you can see, this scenario shows a small environment with buildings, trees, and static objects. A blue DronePad marks the drone's starting position and orientation, while five red DronePads indicate landing targets. 

This scenario showcases a 360-degree LiDAR sensor, and a depth camera sensor. In addition, we demonstrate the operation of a PID controller that allows the Drone to follow a small white sphere representing its target position and orientation.

### Start the Simulation for the First Scenario

![Play1](https://hackmd.io/_uploads/r1I6ncMi1x.png)

Users can adjust the target's position with the UJHK keys and its altitude/rotation with arrow keys. 


LiDAR detection is shown with red rays, while green rays indicate no obstacles.



The goal is to understand sensor functionality, PID control, and drone maneuvering by landing on red DronePads while avoiding obstacles.
