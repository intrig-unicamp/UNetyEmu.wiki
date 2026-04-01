[Wiki Documentation Home](Home) > [SBRC26 Home](SBRC26-Home) > System Architecture

This page describes the technical architecture of UNetyEmuROS. For the full academic description, refer to the paper submitted to SBRC 2026.

---

## Overview

All UNetyEmuROS vehicles share the same **three-level modular architecture**. The design principle is that a minimal `prefab` contains only the physical body. All behavioral (dynamics) and sensing capabilities are added as independent `MonoBehaviour` C# components that can be attached, removed, or swapped without modifying any other part of the vehicle.

```
Vehicle Prefab
├── Layer 1 — Motor Physics        (DroneDynamics.cs / CarDynamics.cs)
├── Layer 2 — Stabilization/Control (DroneStabilizationController.cs)
├── Layer 3 — Trajectory/Planning   (DronePositionVelocityController.cs, DroneWaypointFollower.cs, DroneMissionPlanner.cs)
├── Sensors (attach any combination)
│   ├── LidarROS.cs
│   ├── RGBCameraROS.cs
│   ├── DepthCamera.cs
│   ├── IMUROS.cs
│   └── GPSROS.cs
└── Subscribers (attach any combination)
    ├── MissionReceiver.cs
    ├── WaypointReceiver.cs
    ├── MoveDroneROS.cs
    └── MoveCarROS.cs
```

---

## Drone Flight Dynamics — Three-Layer Architecture

### Layer 1 — Motor Physics (`DroneDynamics.cs`)

The base layer. In contrast to UNetyEmu, which applied aggregate forces and torques to the drone's center of mass, UNetyEmuROS calculates and applies **individual forces per motor** directly to Unity's `Rigidbody` via PhysX in each `FixedUpdate` cycle.

Each physics step performs five operations:

1. **Total mass calculation** — including payload attached via `FixedJoint`
2. **Quadratic aerodynamic drag** — `F_drag = -C_q · v · |v|`
3. **Motor mixing** — distributes throttle, pitch, roll, yaw inputs across 4 motors
4. **Cross-coupling compensation** — corrects parasitic torques during combined yaw + pitch/roll maneuvers
5. **Tilt-angle limiting** — applies a restoring torque if tilt exceeds the configured maximum

#### Motor Mixing Algorithm

Total thrust from normalized throttle τ ∈ [−1, 1]:

```
F_total = clamp((τ + 1) / 2, 0, 1) · F'_max
```

where `F'_max` is the maximum force per motor. Per-motor forces for an X-configuration quadrotor:

```
F̃_FL = 1 - pitch + roll - yaw
F̃_FR = 1 - pitch - roll + yaw
F̃_BR = 1 + pitch - roll - yaw
F̃_BL = 1 + pitch + roll + yaw
```

Forces are applied **at the exact 3D position of each motor** via `AddForceAtPosition`. PhysX computes the resulting attitude torques automatically from the lever arm — no explicit torque equations needed.

#### Payload-Aware Mass

A `FixedJoint` (managed by `AttachObject.cs`) rigidly couples the package `Rigidbody` to the drone. The total mass is detected automatically each step:

```
m_total = m_drone + m_package
```

If `m_package > m_max`, the motors are disabled. **No controller parameters are modified** — changes in thrust demand, rotational inertia, and power consumption emerge from Newton's laws.

---

### Layer 2 — Stabilization/Control (`DroneStabilizationController.cs`)

Three independent controllers running at the PhysX cycle frequency:

| Axis | Controller | Controlled variable | Output |
|------|-----------|---------------------|--------|
| Altitude | PID + tilt compensation | Vertical speed (m/s) | `throttle` ∈ [−1, 1] |
| Pitch | Rate-PD | Pitch angle (°) | `pitch` ∈ [−1, 1] |
| Roll | Rate-PD | Roll angle (°) | `roll` ∈ [−1, 1] |
| Yaw | P (proportional) | Yaw rate (°/s) | `yaw` ∈ [−1, 1] |

**Tilt compensation:** when the drone is tilted, only a fraction of its thrust acts vertically. The altitude PID divides its output by `cos(tilt_angle)` to maintain altitude during lateral maneuvers.

**Bumpless transfer:** when the controller is enabled at runtime (e.g., switching from manual to autonomous mode), it synchronizes targets with the current drone state to prevent abrupt control transients.

---

### Layer 3 — Trajectory and Planning

#### Position Controller (`DronePositionVelocityController.cs`)

