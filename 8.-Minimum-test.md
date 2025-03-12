For a minimum test of **UNetyEmu** operation, we will run the `First Scenario Demo` and we will check the PID controller designed for the drone flight dynamics.

## First Scenario Demo (only in Unity)

Once you have opened **UNetyEmu** in the `Unity Editor`, go to `Projects` window, find the `Assets / Scenes` and open the `First Scenario` scene by double clicking.

![Scenario1](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Scenario1.png)

As you can see, this scenario shows a small environment with buildings, trees, and other static objects. A blue DronePad marks the drone's starting position and orientation, while the red DronePads indicate landing targets.

>If you cannot see any objects in the `Scene` window, you can double-click on any object in the `Hierarchy` window. This will zoom in on the object. Then, you can navigate using the mouse `Scroll`, and a combination of `Alt + Left or Right Click`, to view the objects in the scene.

![Scenario_1_1](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Scenario_1_1.png)

Run the simulation by clicking the `Start button` above the `Game` window.

![Start1](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Start1.png)

Once the simulation has started, the `Main Camera` will zoom in on a drone that has been instantiated on the blue DronePad. Click anywhere inside the `Game` window. Then, you can use the `arrows` on your keyboard to move the drone's target position (white sphere) to up, down, left rotation, and right rotation. In addition, you can use the `U, J, H, and K` keyboard keys to move the target position forward, backward, left, and right, respectively. 

![Drone1](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Drone1.png)

If the drone is following the white sphere (target), **congratulations** you have successfully installed **UNetyEmu** with its preliminary features.

> The following section will complement this demonstration with the use of the sensors available on the drone. In addition, we will show you how to remove some `Gizmos` that can disturb the view of the simulation (such as the image of the white camera that moves together with the drone).

> Can you find the 5 red DronePads that are in the scene? Try to land on them. Remember that the keys on the keyboard change only the position and orientation of the `target` (white sphere), i.e. we do not change the position of the drone directly with the keyboard. The drone uses a `PID controller` to follow the target.