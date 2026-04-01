[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Minimum Test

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






## What You Should See

After running `launchDemo.sh`, two main windows will open:

**Unity window (right side of Figure below):**
- The urban scene with 3 drones and 4 ground vehicles
- All vehicles are idle, waiting for commands from ROS2
- Click the **menu button** (bottom-right) to see available keyboard shortcuts
- Use `C` / `V` keys to switch the camera between vehicles

**RViz2 window (left side of Figure below):**
- The pre-configured layout shows panels for PointCloud2 (360-Lidar), Image (rgb8), and Image (32FC1)

<p align="center">
  <img src="https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/demoLaunched.png" height="500" alt="demoLaunched.png">
</p>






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






## Next Steps

Once the demo is running, proceed to [Experiments](SBRC26-Experiments) to run the four interactive experiments.
