# Tianji Marvin M6-S CCS Description

Marvin M6 CCS 双臂描述包。

![Marvin M6 CCS](../.images/m6_ccs.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to m6_ccs_description --symlink-install
source ~/ros2_ws/install/setup.bash
```

## 2. Visualize

* 双臂（默认，无末端）

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6_ccs collider:=simple
```

* 对称末端

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6_ccs type:=rg75 collider:=simple
```

* 左右不同末端

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6_ccs \
  left_type:=rg75 right_type:=linkerhand_o7 collider:=simple
```

* 展台

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6_ccs \
  variant:=desktop type:=rg75 collider:=simple
```

* 单臂

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6_ccs type:=left collider:=simple
ros2 launch robot_common_launch manipulator.launch.py robot:=m6_ccs type:=right collider:=simple
```

| 参数 | 说明 |
|------|------|
| `type:=<ee_key>` | 对称末端，见 [§4](#4-末端执行器) |
| `type:=left` / `right` | **仅**单臂拓扑，不是末端键 |
| `left_type:=… right_type:=…` | 左右不同末端；**不要**再传 `type:=` |
| `variant:=desktop` | 展台布局，与末端正交 |
| `collider:=simple` / `convex` | 简化碰撞 / 网格碰撞 |

## 3. Control

* Mock

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs type:=rg75
```

* OCS2 规划

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=m6_ccs
```

* 真机（默认臂体 RS485 / `marvin`）

```bash
source ~/ros2_ws/install/setup.bash
colcon build --packages-up-to marvin_ros2_control modbus_ros2_control can_ros2_control --symlink-install
source ~/ros2_ws/install/setup.bash

ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=rg75
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=ag2f90_c
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=erg32
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=inspire_f2
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=theohand_std16a
```

* 真机 · 其它总线

```bash
# 臂体场总线 CAN（仅 freedom_v1 / inspire_f2）
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=inspire_f2 \
  left_ee_drive_type:=tianji_can right_ee_drive_type:=tianji_can

# 外接串口（Modbus；rg75 / ag2f90_d 的外接 RS485 也写 usb）
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=linkerhand_o7 \
  left_ee_drive_type:=usb right_ee_drive_type:=usb
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=rg75 \
  left_ee_drive_type:=usb right_ee_drive_type:=usb

# 外接 SocketCAN
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=linkerhand_l6 \
  left_ee_drive_type:=usb_can right_ee_drive_type:=usb_can

# 舞肌 Hand2（以太网扫描，不写 IP）
ros2 launch ocs2_arm_controller demo.launch.py robot:=m6_ccs hardware:=real type:=wuji_hand2 \
  left_ee_drive_type:=ethernet right_ee_drive_type:=ethernet
```

## 4. 末端执行器

### 驱动键

| 键 | 物理链路 | 插件 |
|----|----------|------|
| `marvin`（`hardware:=real` 默认） | 臂体 RS485 | [marvin_ros2_control](https://github.com/fiveages-sim/marvin-ros2-control#1-支持的末端执行器) |
| `tianji_can` | 臂体场总线 CAN | 同上；仅部分灵巧手 |
| `usb` | 外接串口 / 板载 RS485 | [modbus_ros2_control](https://github.com/fiveages-sim/modbus-ros2-control#1-支持的末端执行器) |
| `usb_can` | 外接 SocketCAN | [can_ros2_control](https://github.com/fiveages-sim/can-ros2-control#1-支持的末端执行器) |
| `ethernet` | 以太网扫描 | `wuji_ros2_control`（仅 `wuji_hand2`） |

### 支持矩阵

| Type key | 产品 | marvin | tianji_can | usb | usb_can | ethernet |
|----------|------|:------:|:----------:|:---:|:-------:|:--------:|
| `rg75` | Jodell RG75-300 | ✅ | — | ✅ | — | — |
| `robotiq85` | Robotiq 2F-85 | ✅ | — | — | — | — |
| `erg32` | Jodell ERG32（2-DOF） | ✅ | — | — | — | — |
| `ag2f90` / `ag2f90_d` | ChangingTek AG2F90-D | ✅ | — | ✅ | — | — |
| `ag2f90_c` / `ag2f90_c_soft` | ChangingTek AG2F90-C | ✅ | — | — | — | — |
| `ag2f120s` / `ag2f120s_d` | ChangingTek AG2F120S | ✅ | — | — | — | — |
| `epgi180` | Eincinx EPGI180 | ✅ | — | — | — | — |
| `marvin_gripper` / `marvin_gripper45` | Marvin 夹爪 | ✅ | — | — | — | — |
| `linkerhand_o6` / `linkerhand_l6` / `linkerhand_o7` | LinkerHand | ✅ | — | ✅ | ✅ | — |
| `ruiyan_h2` | 睿研 H2（RY-H2-W0611） | — | — | — | ✅ | — |
| `freedom_v1` | Freedom V1 | ✅ | ✅ | ✅ | ✅ | — |
| `freedom_v2` | Freedom V2 | ✅ | — | ✅ | — | — |
| `inspire_e2` | Inspire RH56E2 | — | — | ✅ | ✅ | — |
| `inspire_f2` | Inspire RH56F2 | ✅ | ✅ | ✅ | ✅ | — |
| `xhand1` | XHand1 | — | — | ✅ | — | — |
| `theohand_std16a` | TheoHand STD16A | ✅ | — | ✅ | — | — |
| `dh_3_7` | DH-3-7 | — | — | ✅ | — | — |
| `wuji_hand2` | 舞肌 Hand2 | — | — | — | — | ✅ |

- H2 使用经典 CAN 1 Mbit/s。双手的电机 ID 均为 1～6，`left_ee_can_interface` 和 `right_ee_can_interface` 应分别连接两条独立总线。
- M6 使用四孔转接件，当前装配角度下定位销孔未对齐。
- `tianji_can` 仅 **freedom_v1** / **inspire_f2**；其余仍走 `marvin` 或外接。
- 外接 RS485 夹爪仅 **rg75**、**ag2f90_d**（配置键仍写 `usb`）。
- `inspire_e2` 不走 Marvin；现场 Inspire 用 `inspire_f2`。
- `wuji_hand2` 不要在 profile 写设备地址；臂仍 `hardware:=real`。

## 5. 平台与外观

* 展台细节：[m6_ccs_dual_desktop.md](../docs/m6_ccs_dual_desktop.md)
* 臂外观：`skin:=fiveages_w2` / `agibot_g2`，可选 `variant:=sinopec`

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=m6_ccs \
  collider:=simple skin:=fiveages_w2 variant:=sinopec
```

`robot.local.yaml` 示例：

```yaml
platform:
  variant: desktop
defaults:
  end_effectors:
    type: rg75
  ft:
    type: kwr75_485
  tcp_offset:
    xyz: "0 0 0"
    rpy: "0 0 ${PI/2}"
hardware:
  device_ip: 192.168.10.190
  arm_ctrl_mode: JOINT_IMPEDANCE
  max_joint_speed: 50
  max_joint_acceleration: 30
  usb_left_port: /dev/ttyUSB0
  usb_right_port: /dev/ttyUSB2
```
