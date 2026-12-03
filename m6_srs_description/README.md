# Tianji Marvin M6-S SRS Description

Marvin M6 SRS 单臂描述包。

![m6_srs](../.images/m6_srs.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to m6_srs_description --symlink-install
source ~/ros2_ws/install/setup.bash
```

## 2. Visualize

* 左臂（默认）

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6_srs collider:=simple
```

* 右臂

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6_srs type:=right collider:=simple
```

## 3. Control

* Mock

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_srs
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_srs type:=right
```

* OCS2 规划

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=m6_srs
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=m6_srs type:=right
```
