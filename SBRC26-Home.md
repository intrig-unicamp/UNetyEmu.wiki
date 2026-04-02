[Wiki Documentation Home](Home) > SBRC26 Home

# UNetyEmuROS: A Unity-Based Multi-Vehicle Simulator with Physically-Grounded Dynamics and ROS2 Sensor Integration

> **Paper submitted:** "UNetyEmuROS: A Unity-Based Multi-Vehicle Simulator with Physically-Grounded Dynamics and ROS2 Sensor Integration"  
> **Venue:** SBRC 2026 — Salão de Ferramentas

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![ROS2](https://img.shields.io/badge/ROS2-Humble-green.svg)](https://docs.ros.org/en/humble/)
[![Unity](https://img.shields.io/badge/Unity-2022.3.62f2-black.svg)](https://unity.com/es/releases/editor/whats-new/2022.3.62f2)
[![Platform](https://img.shields.io/badge/Platform-Linux-orange.svg)]()

We present UNetyEmuROS, a Unity-based multi-vehicle simulator that extends our previous work [UNetyEmu](SBRC25-Home) with two key contributions: (i) a physically-grounded dynamics engine featuring per-motor forces, cascaded PID attitude control, and actuator disk energy modeling, where picking up a package physically alters thrust demand, inertia, and battery drain as emergent behavior; and (ii) a modular ROS2 sensor bridge publishing 360-LiDAR, RGB and depth camera, IMU, and GPS as standard sensor msgs topics, each independently attachable to any vehicle. We validate both contributions in an urban scenario with heterogeneous drones and ground vehicles operating concurrently on package delivery tasks, object detection, and teleoperation through ROS.



## Repository

https://github.com/intrig-unicamp/UNetyEmu/



## Wiki Documentation

| Page |
|------|
| [Repository Structure](SBRC26-Repository-Structure) | 
| [Basic Information](SBRC26-Basic-Information) | 
| [Dependencies](SBRC26-Dependencies) | 
| [Installation](SBRC26-Installation) |
| [Minimum Test](SBRC26-Minimum-Test) | 
| [Experiments](SBRC26-Experiments) |
| [System Architecture](SBRC26-System-Architecture) | 
| [ROS2 Interface](SBRC26-ROS2-Interface) | 



## License

Apache License
Version 2.0, January 2004
[http://www.apache.org/licenses/](http://www.apache.org/licenses/)
