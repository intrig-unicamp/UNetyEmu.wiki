[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > Dependencies

On this page, you will find the following information:

| Table of Contents |
|------|
| [Required — Quick Demo (pre-built Unity executable)](#required--quick-demo-pre-built-unity-executable) | 
| - [Python packages — Simulator core](#python-packages--simulator-core) |
| - [Other Python packages — For the demo with object detection using YOLO — Simulator core](#other-python-packages--for-the-demo-with-object-detection-using-yolo) |
| [Internal ROS2 Packages (included in the workspace)](#internal-ros2-packages-included-in-the-workspace) |
| [Optional — Unity Editor (to modify the scene settings)](#optional--unity-editor-to-modify-the-scene-settings) |




## Required — Quick Demo (pre-built Unity executable)

| Dependency | Version | Purpose |
|------------|---------|---------|
| Ubuntu | 22.04 LTS | Operating system |
| ROS2 | Humble | Robot middleware and topic system |
| RViz2 | Included with ROS2 Desktop | Sensor data visualization |
| Python | 3.10+ | ROS2 node scripts |
| gnome-terminal + xterm | Any | Used by `./launchDemo.sh` to open separate terminal windows |
| pip | 22.0.0+ | Python package manager |

### Python packages — Simulator core

| Package | Version | Purpose |
|---------|--------|---------|
| numpy | 1.26.4 | Required for compatibility with PyTorch and Ultralytics |
| opencv-python | 4.8.1.78 | Image processing and visualization (compatible with NumPy 1.x) |
| readchar | Latest | Single-keypress capture for real-time keyboard teleoperation |

### Other Python packages — For the demo with object detection using YOLO

| Package | Version | Purpose |
|---------|--------|---------|
| torch | 2.11.0+cpu | Deep learning framework required by YOLOv8 for model inference |
| torchvision | 0.26.0+cpu | Image utilities companion to PyTorch |
| ultralytics | 8.4.36 | YOLOv8 model inference for object detection (`applyYolo.py`) |
| polars | Latest | DataFrame library used internally by Ultralytics |
| ultralytics-thop | Latest | Model complexity profiler required by Ultralytics |


These dependencies are sufficient to run the full demo without opening the Unity Editor.


To install all of this correctly, refer to the [Installation](SBRC26-Installation) page.

[↑ Back to top](#)





## Internal ROS2 Packages (included in the workspace)

These packages are already included in the `ros2_ws/src/` workspace and do not require separate installation.

| Package | Description |
|---------|-------------|
| ROS-TCP-Endpoint | TCP bridge node that connects Unity to ROS2 |
| examplePackage | All Python ROS2 nodes: keyboard control, mission publisher, waypoint publisher, camera receiver, and YOLOv8 detection |

[↑ Back to top](#)





## Optional — Unity Editor (to modify the scene settings)

| Dependency | Version | Notes |
|------------|---------|-------|
| Unity Hub | Latest | Required to manage Unity Editor installations |
| Unity Editor | **2022.3.62f2** | Must be this exact version for compatibility |
| ROS-TCP-Connector | Included in Unity packages | Unity-side TCP bridge package (already in the project) |

See the [Installation](SBRC26-Installation#step-5--install-unity-hub) page for step-by-step instructions on installing Unity Hub and Unity Editor.
