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

## ROS2 Setup

1. [Building the devcontainer in VS Code](https://docs.ros.org/en/lyrical/Developer-Tools/Build/Setup-ROS-2-with-VSCode-and-Docker-Container.html) (build time ~30min.)
 - Go to VS Code, and open the `ros` directory as project root. Make sure `.devcontainer` is located at project root
 - Use `View->Command Palette...` or `Ctrl+Shift+P` to open the command palette. 
   Search for the command `Dev Containers: Reopen in Container` and execute it.
 - Now the Docker Image will run as a remote connection in VS Code


2. Update ROS2 local environments
 - Create a new terminal instance, and run the following to initialize ROS2:
```sh
$ source /opt/ros/lyrical/setup.bash
```

3. Build colcon project, to compile all edits in the `sage` package
```sh
$ colcon build --symlink-install
```

---

### Running rviz2

When modifying URDF files, run the following commands with 3
different terminal instances/windows:

**Terminal instance 1:**
```sh
$ colcon build --symlink-install
$ source install/local_setup.bash
$ ros2 launch sage rsp.launch.py
```

**Terminal Instance 2:**
```sh
$ ros2 run joint_state_publisher_gui joint_state_publisher_gui
```

**Terminal Instance 3:**
```sh
$ ros2 run rviz2 rviz2
```
... then on `rviz2`, open the URDF file with `File->Open Config->` with directory `/home/ws/src/sage/config/view.rviz`

### Running Gazebo

Run this command
```sh
$ gz sim
```
