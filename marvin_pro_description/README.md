# Marvin Pro Description

高立柱固定基座 + 双臂 M6-CCS。默认末端 `marvin_gripper`。

![Marvin Pro](../.images/marvin_pro.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to marvin_pro_description --symlink-install
source ~/ros2_ws/install/setup.bash
```

## 2. Visualize

* 默认（直板 Marvin 夹爪）

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=marvin_pro collider:=simple
```

* 其它末端

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=marvin_pro type:=marvin_gripper45 collider:=simple
ros2 launch robot_common_launch manipulator.launch.py robot:=marvin_pro type:=rg75 collider:=simple
ros2 launch robot_common_launch manipulator.launch.py robot:=marvin_pro \
  left_type:=marvin_gripper right_type:=rg75 collider:=simple
```

* 仅高立柱底座

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=marvin_pro type:=body
ros2 launch robot_common_launch component.launch.py robot:=marvin_pro type:=body xacro_isaac:=false
```

| 参数 | 说明 |
|------|------|
| `type:=<ee_key>` | 对称末端；键名同 [m6_ccs §4](../m6_ccs_description/README.md#4-末端执行器) |
| `left_type:=… right_type:=…` | 左右不同末端；**不要**再传 `type:=` |
| `type:=body`（仅 component） | 只要立柱，不要双臂 |
| `xacro_isaac:=true` | 藏头部相机网格（Isaac 导入） |
| `collider:=simple` / `convex` | 简化碰撞 / 网格碰撞 |

## 3. Control

* Mock

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=marvin_pro
```

* OCS2 规划

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=marvin_pro
```

真机与末端驱动见 [m6_ccs README](../m6_ccs_description/README.md#3-control)。
