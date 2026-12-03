# ROS 2 Differential Drive Robot – SLAM & Nav2

## Overview
Differential drive robot simulation using ROS 2 Humble and Gazebo, with SLAM mapping, localization, and autonomous navigation using Nav2.

## Technologies
- Ubuntu 22.04
- ROS2 Humble
- Gazebo Harmonic

## Build
```bash
cd ~/new_ws
colcon build
source install/setup.bash
```

## Simulation
```bash
ros2 launch my_bot launch_sim.launch.py
```

## SLAM Mapping
```bash
ros2 launch my_bot online_async_launch.py
```

## Autonomous Navigation
```bash
ros2 launch my_bot navigation_launch.py
```
