# Versions and compatibility

English · [简体中文](#版本兼容)

InfraBot releases are versioned per repository. This page lists which versions work together. The controller and the SDK share one wire protocol. The firmware repository owns the canonical `protocol.h`, and the SDK carries a byte-identical copy that its tests compare.

## Recommended H7C versions

[Firmware 0.3.1](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.1) and [SDK 0.2.3](https://github.com/YaolinDong/infrabot-sdk/releases/tag/v0.2.3) use **protocol 1.2**. Install the [Python package](https://pypi.org/project/infrabot-sdk/0.2.3/) or use the C++ release for your platform.

| Firmware | SDK | PC Cartesian modes |
|---|---|---|
| 0.3.1 | 0.2.3 or 0.2.2 | The SDK reads the active tool center point (TCP). The controller checks the transform at RT and NRT mode entry. |
| 0.3.1 | Older clients without the tool check | The controller accepts Cartesian entry only when the TCP coincides with the flange in both position and orientation. |
| 0.3.0 | 0.2.3 or 0.2.2 | The SDK refuses Cartesian entry because this firmware cannot report its active TCP. |

Identify the payload and calibrate the TCP on the controller. Use the [SDK tool guide](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/tools.md) to read, edit and switch saved profiles. After a successful mode switch, use `cartesian_hold()` for the initial target.

> [!WARNING]
> Avoid PC Cartesian control with firmware 0.3.0 and SDK 0.2.1. The SDK computes the initial target at the flange. If the configured TCP has a translation or rotation, entering the mode can cause unintended motion. Update both components before using a custom TCP.

## Offline verification

[infrabot-ros2 v0.2.1](https://github.com/YaolinDong/infrabot-ros2/releases/tag/v0.2.1) pins C++ SDK v0.2.3 and robot description v0.1.1. MoveIt plans to `Link_flange` by default or `tool_tcp` when you supply a tool profile. Reading the active tool from the controller requires protocol 1.2 with `INFRABOT_CAP_TOOL`, available in firmware v0.3.1. Offline checks covered mock hardware, TCP goal planning, the SDK loopback controller and headless Gazebo.

| Date | Firmware | SDK | Protocol | Description | Checks |
|---|---|---|---|---|---|
| 2026-12-16 | 0.3.1 | 0.2.3 | 1.2 | 0.1.1 | Signed IFW verification and 19 host tests, including protocol, tool library and TCP checks |
| — | [0.3.0](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.0) | 0.2.1 | 1.1 | 0.1.1 | Signed IFW verification and 12 host tests |

## Tested versions

The following combinations were tested on an H7C arm.

| Date | Arm | Firmware | SDK | ROS 2 | Protocol | Description | Controller |
|---|---|---|---|---|---|---|---|
| 2026-11-28 | H7C | 0.2.0 | 0.2.1 | 0.1.3 | 1.1 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-26 | H7C | 0.2.0 | 0.2.0 | — | 1.1 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-26 | H7C | 0.1.2 | 0.1.4 | — | 1.0 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-24 | H7C | 0.1.1 | 0.1.3 | 0.1.2 | 1.0 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-24 | H7C | 0.1.1 | 0.1.2 | — | 1.0 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-23 | H7C | 0.1.0 | 0.1.0 | — | 1.0 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |

ROS 2 is the [infrabot-ros2](https://github.com/YaolinDong/infrabot-ros2) driver run on the arm in that combination; — means the driver was not part of that test.

## Protocol rules

- When the SDK connects, it asks the controller for its protocol version before it starts the heartbeat or sends any command.
- **Major** versions must match. If they differ, `connect` fails and reports both versions.
- **Minor** versions only add features. Use the capability bits reported by the controller to detect optional features.
- Firmware that only answers the older V1 information request is treated as protocol 1.0 with an unknown firmware version.

## Robot model

The firmware and the [robot description](https://github.com/YaolinDong/infrabot-description) share the H7C bare-arm model. Joint friction is identified separately. Since firmware 0.3.0, gravity compensation includes the applied tool's mass and center of mass, and kinematics use its TCP. Changing the applied profile leaves the URDF unchanged. Refresh any tool snapshot held by a client.

---

## 版本兼容

InfraBot 的各个仓库独立发布版本。控制器和 SDK 共用一套通信协议。固件仓库维护 `protocol.h`，SDK 测试会逐字节比对随附的副本。

### H7C 推荐版本

[固件 0.3.1](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.1) 与 [SDK 0.2.3](https://github.com/YaolinDong/infrabot-sdk/releases/tag/v0.2.3) 使用**协议 1.2**。可通过 [PyPI](https://pypi.org/project/infrabot-sdk/0.2.3/) 安装 Python 包，或下载对应平台的 C++ 发布包。

| 固件 | SDK | PC 笛卡尔模式 |
|---|---|---|
| 0.3.1 | 0.2.3 或 0.2.2 | SDK 读取生效的工具中心点（TCP）。进入 RT 和 NRT 模式时，控制器校验工具坐标变换。 |
| 0.3.1 | 不支持工具校验的旧客户端 | 仅当 TCP 与法兰的位置和方向完全一致时，控制器才允许进入笛卡尔模式。 |
| 0.3.0 | 0.2.3 或 0.2.2 | 固件无法报告生效的 TCP，SDK 会拒绝进入笛卡尔模式。 |

在控制板上完成负载辨识和 TCP 标定，再按 [SDK 工具管理指南](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/tools.zh-CN.md)读取、编辑和切换已保存的档案。成功切换到笛卡尔模式后，用 `cartesian_hold()` 获取初始目标。

> [!WARNING]
> 请避免用固件 0.3.0 和 SDK 0.2.1 的组合进行 PC 笛卡尔控制。该版 SDK 按法兰计算初始目标。如果 TCP 有平移或旋转偏移，进入模式时可能发生意外运动。使用自定义 TCP 前请同时升级固件和 SDK。

### 离线验证

[infrabot-ros2 v0.2.1](https://github.com/YaolinDong/infrabot-ros2/releases/tag/v0.2.1) 固定使用 C++ SDK v0.2.3 和机器人描述包 v0.1.1。MoveIt 默认以 `Link_flange` 为规划末端，指定工具档案后改用 `tool_tcp`。读取控制板上的生效工具需要协议 1.2 和 `INFRABOT_CAP_TOOL` 能力位，固件 v0.3.1 已支持。离线验证覆盖模拟硬件、TCP 目标规划、SDK 回环读取和无界面 Gazebo 仿真。

| 日期 | 固件 | SDK | 协议 | 描述包 | 检查范围 |
|---|---|---|---|---|---|
| 2026-12-16 | 0.3.1 | 0.2.3 | 1.2 | 0.1.1 | 签名固件包验签和 19 项主机测试，覆盖协议、工具库、TCP 等 |
| — | [0.3.0](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.0) | 0.2.1 | 1.1 | 0.1.1 | 签名固件包验签和 12 项主机测试 |

### 测试过的版本组合

以下组合在 H7C 实机上测试过。

| 日期 | 机械臂 | 固件 | SDK | ROS 2 | 协议 | 描述包 | 控制器 |
|---|---|---|---|---|---|---|---|
| 2026-11-28 | H7C | 0.2.0 | 0.2.1 | 0.1.3 | 1.1 | 0.1.0 | 野火 H743 挑战者 V2 核心板；4.3 寸底板 R8；可选外壳 S8 或 C3 |
| 2026-11-26 | H7C | 0.2.0 | 0.2.0 | — | 1.1 | 0.1.0 | 野火 H743 挑战者 V2 核心板；4.3 寸底板 R8；可选外壳 S8 或 C3 |
| 2026-11-26 | H7C | 0.1.2 | 0.1.4 | — | 1.0 | 0.1.0 | 野火 H743 挑战者 V2 核心板；4.3 寸底板 R8；可选外壳 S8 或 C3 |
| 2026-11-24 | H7C | 0.1.1 | 0.1.3 | 0.1.2 | 1.0 | 0.1.0 | 野火 H743 挑战者 V2 核心板；4.3 寸底板 R8；可选外壳 S8 或 C3 |
| 2026-11-24 | H7C | 0.1.1 | 0.1.2 | — | 1.0 | 0.1.0 | 野火 H743 挑战者 V2 核心板；4.3 寸底板 R8；可选外壳 S8 或 C3 |
| 2026-11-23 | H7C | 0.1.0 | 0.1.0 | — | 1.0 | 0.1.0 | 野火 H743 挑战者 V2 核心板；4.3 寸底板 R8；可选外壳 S8 或 C3 |

ROS 2 列是该组合在机械臂上实际运行过的 [infrabot-ros2](https://github.com/YaolinDong/infrabot-ros2) 驱动版本；— 表示那次测试没有用驱动。

### 协议规则

- SDK 连接时先向控制器查询协议版本，然后才启动心跳、发送指令。
- **主版本**必须一致；不一致时 `connect` 失败，并报告两边的版本。
- **次版本**只增加功能。可选功能按控制器报告的能力位判断。
- 只支持旧 V1 信息请求的固件，按协议 1.0 处理，固件版本显示为未知。

### 机器人模型

固件和[机器人描述包](https://github.com/YaolinDong/infrabot-description)共用 H7C 裸臂模型，关节摩擦参数单独辨识。从固件 0.3.0 起，板端重力补偿会计入生效工具的质量和质心，运动学会使用该工具的 TCP。在控制板上切换工具不会修改 URDF。如果客户端缓存了工具快照，切换后请重新读取。
