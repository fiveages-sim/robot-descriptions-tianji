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

### 力传感器（KWR75）

FT 由 `xacro/ros2_control/ft_sensor_systems.xacro` 的 `side_ft_sensor_system` 宏导出为
`left_ft_sensor` / `right_ft_sensor`（`type="sensor"`）。传输方式换成什么都不改这两个名字，
所以控制器和 broadcaster 只需要一份配置。

**读取帧率取 250 Hz，不是 500**。宏参数 `rw_rate:=250` 是这个 sensor 组的读写周期上限：

- 读取路径已改成「后台线程持续排空串口 + 缓存最新帧」，`read()` 只做一次无锁 memcpy
  （~µs 量级），不占用实时环时间 —— 提高频率不会把 RT 环拖慢；
- 但**采样率由物理链路决定**：28 字节帧 @115200 8N1 = 2.431 ms/帧 → 最高 **411 Hz**，
  链路本身到不了 500 Hz。取 250 Hz 能保证每一拍都有新帧，同时把这路在实时环里的调用
  次数减半；
- 若将来把 `baudrate` 提到 460800 / 921600，再把 `rw_rate` 同步提高。

**`frame_id` 用 `*_tcp` 而不是 `*_eef`**。KWR75 的原点在腕部/TCP，而 `*_eef` 是工具
尖端；力臂原点选错会让力矩分量带上固定偏差，负载平衡（重力/质心辨识）要更久才收敛，
表现为「刚上电那几秒力矩读数一直在爬」。`config/ros2_control/common.yaml` 里
broadcaster 的 `frame_id` 与 `xacro/ros2_control/marvin_hardware.xacro` 里的
`left_ft_frame_id` / `right_ft_frame_id` 保持同一取值，改一处要两处一起改。

### 柔顺控制参数：`config/ros2_control/compliance.yaml`

`COMPLIANCE`（`fsm_command=5`）的参数放在 `config/ros2_control/compliance.yaml`，由独立的
`robot_common_launch` 包（`robot-descriptions-common` 仓库）在配置链里 `common.yaml`
之后、主配置之前叠加，优先级 **`common` < `compliance` < 主配置**。没有这个文件的机型
加载逻辑自动跳过，行为不变。

m6_ccs 是 14 关节分体双臂、**没有腰部**，所以文件里只有 `ocs2_arm_controller:` 一段
（`ocs2_wbc_controller` 的全身参数在 `w2_description` 那边）。文件按控制律分段，每段都
带该参数的由来与失效条件：

| 段 | 内容 |
|----|------|
| 力控接近 | 两段式：`\|F\|<contact_eps` 时匀速接近，超过后切导纳；接近速度 2 mm/s |
| 轴选择与目标力 | `compliance_task_selection_left/right` + `compliance_force_setpoint_left/right` |
| 位控轴 `S=0` | `v = K/(1+D)·Δx + I` |
| 力控轴 `S=1` | `v = (F_err + I·leak)/D`，再经 `vel_lpf` 低通；`\|F_err\|<deadband` 输出 0 防重力残差漂移 |
| 速度与位移限幅 | 进 QP/DLS 前的 `v_des` 与行程上限 |
| 逆解 | `qdot = J⁺_DLS · v` |
| 自碰撞 | 距离梯度进逆解 + 兜底转 HOLD |
| 力信号与零力校准 | `wrench_lpf_alpha`、清零周期与持续时间 |
| 遥操作与坐标系 | `compliance_teleop_base_frame` 等 |

护栏参数已收敛为 2 项，接近速度 2 mm/s。

**自碰撞要留意 collider 的选择**：`compliance_collision_*` 这组参数只在
`selfCollision.collisionLinkPairs` 有配置时才有意义。而 `collider:=convex`（默认，BVH
网格）单对网格-网格实测约 **70 ms**（即使两者相距 1.6 m），在 500 Hz 环路里根本不可用
—— 用于规划/力控的 launch 请显式传 `collider:=simple`（圆柱，整次检测约 5 µs）。
`compliance_collision_max_pairs` / `_budget_us` 只是兜底，不能替代这个选择。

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
| `linkerhand_o6` / `l6` / `o7` | LinkerHand | ✅ | — | ✅ | ✅ | — |
| `freedom_v1` | Freedom V1 | ✅ | ✅ | ✅ | ✅ | — |
| `freedom_v2` | Freedom V2 | ✅ | — | ✅ | — | — |
| `inspire_e2` | Inspire RH56E2 | — | — | ✅ | ✅ | — |
| `inspire_f2` | Inspire RH56F2 | ✅ | ✅ | ✅ | ✅ | — |
| `xhand1` | XHand1 | — | — | ✅ | — | — |
| `theohand_std16a` | TheoHand STD16A | ✅ | — | ✅ | — | — |
| `dh_3_7` | DH-3-7 | — | — | ✅ | — | — |
| `wuji_hand2` | 舞肌 Hand2 | — | — | — | — | ✅ |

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
