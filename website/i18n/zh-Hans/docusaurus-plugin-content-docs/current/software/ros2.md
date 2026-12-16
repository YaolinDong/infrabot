---
sidebar_position: 2
title: ROS 2
---

# ROS 2

[InfraBot ROS 2 驱动 v0.2.1](https://github.com/YaolinDong/infrabot-ros2/releases/tag/v0.2.1) 通过 ros2_control 以 1 kHz 控制 J1–J7。MoveIt 2 默认以法兰（`Link_flange`）为规划末端。指定工具档案后，规划末端切换为标定的工具中心点（`tool_tcp`）。

请先在 Ubuntu 24.04 上[构建 Jazzy 工作区](https://github.com/YaolinDong/infrabot-ros2/blob/v0.2.1/README.zh-CN.md#编译)，配套使用 C++ SDK v0.2.3 和机器人描述包 v0.1.1。只需查看 URDF 时，参见[查看模型](../get-started/view-the-model.md)。

## 用模拟硬件预览工具

[示例档案](https://github.com/YaolinDong/infrabot-ros2/blob/v0.2.1/infrabot_bringup/test/tool_profile.json)中的 TCP 位于法兰坐标系的 `[100, 20, 3]` mm 处，绕 Z 轴旋转 90°。预览在本机运行，无需连接控制板。

打开三个终端，**在每个终端**中执行以下命令，加载工作区并使用相同的本地 ROS 域和工具档案。

```bash
source ~/infrabot_ws/install/setup.bash
export ROS_DOMAIN_ID=173 ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST
profile="$HOME/infrabot_ws/src/infrabot-ros2/infrabot_bringup/test/tool_profile.json"
```

再依次启动以下三个进程，每个终端运行一条命令。

```bash title="终端 1 · 模拟机械臂"
ros2 launch infrabot_bringup infrabot.launch.py \
  use_mock_hardware:=true launch_rviz:=false tool_profile:="$profile"
```

```bash title="终端 2 · 规划器"
ros2 launch infrabot_moveit_config move_group.launch.py tool_profile:="$profile"
```

```bash title="终端 3 · RViz"
ros2 launch infrabot_moveit_config moveit_rviz.launch.py tool_profile:="$profile"
```

在 RViz 中选择 `arm` 规划组，将起始状态设为 `ready`。选择目标后点击 **Plan** 预览轨迹。工具质量大于零时，驱动还会发布质心坐标系 `tool_com`。

要预览自己的工具，请在三个终端中使用同一份导出的 JSON 文件。要恢复裸法兰规划，请在三条命令中都省略 `tool_profile`。如需碰撞检查，可在 JSON 中添加实测的[碰撞盒](https://github.com/YaolinDong/infrabot-ros2/blob/v0.2.1/README.zh-CN.md#可选工具档案)。工具档案不会改变 Gazebo 或 Isaac Sim 的物理模型。

## 使用控制板上的生效工具

先在[触摸屏上标定工具](../firmware/touchscreen.md)，再[切换到对应档案](sdk.md)。使用固件 v0.3.1 时，以下只读命令会以 JSON 格式输出当前生效的档案。请将示例 IP 换成控制板的实际地址。

```bash
ros2 run infrabot_hardware read_tool 192.168.0.50
```

:::warning[启动实机驱动会使能机械臂]
先结束模拟会话，清空工作空间，接好独立硬件急停并核对生效工具。退出驱动时会请求受控停止，机械臂保持使能并维持姿态。
:::

按[实机启动说明](https://github.com/YaolinDong/infrabot-ros2/blob/v0.2.1/README.zh-CN.md#运行)连接机械臂。在 bringup、move_group 和 MoveIt RViz 中指定相同的 `robot_ip` 和 `tool_profile:=controller`。每个进程在启动时读取一份快照，驱动在配置和激活时复核所选档案。切换工具前先停止运动，切换后重新启动三个进程。

**省略 `tool_profile` 时，MoveIt 仍按法兰规划，即使控制板已有生效工具。** 模拟硬件和使用 `use_sim_time:=true` 的 MoveIt 会拒绝 `tool_profile:=controller`。离线规划请使用本地 JSON 文件。
