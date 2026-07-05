# g1tree_humnoid_robot
This is a ROS 2 (Humble) workspace for simulating/visualizing a Unitree G1 humanoid robot. Here's a complete rundown of how to run it.

## Setup (one time)

You need Ubuntu with **ROS 2 Humble** installed (`/opt/ros/humble/setup.bash` must exist). Then install dependencies:

```bash
sudo apt update
sudo apt install -y \
  ros-humble-robot-state-publisher \
  ros-humble-xacro \
  ros-humble-rviz2 \
  ros-humble-tf2-ros \
  ros-humble-nav-msgs
```

Extract and enter the workspace:
```bash
tar -xzf g1_sim_ros2ctrl.tar.gz
cd g1_sim_ros2ctrl
```

## Easiest way — use the wrapper script

```bash
bash run.sh gazebo          # Gazebo + RViz, walking animation (default)
bash run.sh gazebo wave     # Gazebo + RViz, waving animation
bash run.sh sim   walk      # RViz only, no Gazebo
bash run.sh real  192.168.123.161   # real G1 robot at this IP
```

This script auto-builds with colcon, sources everything, installs Gazebo apt packages if missing, and launches — you can run it from anywhere.

## Manual way (build + launch yourself)

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
```

**Simulation only (no Gazebo, just RViz):**
```bash
ros2 launch g1_sim g1_full_sim.launch.py
ros2 launch g1_sim g1_full_sim.launch.py animation_mode:=wave
ros2 launch g1_sim g1_full_sim.launch.py animation_mode:=idle
ros2 launch g1_sim g1_full_sim.launch.py publish_rate:=100.0
```

**Gazebo Classic 11 (with a full "robotics lab" world) + RViz:**
```bash
sudo apt install -y ros-humble-gazebo-ros ros-humble-gazebo-ros-pkgs ros-humble-gazebo-plugins
ros2 launch g1_sim g1_gazebo.launch.py
ros2 launch g1_sim g1_gazebo.launch.py animation_mode:=wave
ros2 launch g1_sim g1_gazebo.launch.py gui:=false        # headless
ros2 launch g1_sim g1_gazebo.launch.py use_rviz:=false   # Gazebo only
```

**Real robot:**
```bash
pip install unitree-sdk2py
ros2 launch g1_sim g1_real.launch.py robot_ip:=192.168.123.161
```
(Falls back to demo animation automatically if the SDK isn't installed.)

## Useful runtime commands

Switch animation mode without restarting:
```bash
ros2 topic pub /g1/animation_mode std_msgs/String "data: wave" --once
ros2 topic pub /g1/animation_mode std_msgs/String "data: walk" --once
ros2 topic pub /g1/animation_mode std_msgs/String "data: idle" --once
```

Live joint values in the terminal:
```bash
ros2 run g1_sim joint_state_monitor
```

Troubleshooting a stuck Gazebo:
```bash
pkill -9 -f gzserver; pkill -9 -f gzclient
```

Note: this needs an actual ROS 2 Humble Linux machine (or a docker image with it) — it won't run as-is in this sandbox since ROS 2 isn't installed here.