A three-loop cascaded PID architecture:

```
Altitude:    altitude error → P → desired vertical speed → PID → throttle command
Horizontal:  position error → PID_pos → desired velocity → PID_vel → desired acceleration → tilt model → pitch/roll commands
```

The **tilt-to-acceleration model** converts desired horizontal acceleration into pitch/roll commands:
```
pitch_desired = atan(a_forward / g)
roll_desired  = atan(a_lateral / g)
```

#### Waypoint Follower (`DroneWaypointFollower.cs`)

Implements the **Pure Pursuit** path tracking algorithm. Instead of commanding the drone toward each discrete waypoint, a *virtual target* advances along the planned path ahead of the drone by a configurable look-ahead distance. This produces smooth, continuous trajectories.

- The look-ahead distance shrinks linearly during final approach to prevent overshoot
- Cruise, climb, and descent speeds per waypoint are interpolated along the active segment
- Final descent segments are handled directly (Pure Pursuit disabled) to prevent the virtual target from projecting below the landing surface

#### Mission Planner (`DroneMissionPlanner.cs`)

Sequences mission steps via a finite-state machine:

| Step type | Requires waypoints | Effect |
|-----------|-------------------|--------|
| `Takeoff` | Yes | Climbs to the waypoint altitude |
| `Cruise` | Yes | Follows waypoints via Pure Pursuit |
| `Landing` | Yes | Descends to the waypoint position |
| `PickingUpPackage` | No | Triggers gripping arm, attaches payload |
| `DeliveringPackage` | No | Opens gripping arm, releases payload |
| `BatteryRecharge` | No | Waits until battery reaches target level |
| `Idle` | No | Holds current position |

A ROS2 node can load a complete mission at runtime using `LoadMission()` (via `MissionReceiver.cs`) or set individual position targets using `SetTarget()` (via `WaypointReceiver.cs`).

---

### Payload Attachment (`AttachObject.cs` + `DronePickUpPackage.cs`)

`AttachObject.cs` manages the physical coupling: a `FixedJoint` is created between the drone and package `Rigidbody` objects, making the package mass a physical part of the system.

`DronePickUpPackage.cs` animates the mechanical gripping arm: five groups of articulated supports (front-left, front-right, back-left, back-right, end supports) close and open using linear interpolation over a configurable duration.

---

### Energy Model (`DroneEnergyConsumption.cs`)

Power consumption per motor is derived from **Actuator Disk Theory**:

```
P_i = F_i^(3/2) / (sqrt(2 · ρ · A) · η)
P_total = sum(P_i) + P_0
```

Where ρ is air density, A = π·r² is the rotor disk area, η is motor efficiency, and P_0 is constant idle power (avionics, sensors, ESCs).

The P ∝ F^(3/2) relation is superlinear: a 25% mass increase (e.g., 2-kg package on an 8-kg drone) produces a 40% increase in hover power consumption. This asymmetry between loaded outbound and unloaded return trips is directly observable in the telemetry CSV logs.

Battery state and estimated remaining flight time are published per vehicle and written to individual CSV files via `SaveDroneLogs.cs`.

---

## ROS2 Communication Bridge

The bridge uses two components maintained by Unity Technologies:

- **ROS-TCP-Connector** — installed inside the Unity project; handles serialization of ROS2 message types in C#
- **ROS-TCP-Endpoint** — a ROS2 node compiled in the workspace; runs on the Linux host and acts as the TCP server

Once the endpoint is running, all topics published by Unity appear immediately in `ros2 topic list` and are visualizable in RViz2 without additional configuration.

The connection address and port are configured in Unity's `ROSConnectionPrefab` Inspector:
- Default IP: `127.0.0.1` (localhost)
- Default port: `10000`

For the full topic reference, see [ROS2 Interface](SBRC26-ROS2-Interface).

---

## Coordinate System Conventions

| System | Handedness | Up axis | Forward axis |
|--------|-----------|---------|-------------|
| Unity | Left-handed | Y | Z |
| ROS2 | Right-handed | Z | X |

Conversions applied in the sensor publishers:

**LiDAR point cloud:**
```
(x_ROS, y_ROS, z_ROS) = (z_Unity, -x_Unity, y_Unity)
```

**Camera images:**  
Unity stores textures with origin at bottom-left; ROS2 expects origin at top-left. A vertical flip is applied before serialization:
```
I'[y, x] = I[(H-1-y), x]
```

**GPS:**
```
(x_Unity, z_Unity, y_Unity) → (longitude, latitude, altitude)
```
