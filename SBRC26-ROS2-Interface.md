[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > ROS2 Interface

This page is the complete reference for all ROS2 topics, Unity C# components, and Python nodes in UNetyEmuROS.

---

## Topic Naming Convention

All topic names are derived automatically from the Unity `GameObject` name of the vehicle:

```
<VehicleGameObjectName>_<sensor_or_command>
```

**Examples for the demo vehicles:**

| Vehicle GameObject name | LiDAR topic | Camera topic | GPS topic | IMU topic |
|------------------------|-------------|-------------|-----------|-----------|
| `drone001Lidar` | `drone001Lidar_lidar` | — | — | — |
| `drone002Camera` | — | `drone002Camera_depth_camera` | — | — |
| `drone003Camera` | — | `drone003Camera_camera` | — | — |
| `car001` | — | — | `car001_GPS` | `car001_IMU` |

This means no configuration file is needed — rename the Unity `GameObject` and all topics update automatically.

---

## Publishers (Unity → ROS2)

### 360° LiDAR — `LidarROS.cs`

| Property | Value |
|----------|-------|
| **Topic** | `<vehicleID>_lidar` |
| **Message type** | `sensor_msgs/PointCloud2` |
| **Default rate** | 10 Hz |
| **Point format** | 3 × FLOAT32 (x, y, z), `is_dense=true` |
| **Frame ID** | `<vehicleID>_lidar_link` |

**Configurable parameters (Unity Inspector):**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `horizontalResolution` | 360 | Rays per full rotation |
| `verticalChannels` | 16 | Number of vertical channels |
| `verticalFOV` | 45° | Total vertical field of view |
| `maxDistance` | 30 m | Maximum raycast range |
| `scansPerSecond` | 10 | Publication frequency |
| `sensorOffset` | (0, 0, 0) | Sensor position offset from vehicle center |

All `horizontalResolution × verticalChannels` raycasts are executed in parallel using Unity's **Job System**. Only rays that register a collision are included in the output. Hit points are transformed to the sensor's local frame and remapped from Unity's left-handed axes to ROS2:
```
(x_ROS, y_ROS, z_ROS) = (z_Unity, -x_Unity, y_Unity)
```

---

### RGB Camera — `RGBCameraROS.cs`

| Property | Value |
|----------|-------|
| **Topic** | `<vehicleID>_camera` |
| **Message type** | `sensor_msgs/Image` |
| **Encoding** | `rgb8` |
| **Default resolution** | 640 × 480 |
| **Default rate** | 10 Hz |
| **Step** | `width × 3` bytes |
| **Frame ID** | `<vehicleID>_camera_link` |

**Configurable parameters:**

| Parameter | Default |
|-----------|---------|
| `width` | 640 |
| `height` | 480 |
| `fps` | 10 |

Renders via an independent `RenderTexture` per vehicle instance (`ARGB32` format). A vertical flip is applied before serialization to correct for Unity's bottom-left texture origin convention.

---

### Depth Camera — `DepthCamera.cs`

| Property | Value |
|----------|-------|
| **Topic** | `<vehicleID>_depth_camera` |
| **Message type** | `sensor_msgs/Image` |
| **Encoding** | `32FC1` (32-bit float, 1 channel) |
| **Default resolution** | 640 × 480 |
| **Default rate** | 10 Hz |
| **Step** | `width × 4` bytes |
| **Frame ID** | `<vehicleID>_depth_camera_link` |

Uses `RenderTextureFormat.RFloat`. Reads the depth buffer directly from Unity's camera. A vertical flip is applied (same as RGB camera). The resulting float values represent linearized depth in Unity world units (meters).

An optional depth shader (`LinearDepthShader.shader`) can be assigned to linearize the perspective depth buffer for more accurate distance representation.

---

### IMU — `IMUROS.cs`

| Property | Value |
|----------|-------|
| **Topic** | `<vehicleID>_IMU` |
| **Message type** | `sensor_msgs/Imu` |
| **Rate** | Every `FixedUpdate` (synchronized with PhysX) |
| **Frame ID** | Derived from header stamp |

**Published fields:**

| Field | Source | Notes |
|-------|--------|-------|
| `orientation` | `transform.rotation` (quaternion) | Direct from Unity transform |
| `angular_velocity` | `rb.angularVelocity` | From Rigidbody, in rad/s |
| `linear_acceleration` | First-order finite difference of velocity | `a(t) = (v(t) - v(t-Δt)) / Δt` |

> Covariance matrices are set to zero (unknown). If your downstream algorithm requires non-zero covariances, modify `IMUROS.cs` accordingly.

---

### GPS — `GPSROS.cs`

| Property | Value |
|----------|-------|
| **Topic** | `<vehicleID>_GPS` |
| **Message type** | `sensor_msgs/NavSatFix` |
| **Rate** | Every `FixedUpdate` |

**Coordinate mapping (flat-Earth approximation):**

```
Unity (x, z, y) → NavSatFix (longitude, latitude, altitude)
```

> This is a local flat-Earth approximation — values are Unity world coordinates cast directly to geographic fields. Not suitable for applications requiring real geographic accuracy.

> **Note:** There is a known minor bug in the timestamp computation for `nanosec` in the original version — verify the `nanosec` field is computed as `(Time.time % 1) * 1e9` (not `1e-9`) if you need accurate timestamps.

---

### Test Publisher — `TestPublisher.cs`

| Property | Value |
|----------|-------|
| **Topic** | `/hello_world` (configurable) |
| **Message type** | `std_msgs/String` |
| **Rate** | 1 Hz |
| **Content** | `"Hello from Unity!"` |

Diagnostic script used to verify the TCP bridge is active. Not intended for production use.

---

## Subscribers (ROS2 → Unity)

### Mission Receiver — `MissionReceiver.cs`

| Property | Value |
|----------|-------|
| **Topic** | `<droneID>_Missionreceiver` |
| **Message type** | `std_msgs/String` (JSON payload) |

Deserializes a JSON-encoded mission plan and calls `DroneMissionPlanner.LoadMission()`, triggering full autonomous execution immediately.

**JSON format:**
```json
{
  "steps": [
    {
      "movementId": 2,
      "waitBefore": 0.0,
      "waitAfter": 1.0,
      "waypoints": [
        {
          "x": 0.0, "y": 10.0, "z": 0.0,
          "orientation": 0.0,
          "cruiseSpeed": 3.0,
          "climbSpeed": 3.0,
          "descentSpeed": 2.0
        }
      ]
    }
  ]
}
```

**`movementId` values:**

| ID | Mission step type |
|----|------------------|
| 1 | `Cruise` |
| 2 | `Takeoff` |
| 3 | `Landing` |
| 4 | `PickingUpPackage` |
| 5 | `DeliveringPackage` |
| other | `Idle` |

---

### Waypoint Receiver — `WaypointReceiver.cs`

| Property | Value |
|----------|-------|
| **Topic** | `<droneID>_waypointReceiver` |
| **Message type** | `std_msgs/Float32MultiArray` |

**Message layout:**
```
data[0] = x          (Unity world X)
data[1] = y          (altitude)
data[2] = z          (Unity world Z)
data[3] = orientation (heading in degrees)
data[4] = speed       (applied to cruise, climb, and descent speeds equally)
```

Writes directly to `DroneSetTarget.target`, updating the drone's navigation goal for single-target autonomous navigation.

---

### Drone Teleoperation — `MoveDroneROS.cs`

| Property | Value |
|----------|-------|
| **Topic** | `<droneID>_keyboardInput` |
| **Message type** | `std_msgs/Float32MultiArray` |

**Message layout:**
```
data[0] = throttle  ∈ [-1, 1]
data[1] = pitch     ∈ [-1, 1]
data[2] = roll      ∈ [-1, 1]
data[3] = yaw       ∈ [-1, 1]
```

Sets `DroneControlInputs` to `Manual` mode and writes the four values directly. The drone responds immediately in the next `FixedUpdate` cycle.

---

### Car Teleoperation — `MoveCarROS.cs`

| Property | Value |
|----------|-------|
| **Topic** | `<carID>_keyboardInput` |
| **Message type** | `std_msgs/Float32MultiArray` |

**Message layout:**
```
data[0] = throttle  ∈ [-1, 1]
data[1] = brake     ∈ {0, 1}
data[2] = steering  ∈ [-1, 1]
```

---

### Test Subscriber — `TestSubscriber.cs`

| Property | Value |
|----------|-------|
| **Topic** | `/firstPublisher` |
| **Message type** | `std_msgs/Float32` |

Diagnostic script that logs received values. Not intended for production use.

---

## Python ROS2 Nodes (`ros2_ws/src/examplePackage/`)

### `missionPublisher.py` — Send a full mission plan

```bash
ros2 run examplePackage missionPublisher <droneID>
```

Reads `missions/mission.json`, serializes it to JSON string, and publishes once to `<droneID>_Missionreceiver`. Includes a 1-second startup delay for topic discovery.

---

### `waypointPublisher.py` — Interactive waypoint control

```bash
ros2 run examplePackage waypointPublisher <droneID>
```

Accepts interactive terminal input. Format: `X Y Z Orientation Speed`

```
>> 20.0 10.0 -5.0 90.0 3.0
```

---

### `droneKeyboardControl.py` — Real-time drone teleoperation

```bash
ros2 run examplePackage droneKeyboardControl <droneID>
```

| Key | Action |
|-----|--------|
| `T` / `G` | Throttle up / down |
| `I` / `K` | Pitch forward / backward |
| `L` / `J` | Roll right / left |
| `H` / `F` | Yaw right / left |
| `Q` | Exit |

Publishes `[throttle, pitch, roll, yaw]` at 50 Hz with smooth ramping.

---

### `carKeyboardControl.py` — Real-time car teleoperation

```bash
ros2 run examplePackage carKeyboardControl <carID>
```

| Key | Action |
|-----|--------|
| `↑` / `↓` | Accelerate forward / backward |
| `→` / `←` | Steer right / left |
| `Space` | Brake |
| `Q` | Exit |

Publishes `[throttle, brake, steering]` at 50 Hz with smooth interpolation.

---

### `applyYolo.py` — Real-time object detection

```bash
ros2 run examplePackage yolo_detector <droneID>
```

Subscribes to `<droneID>_camera`, runs YOLOv8 inference on each frame, and displays annotated results in an OpenCV window. ROS2 spin runs in a background thread; the GUI runs in the main thread (required for Qt compatibility).

---

### `cameraReceiver.py` — Dataset collection

```bash
ros2 run examplePackage cameraReceiver <droneID> [output_dir]
```

Subscribes to `<droneID>_camera` and saves each received frame as a numbered `.jpg` file:
```
<output_dir>/frame_000000.jpg
<output_dir>/frame_000001.jpg
...
```

Default output directory: `dataset/<droneID>/images/`

Logs progress every 50 frames.

---

## Checking Active Topics

At any point during the demo, verify active topics:

```bash
ros2 topic list
ros2 topic hz /drone001Lidar_lidar       # Check LiDAR publish rate
ros2 topic echo /car001_GPS              # Print GPS messages
ros2 topic echo /drone003Camera_camera   # Print image message headers
```
