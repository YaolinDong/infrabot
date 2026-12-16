---
sidebar_position: 2
title: ROS 2
---

# ROS 2

The [InfraBot ROS 2 driver v0.2.1](https://github.com/YaolinDong/infrabot-ros2/releases/tag/v0.2.1) controls J1–J7 through ros2_control at 1 kHz. MoveIt 2 plans to the flange (`Link_flange`) by default. Supply a tool profile to plan to the calibrated tool center point (`tool_tcp`).

[Build the Jazzy workspace](https://github.com/YaolinDong/infrabot-ros2/blob/v0.2.1/README.md#build) on Ubuntu 24.04 with C++ SDK v0.2.3 and robot description v0.1.1. If you only need to inspect the URDF, see [View the model](../get-started/view-the-model.md).

## Preview a tool with mock hardware

The [sample profile](https://github.com/YaolinDong/infrabot-ros2/blob/v0.2.1/infrabot_bringup/test/tool_profile.json) puts the TCP at `[100, 20, 3]` mm in the flange frame, rotated 90° about Z. This preview runs locally without a controller.

Open three terminals. In **each terminal**, load the workspace and select the same local ROS domain and profile.

```bash
source ~/infrabot_ws/install/setup.bash
export ROS_DOMAIN_ID=173 ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST
profile="$HOME/infrabot_ws/src/infrabot-ros2/infrabot_bringup/test/tool_profile.json"
```

Run one command per terminal, in order.

```bash title="Terminal 1 · Mock arm"
ros2 launch infrabot_bringup infrabot.launch.py \
  use_mock_hardware:=true launch_rviz:=false tool_profile:="$profile"
```

```bash title="Terminal 2 · Planner"
ros2 launch infrabot_moveit_config move_group.launch.py tool_profile:="$profile"
```

```bash title="Terminal 3 · RViz"
ros2 launch infrabot_moveit_config moveit_rviz.launch.py tool_profile:="$profile"
```

In RViz, select the `arm` group and the `ready` start state. Choose a goal and click **Plan** to preview the trajectory. For a tool with positive mass, the driver also publishes the center of mass frame `tool_com`.

To preview your own tool, use the same exported JSON file in all three terminals. Omit `tool_profile` from all three commands to return to the bare flange. For collision checking, you can add a measured [collision box](https://github.com/YaolinDong/infrabot-ros2/blob/v0.2.1/README.md#optional-tool-profile) to the JSON. The profile alone leaves Gazebo and Isaac Sim physics unchanged.

## Use the active tool on the controller

[Calibrate the tool on the touchscreen](../firmware/touchscreen.md) and [activate its profile](sdk.md). With firmware v0.3.1, the following read-only query prints the active profile as JSON. Replace the example address with your controller IP.

```bash
ros2 run infrabot_hardware read_tool 192.168.0.50
```

:::warning[Hardware bringup enables the arm]
Stop the mock session first. Clear the workspace, connect an independent emergency stop and verify the active tool. Exiting bringup requests a controlled stop and leaves the arm enabled in hold.
:::

For [hardware operation](https://github.com/YaolinDong/infrabot-ros2/blob/v0.2.1/README.md#run), use the same `robot_ip` and `tool_profile:=controller` in bringup, move_group and MoveIt RViz. Each process reads a snapshot at startup. The driver verifies the selected profile during configuration and activation. Stop motion before switching tools, then restart all three processes.

**If you omit `tool_profile`, MoveIt still plans to the flange even when a tool is active on the controller.** Mock bringup and MoveIt with `use_sim_time:=true` reject `tool_profile:=controller`. Use a local JSON file for offline planning.
