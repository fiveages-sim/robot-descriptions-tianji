# Tianji Robots

天机（Tianji / Marvin）机械臂描述包。启动命令见各子包 README。

| | |
|:---:|:---:|
| <img src=".images/m6_srs.png" alt="Marvin M6-SRS" height="240"> | <img src=".images/m6_ccs.png" alt="Marvin M6-CCS" height="240"> |
| **[M6-SRS](m6_srs_description/)** | **[M6-CCS](m6_ccs_description/)** |
| <img src=".images/m20s_ccs.png" alt="Marvin M20S-CCS" height="240"> | <img src=".images/marvin_pro.png" alt="Marvin Pro" height="240"> |
| **[M20S-CCS](m20s_ccs_description/)** | **[Marvin Pro](marvin_pro_description/)** |

## Packages

| Package | `robot:=` | 形态 |
|---------|-----------|------|
| [m6_srs_description](m6_srs_description/) | `m6_srs` | 单臂 |
| [m6_ccs_description](m6_ccs_description/) | `m6_ccs` | 双臂；展台 `variant:=desktop`；真机 Marvin |
| [m6s_lite_ccs_description](m6s_lite_ccs_description/) | `m6s_lite_ccs` | 短行程双臂（仅 tcp） |
| [m20s_ccs_description](m20s_ccs_description/) | `m20s_ccs` | 大行程双臂；真机 Marvin |
| [marvin_pro_description](marvin_pro_description/) | `marvin_pro` | 高立柱 + M6-CCS；默认 `marvin_gripper` |

夹爪包：[`marvin_gripper_description`](../../common/gripper/marvin_gripper_description/)。

## 机械臂与机型

| 机械臂 | 本目录产品 | 整机复用 |
|--------|------------|----------|
| **M6-SRS** | 单臂台架 | — |
| **M6-CCS** | 双臂台架、展台；[Marvin Pro](marvin_pro_description/) | [FiveAges W2](../../humanoid/FiveAges/Gen2/fiveages_w2_description/)、[FiveAges S2](../../humanoid/FiveAges/Gen2/fiveages_s2_description/)、[Agibot G2](../../humanoid/Agibot/agibot_g2_description/)、[Gento Skye](../../humanoid/Gento/gento_skye_description/) |
| **M6S Lite CCS** | 短行程双臂台架 | [Gento Luna](../../humanoid/Gento/gento_luna_description/) |
| **M20S-CCS** | 大行程双臂台架 | — |

M6-CCS 还提供末端解析（`eef_type_resolver` / `eefs`）与 ros2_control 共享宏，供上表整机与 Marvin Pro 复用。M6S Lite 仅复用 `DualArmMount`，臂本体在本包。
