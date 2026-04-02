[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Minimum Test

On this page, you will find the following information:

| Table of Contents |
|------|
| [Running the Quick Demo](#running-the-quick-demo) | 
| [What You Should See (Unity + RViz)](#what-you-should-see) | 
| [Adding the visualization of both cameras in RViz](#adding-the-visualization-of-both-cameras-in-rviz) | 
| [Verifying the ROS2 Connection](#verifying-the-ros2-connection) | 




## Running the Quick Demo

First, make sure that all [Dependencies](SBRC26-Dependencies) have been installed, and that you completed the [Installation](SBRC26-Installation) process correctly.

After that, open a terminal, go to the project root directory `UNetyEmu`, and run the following:

```bash
./launchDemo.sh
```

This script will:

1. **Build the ROS2 workspace** — Runs `colcon build` inside `ros2_ws/` compiling both the `ROS-TCP-Endpoint` bridge and the `examplePackage` nodes.

2. **Open Terminal 1** — Downloads (on first run) and launches the pre-built Unity executable, which will open the **SmallCity1** scene.

3. **Open Terminal 2** — Starts the ROS2–Unity TCP bridge

4. **Open Terminal 3** — Launches RViz2 with the pre-configured sensor visualization layout

> **Note:** The first run will download the pre-built Unity binary automatically. Subsequent runs will skip the download and launch directly.

[↑ Back to top](#)




## What You Should See (Unity + RViz)

After running `launchDemo.sh`, two main windows will open:

1. **Unity window (right side of Figure below):**
- The urban scene with 3 drones and 4 ground vehicles
- Click the **menu button** (bottom-right) to see available keyboard shortcuts
- Use `C` / `V` keys to switch the camera between vehicles
- All vehicles are idle, waiting for commands from ROS2

2. **RViz2 window (left side of Figure below):**
- The pre-configured layout shows panels for PointCloud2 (360-Lidar), Image (rgb8), and Image (32FC1)

<p align="center">
  <img src="https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/demoLaunched.png" height="500" alt="demoLaunched.png">
</p>

[↑ Back to top](#)




## Adding the visualization of both cameras in RViz

**RViz2** typically displays only one `Image` when you open the layout (even if both images are saved in the **Displays**). To view both images simultaneously, follow these steps:

1. Browse the list of **Displays** and identify which `Image` you are currently viewing (it could be just the RGB camera or just the depth camera), click on the one you cannot see, and remove it. 

2. Create a new visualization by clicking **Add / By display type** and search for `Image` in the `rviz_default_plugins` folder, then press **OK**.

3. In the **Displays**, locate the newly created `Image`, open its internal options, and locate **Topic**. 

4. Select the missing camera (it could be either `/drone003Camera_camera` or `/drone002Camera_depth_camera`). 

After that, you'll be able to view the output from both **cameras** at the same time in **RViz**, along with the point clouds from the **360-Lidar** sensor.

[↑ Back to top](#)






## Verifying the ROS2 Connection

Open a new terminal and check that the Unity topics are visible:

```bash
source /opt/ros/humble/setup.bash
ros2 topic list
```

You should see topics like:
```
/car001_GPS
/car001_IMU
/car001_keyboardInput
/drone001Lidar_Missionreceiver
/drone001Lidar_lidar
/drone002Camera_depth_camera
/drone002Camera_waypointReceiver
/drone003Camera_camera
/drone003Camera_keyboardInput
```

> Topics only appear when the corresponding sensor component is actively publishing


You can also verify the TCP bridge is running:

```bash
ros2 node list
```

The `ros_tcp_endpoint` node should be listed.

[↑ Back to top](#)




## Next Steps

Once the demo is running, proceed to [Experiments](SBRC26-Experiments) to run the four interactive experiments.
