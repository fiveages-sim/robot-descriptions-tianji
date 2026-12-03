# Tianji Marvin M6S Lite CCS Description

更短行程的 Marvin CCS 双臂（节长 0.264 m）。第一期仅 tcp，不含末端执行器。

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to m6s_lite_ccs_description --symlink-install
source ~/ros2_ws/install/setup.bash
```

## 2. Visualize

* 双臂（默认）

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6s_lite_ccs collider:=simple
```

* 单臂

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6s_lite_ccs type:=left collider:=simple
ros2 launch robot_common_launch manipulator.launch.py robot:=m6s_lite_ccs type:=right collider:=simple
```

| 参数 | 说明 |
|------|------|
| `type:=left` / `right` | 单臂拓扑 |
| `collider:=simple` / `convex` | 简化碰撞 / 网格碰撞 |

## 3. Control

* Mock

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6s_lite_ccs
```

* OCS2 规划

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=m6s_lite_ccs
```
