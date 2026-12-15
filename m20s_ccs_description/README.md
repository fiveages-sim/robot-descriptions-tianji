# Tianji Marvin M20S-CCS Description

Marvin M20S CCS 双臂描述包。

![Marvin M20S CCS](../.images/m20s_ccs.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to m20s_ccs_description --symlink-install
source ~/ros2_ws/install/setup.bash
```

## 2. Visualize

* 双臂（默认，无末端）

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m20s_ccs collider:=simple
```

* 对称末端

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m20s_ccs type:=rg75 collider:=simple
```

* 左右不同末端

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m20s_ccs \
  left_type:=rg75 right_type:=linkerhand_o7 collider:=simple
```

* 单臂

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m20s_ccs type:=left collider:=simple
ros2 launch robot_common_launch manipulator.launch.py robot:=m20s_ccs type:=right collider:=simple
```

| 参数 | 说明 |
|------|------|
| `type:=<ee_key>` | 对称末端，见 [§4](#4-末端执行器) |
| `type:=left` / `right` | **仅**单臂拓扑，不是末端键 |
| `left_type:=… right_type:=…` | 左右不同末端；**不要**再传 `type:=` |
| `collider:=simple` / `convex` | 简化碰撞 / 网格碰撞 |

## 3. Control

* Mock

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=m20s_ccs
ros2 launch ocs2_arm_controller demo.launch.py robot:=m20s_ccs type:=rg75
```

* OCS2 规划

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=m20s_ccs
```

* 真机（默认臂体 RS485 / `marvin`）

```bash
source ~/ros2_ws/install/setup.bash
colcon build --packages-up-to marvin_ros2_control modbus_ros2_control can_ros2_control --symlink-install
source ~/ros2_ws/install/setup.bash

ros2 launch ocs2_arm_controller demo.launch.py robot:=m20s_ccs hardware:=real type:=rg75
ros2 launch ocs2_arm_controller demo.launch.py robot:=m20s_ccs hardware:=real type:=ag2f90_d
ros2 launch ocs2_arm_controller demo.launch.py robot:=m20s_ccs hardware:=real type:=linkerhand_o7
```

* 真机 · 其它总线

```bash
# 臂体场总线 CAN
ros2 launch ocs2_arm_controller demo.launch.py robot:=m20s_ccs hardware:=real type:=rg75 \
  left_ee_drive_type:=tianji_can right_ee_drive_type:=tianji_can

# 外接串口 / SocketCAN
ros2 launch ocs2_arm_controller demo.launch.py robot:=m20s_ccs hardware:=real type:=linkerhand_o7 \
  left_ee_drive_type:=usb right_ee_drive_type:=usb
ros2 launch ocs2_arm_controller demo.launch.py robot:=m20s_ccs hardware:=real type:=linkerhand_o7 \
  left_ee_drive_type:=usb_can right_ee_drive_type:=usb_can
```

## 4. 末端执行器

### 驱动键

| 键 | 物理链路 | 插件 |
|----|----------|------|
| `marvin`（`hardware:=real` 默认） | 臂体 RS485 | [marvin_ros2_control](https://github.com/fiveages-sim/marvin-ros2-control#1-支持的末端执行器) |
| `tianji_can` | 臂体场总线 CAN | 同上 |
| `usb` | 外接串口 / 板载 RS485 | [modbus_ros2_control](https://github.com/fiveages-sim/modbus-ros2-control#1-支持的末端执行器) |
| `usb_can` | 外接 SocketCAN | [can_ros2_control](https://github.com/fiveages-sim/can-ros2-control#1-支持的末端执行器) |

### 支持矩阵

| Type key | 产品 | marvin | tianji_can | usb | usb_can |
|----------|------|:------:|:----------:|:---:|:-------:|
| `rg75` / `rg75_heavy` | Jodell RG75 | ✅ | ✅ | ✅ | — |
| `erg32` | Jodell ERG32（2-DOF） | ✅ | ✅ | — | — |
| `ag2f90` / `ag2f90_d` | ChangingTek AG2F90-D | ✅ | ✅ | ✅ | — |
| `ag2f90_c` / `ag2f90_c_soft` | ChangingTek AG2F90-C | ✅ | ✅ | — | — |
| `ag2f120s` / `ag2f120s_d` | ChangingTek AG2F120S | ✅ | ✅ | — | — |
| `linkerhand_o6` / `linkerhand_l6` / `linkerhand_o7` | LinkerHand | ✅ | ✅ | ✅ | ✅ |
| `ruiyan_h2` | 睿研 H2（RY-H2-W0611） | — | — | — | ✅ |

- H2 使用经典 CAN 1 Mbit/s。双手的电机 ID 均为 1～6，`left_ee_can_interface` 和 `right_ee_can_interface` 应分别连接两条独立总线。
- M20S 使用六孔转接件模型，尚未完成实物装配验证。

## 5. 配置示例

力传感器：`left_ft` / `right_ft` 取 `none`（默认）/ `kwr75_485` / `kwr75_usb`。

```yaml
hardware:
  device_ip: 192.168.10.190
  arm_ctrl_mode: JOINT_IMPEDANCE
  max_joint_speed: 50
  max_joint_acceleration: 30
  usb_left_port: /dev/ttyUSB0
  usb_right_port: /dev/ttyUSB2
```
