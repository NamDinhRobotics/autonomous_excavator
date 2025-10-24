# ROS-based Autonomous Navigation & Excavation (Excavator)

ROS 1 (Catkin, Noetic) workspace for simulating an excavator with Gazebo + MoveIt, 2D/3D mapping, keyboard teleop, and scripted excavation.

> Upstream: `zggg1p/ROS-based-autonomous-navigation-and-excavation-control-for-excavators`

---

## 1) Platform & Requirements

- **Ubuntu 20.04**
- **ROS Noetic** (ROS 1) + Gazebo Classic
- Python 3

Install core dependencies:

```bash
sudo apt update
sudo apt install -y git build-essential python3 python3-pip python-is-python3   ros-noetic-desktop-full   ros-noetic-ros-control ros-noetic-ros-controllers   ros-noetic-joint-state-publisher-gui   ros-noetic-moveit ros-noetic-moveit-ros-visualization   ros-noetic-pointcloud-to-laserscan ros-noetic-gmapping   ros-noetic-rviz ros-noetic-joint-trajectory-controller
```

Optional (sensors / 3D SLAM):

```bash
sudo apt install -y ros-noetic-velodyne ros-noetic-velodyne-simulator                     ros-noetic-pcl-ros libpcl-dev libeigen3-dev libgtsam-dev
```

---

## 2) Workspace Setup

Create a Catkin workspace and clone packages:

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src

# Clone (or your fork)
git clone https://github.com/zggg1p/ROS-based-autonomous-navigation-and-excavation-control-for-excavators.git

# Ensure packages are directly under ~/catkin_ws/src:
#   pudong, pudong_gazebo, pudong_moveit, mbot_*, controller_manager, ...
# If they are nested, move them up into ~/catkin_ws/src
```

(Optional) add Velodyne and/or LIO-SAM sources if needed:

```bash
# Only if your distro packages are missing or you want latest
# git clone https://github.com/ros-drivers/velodyne.git
# git clone https://github.com/ros-drivers/velodyne_simulator.git
# git clone https://github.com/TixiaoShan/LIO-SAM.git
```

---

## 3) Build

```bash
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src -r -y
catkin_make     # or: catkin build
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

If you see `/usr/bin/env: 'python': No such file or directory`:

```bash
# Convert shebangs to python3 and ensure executables
find src -type f -name "*.py" -exec sed -i '1 s|^#!/usr/bin/env python$|#!/usr/bin/env python3|' {} +
find src -type f -name "*.py" -exec chmod +x {} +
catkin_make && source devel/setup.bash
```

---

## 4) Gazebo Resources (if models/worlds not found)

Add to `~/.bashrc` (adjust paths if different):

```bash
export GAZEBO_MODEL_PATH=~/catkin_ws/src/pudong:~/catkin_ws/src/pudong_gazebo:${GAZEBO_MODEL_PATH}
export GAZEBO_RESOURCE_PATH=~/catkin_ws/src/pudong_gazebo:${GAZEBO_RESOURCE_PATH}
```

Reload:
```bash
source ~/.bashrc
```

---

## 5) Run

> Open each block in a **new terminal** that sourced `~/catkin_ws/devel/setup.bash`.

### A) Mapping (2D SLAM)

Terminal A – spawn sim:
```bash
roslaunch pudong_gazebo model_spawn.launch
```

Terminal B – joints, MoveIt, SLAM viz:
```bash
roslaunch pudong_gazebo joint_state_node.launch
roslaunch pudong_gazebo moveit_excution.launch
roslaunch pudong_gazebo pointcloud_to_laserscan.launch
roslaunch pudong_gazebo rviz_slam.launch
```

Terminal C – helper + gmapping + teleop:
```bash
rosrun pudong_gazebo guding_cswj.py
roslaunch mbot_navigation gmapping.launch
roslaunch mbot_teleop mbot_teleop.launch
```

### B) Navigation Demo

Terminal A:
```bash
roslaunch pudong_gazebo model_spawn.launch
roslaunch pudong_gazebo joint_state_node.launch
roslaunch pudong_gazebo moveit_excution.launch
```

Terminal B:
```bash
rosrun pudong_gazebo guding_cswj.py
roslaunch mbot_navigation nav_cloister_demo.launch
```

### C) Full Simulation with Excavation Scripts

```bash
roslaunch pudong_gazebo model_spawn.launch
roslaunch pudong_gazebo joint_state_node.launch
roslaunch pudong_gazebo moveit_excution.launch
roslaunch mbot_navigation nav_cloister_demo.launch
rosrun pudong_gazebo number_statistic.py
rosrun pudong_gazebo reconstructed_excavator_control.py
```

MATLAB utilities: `pudong_gazebo/scripts/MATLAB`

---

## 6) RViz & MoveIt

If RViz says **moveit_rviz_plugin/MotionPlanning** is missing:

```bash
echo $ROS_DISTRO        # must be noetic
sudo apt install -y ros-noetic-moveit ros-noetic-moveit-ros-visualization
rospack profile
rviz  # Add -> MotionPlanning
```

If RViz shows nothing:
- Set **Fixed Frame** to `base_link`.
- Add **RobotModel** display (uses `/robot_description`).

---

## 7) Controllers & PID

Trajectory controller plugin name must be:

```
joint_trajectory_controller/JointTrajectoryController
```

Install if needed:
```bash
sudo apt install -y ros-noetic-joint-trajectory-controller
```

Provide PID gains for `gazebo_ros_control` (example `pudong_gazebo/config/pid_gains.yaml`):

```yaml
wajueji:
  gazebo_ros_control:
    pid_gains:
      base_to_cheshen: {p: 100.0, i: 0.1, d: 5.0, i_clamp: 5.0}
      # ...repeat for all joints reported in errors...
```

Load in launch:
```xml
<rosparam file="$(find pudong_gazebo)/config/pid_gains.yaml" command="load"/>
```

---

## 8) Common Errors

- **Missing script**: `Cannot locate node ... peijian_move.py`  
  → Ensure `pudong_gazebo/scripts/peijian_move.py` exists, has `#!/usr/bin/env python3`, and is executable, or remove the node from the launch.

- **`/usr/bin/env: 'python': No such file or directory`**  
  → Install `python-is-python3` or switch shebangs to `python3` (see Build).

- **Gazebo can’t find models/worlds**  
  → Set `GAZEBO_MODEL_PATH`/`GAZEBO_RESOURCE_PATH` (see §4).

- **Wrong ROS sourced**  
  → `echo $ROS_DISTRO` must be `noetic`. Re-source Noetic + your workspace.

---

## 9) Useful Commands

```bash
# List controllers and states
rosservice call /controller_manager/list_controllers

# List available controller types (plugins)
rosservice call /controller_manager/list_controller_types

# Check loaded params
rosparam get /wajueji/gazebo_ros_control/pid_gains
rosparam get /wajueji_controller
```

---

## 10) Notes

- This tree targets **ROS 1 Noetic**. Porting to ROS 2 requires `ros2_control`, rviz2, and Gazebo Garden/Ignition equivalents.
- Joint names in `pudong_moveit` must match the URDF in `pudong`/`pudong_gazebo`.

---

## 11) License & Credits

Based on the original repository by **zggg1p**. See upstream for license terms.
