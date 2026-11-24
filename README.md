# Smart Assistant and Guidance for Elders (SAGE)

This project is developing an autonomous mobile assistant, to
support elderly users under a home environment.

## Abstract

Our solution of Camera + Audio Beamforming + Radar to traverse the
home is made in mind of a more cost effective solution instead of
relying on LiDAR and multiple Cameras.

Here are the features planning to be added
 - [ ] Traverse home via SLAM
 - [ ] Respond to voice commands
 - [ ] Provide Emergency Support/Help


This project is for *EECS 159A and 159B: Senior Design Project (Capstone)*, for 2026-2027 School Year at UCI


## Dependencies
 - [ROS2 Lyrical](https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html)
     - `ros-dev-tools`
     - `ros-lyrical-desktop`
     - `ros-lyrical-ros-gz`
     - `ros-lyrical-joint-state-publisher`
     - `ros-lyrical-joint-state-publisher-gui`

## Build

1. In order to build the colcon project, go to the `ros` directory to do so:
```sh
$ cd ros/
$ colcon build --symlink-install
```

---

2. When modifying URDF files, run the following commands with 3
   different terminal instances/windows:

**Terminal instance 1:**
```sh
$ cd ros/
$ colcon build --symlink-install
$ ros2 launch sage rsp.launch.py
```

**Terminal Instance 2:**
```sh
$ cd ros/
$ ros2 run joint_state_publisher_gui joint_state_publisher_gui
```

**Terminal Instance 3:**
```sh
$ rviz2
```
