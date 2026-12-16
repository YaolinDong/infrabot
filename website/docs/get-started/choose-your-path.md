---
sidebar_position: 1
title: Choose your path
---

# Choose your path

| You want to… | Start with | Hardware needed |
|---|---|---|
| Look at the arm and its frames | [View the model](view-the-model.md) | None |
| Build the controller | [Controller board](../hardware/controller-board.md), including the printed enclosure | Core module, panel, PCB assembly; a 3D printer for the enclosure |
| Learn how the controller behaves | [Control modes](../firmware/control-modes.md) and [Safety](../safety.md) | None |
| Build and flash the firmware | [infrabot-firmware](https://github.com/YaolinDong/infrabot-firmware) · [build](https://github.com/YaolinDong/infrabot-firmware/blob/main/docs/build.md) · [flashing](https://github.com/YaolinDong/infrabot-firmware/blob/main/docs/flashing.md) | Controller board; CMSIS-DAP probe for the first installation |
| Install the Python package and check flange kinematics | [Offline SDK check](../software/sdk.md) · [PyPI](https://pypi.org/project/infrabot-sdk/0.2.3/) | No arm required |
| Preview a tool TCP and a planned trajectory in RViz | [ROS 2 and MoveIt 2](../software/ros2.md) | No arm required |
| Calibrate or switch tools | [Touchscreen calibration](../firmware/touchscreen.md) · [SDK tool guide](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/tools.md) | Assembled arm, tool and controller |
| Program the arm | [SDK](../software/sdk.md) · [SDK guides](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/README.md) | Assembled arm and controller |

:::info[Firmware packages]
Before [updating an A/B controller](../firmware/updates.md), run `./flash-net --prepare --download v0.3.1` from the SDK checkout to download and verify the package without contacting the board. A new board needs initial provisioning over SWD.
:::
