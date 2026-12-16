---
sidebar_position: 3
title: Compatibility
---

# Versions and compatibility

## Recommended H7C versions

[Firmware 0.3.1](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.1) and [SDK 0.2.3](https://github.com/YaolinDong/infrabot-sdk/releases/tag/v0.2.3) use **protocol 1.2**. Install the [Python package](https://pypi.org/project/infrabot-sdk/0.2.3/) or use the C++ release for your platform.

| Firmware | SDK | PC Cartesian modes |
|---|---|---|
| 0.3.1 | 0.2.3 or 0.2.2 | The SDK reads the active tool center point (TCP). The controller checks the transform at RT and NRT mode entry. |
| 0.3.1 | Older clients without the tool check | The controller accepts Cartesian entry only when the TCP coincides with the flange in both position and orientation. |
| 0.3.0 | 0.2.3 or 0.2.2 | The SDK refuses Cartesian entry because this firmware cannot report its active TCP. |

Identify the payload and calibrate the TCP on the controller. Use the [SDK tool guide](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/tools.md) to read, edit and switch saved profiles. After a successful mode switch, use `cartesian_hold()` for the initial target.

:::warning[Cartesian tool frames]
Avoid PC Cartesian control with firmware 0.3.0 and SDK 0.2.1. The SDK computes the initial target at the flange. If the configured TCP has a translation or rotation, entering the mode can cause unintended motion. Update both components before using a custom TCP.
:::

## Offline verification

[infrabot-ros2 v0.2.1](https://github.com/YaolinDong/infrabot-ros2/releases/tag/v0.2.1) pins C++ SDK v0.2.3 and robot description v0.1.1. MoveIt plans to `Link_flange` by default or `tool_tcp` when you supply a tool profile. Reading the active tool from the controller requires protocol 1.2 with `INFRABOT_CAP_TOOL`, available in firmware v0.3.1. Offline checks covered mock hardware, TCP goal planning, the SDK loopback controller and headless Gazebo.

| Date | Firmware | SDK | Protocol | Description | Checks |
|---|---|---|---|---|---|
| 2026-12-16 | 0.3.1 | 0.2.3 | 1.2 | 0.1.1 | Signed IFW verification and 19 host tests, including protocol, tool library and TCP checks |
| — | [0.3.0](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.0) | 0.2.1 | 1.1 | 0.1.1 | Signed IFW verification and 12 host tests |

## Hardware tests

| Date | Arm | Firmware | SDK | ROS 2 | Protocol | Description | Controller |
|---|---|---|---|---|---|---|---|
| 2026-11-28 | H7C | 0.2.0 | 0.2.1 | 0.1.3 | 1.1 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-26 | H7C | 0.2.0 | 0.2.0 | — | 1.1 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-26 | H7C | 0.1.2 | 0.1.4 | — | 1.0 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-24 | H7C | 0.1.1 | 0.1.3 | 0.1.2 | 1.0 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-24 | H7C | 0.1.1 | 0.1.2 | — | 1.0 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |
| 2026-11-23 | H7C | 0.1.0 | 0.1.0 | — | 1.0 | 0.1.0 | Fire H743 Challenger V2 core module; 4.3-inch carrier board R8; optional enclosure S8 or C3 |

ROS 2 is the [infrabot-ros2](https://github.com/YaolinDong/infrabot-ros2) driver run on the arm in that combination; — means the driver was not part of that test.

## Protocol

The firmware repository owns the canonical `protocol.h`. The SDK carries a byte-identical copy, and its tests compare the two.

- When the SDK connects, it asks the controller for its protocol version before it starts the heartbeat or sends any command.
- **Major** versions must match. If they differ, `connect` fails and reports both versions.
- **Minor** versions only add features. Detect optional features with the capability bits reported by the controller.
- Firmware that only answers the older V1 information request is treated as protocol 1.0, and its firmware version is reported as unknown.

## Robot model

The firmware and robot description share the H7C bare-arm model. Since firmware 0.3.0, gravity compensation includes the [active tool](firmware/touchscreen.md) and kinematics use its TCP. Switching tools leaves the URDF unchanged. Refresh any tool snapshot held by a client.
