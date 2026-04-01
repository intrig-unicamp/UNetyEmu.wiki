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

After running `launchDemo.sh`, two windows will open:

**Unity window (right side of Figure below):**
- The urban scene with 3 drones and 4 ground vehicles
- All vehicles are idle, waiting for commands from ROS2
- Use `C` / `V` keys to switch the camera between vehicles
- Click the **menu button** (bottom-right) to see available keyboard shortcuts

**RViz2 window (left side of Figure below):**
- The pre-configured layout shows panels for PointCloud2, Image (rgb8), and Image (32FC1)
- Panels will show "No data" until the corresponding experiment is started
- Once a sensor topic is published, data appears automatically

---

## Verifying the ROS2 Connection

Open a new terminal and check that the Unity topics are visible:

```bash
source /opt/ros/humble/setup.bash
ros2 topic list
```

You should see topics like:
```
/rosout
/parameter_events
```

> Topics only appear when the corresponding sensor component is actively publishing. Run one of the experiments in [Experiments](SBRC26-Experiments) to see the sensor topics appear.

You can also verify the TCP bridge is running:
```bash
ros2 node list
```

The `ros_tcp_endpoint` node should be listed.

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---------|-------------|----------|
| Unity window does not open | Download failed or missing permissions | Run `python3 loadUNetyEmu.py` manually and check for errors |
| RViz2 shows "No data" | Experiment not started yet | Run one of the experiments from [Experiments](SBRC26-Experiments) |
| `ros2 topic list` shows nothing | Bridge not connected | Ensure Unity is running before or at the same time as the bridge; check Terminal 2 for errors |
| `gnome-terminal: command not found` | Missing dependency | Run `sudo apt install gnome-terminal` |
| Python node not found | Workspace not built | Run `./buildWorkspace.sh` manually, then `source ros2_ws/install/setup.bash` |
| YOLO model not found | Missing model file | Ensure `requirements.txt` was installed and the `best.pt` model is in the correct path inside `examplePackage/models/` |

---

## Next Steps

Once the demo is running, proceed to [Experiments](SBRC26-Experiments) to run the four interactive experiments.
