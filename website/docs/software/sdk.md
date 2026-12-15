---
sidebar_position: 1
title: C++ and Python SDK
---

# C++ and Python SDK

[SDK 0.2.3](https://github.com/YaolinDong/infrabot-sdk/releases/tag/v0.2.3) provides a Linux C++17 library and Python bindings. One `Robot` object handles discovery, telemetry and commands. The Qt control GUI uses the same library.

[SDK guides](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/README.md) · [C++ API](https://yaolindong.github.io/infrabot-sdk/en/0.2.3/cpp/) · [Python API](https://yaolindong.github.io/infrabot-sdk/en/0.2.3/python/) · [Examples](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/examples.md)

## Install and test offline

[PyPI wheels](https://pypi.org/project/infrabot-sdk/0.2.3/) support CPython 3.10–3.13 on Linux x86_64 with glibc 2.34 or newer. Install in a virtual environment.

```bash
python -m pip install --upgrade infrabot-sdk==0.2.3
```

Check the installation and forward kinematics without connecting to a controller.

```python
from importlib.metadata import version
from infrabot import Robot

print(version("infrabot-sdk"))
pose = Robot.forward([0.0] * 7)
print([round(x * 1000, 3) for x in pose[:3]])
```

Expect `0.2.3` and `[53.0, 0.253, 220.675]`. The three numbers are the XYZ position of the bare flange in the base frame, in millimetres, with all seven joints at zero.

For C++, download the Linux tarball or the Ubuntu 22.04 or 24.04 deb package from the [release page](https://github.com/YaolinDong/infrabot-sdk/releases/tag/v0.2.3). The [source build guide](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/README.md#build-from-source) also covers the Qt GUI.

## Read the active tool

Use [firmware 0.3.1](../firmware/updates.md) and put the PC on the controller's subnet. Replace the IP address with your board's address. This query leaves the telemetry receiver in place, sends no heartbeat and enables no drives.

```python
from infrabot import Tool

tool = Tool.read_active("192.168.0.50")
print(tool.name, tool.revision, tool.mass_kg)
print(tool.tcp_m, tool.rpy_rad)
print(tool.flash_pending, tool.flash_failed)
```

Mass is in kilograms. The TCP position is in metres relative to the flange, with roll, pitch and yaw in radians. Pass this snapshot to `Robot.forward_tcp(q, tool)` to compute the TCP pose for given joint angles. `Robot.forward(q)` always returns the bare flange pose.

- Identify the payload and calibrate TCP position and orientation on the [touchscreen](../firmware/touchscreen.md). The SDK can read, add, edit, rename, delete and switch tool profiles.
- On an existing connection, `Tool(robot).params()` returns the applied revision and `params(name)` reads the saved one. After saving with `update()`, check the profile against the mounted tool before calling `switch()` (`switch_tool()` in C++). See the [tool guide](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/tools.md).
- Library edits take effect in RAM first. The controller writes them to flash once all drives are disabled. Before powering off, query again and check that `flash_pending` and `flash_failed` are both `False`.
- The controller checks the TCP when entering a PC Cartesian mode. After the switch succeeds, use `robot.cartesian_hold()` for the initial target.

## Read the controller state

This read-only example disables the heartbeat, prints the firmware version and waits up to half a second for joint positions in radians. `connect()` registers a telemetry receiver. If this PC is already controlling the arm, reuse the existing `Robot` object to avoid redirecting telemetry to a second process.

```python
import time
import infrabot

robot = infrabot.Robot("192.168.0.50")
robot.set_heartbeat(False)
robot.connect()
try:
    print("Firmware", robot.info().firmware)
    for _ in range(50):
        state = robot.state()
        if state.joints.host_time_us:
            print("J1", state.joints.position[0], "rad")
            break
        time.sleep(0.01)
    else:
        raise TimeoutError("No telemetry sample")
finally:
    robot.disconnect()
```

## Timing classes

Every public call is labelled in the headers:

| Class | Examples | Use |
|---|---|---|
| RT | `state`, `servej`, `servep` | Inside a 1 kHz loop; never waits for the controller |
| Non-blocking | `info`, `submit_movej`, `hold_command` | Supervisory code |
| Blocking | `connect`, `servo_on`, `switch_mode`, `movej` | Setup, operator actions and teardown |

Call only RT functions from a 1 kHz loop. The [real-time guide](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/realtime.md) covers host scheduling and latency measurements.

## Compatibility

SDK 0.2.3 uses protocol 1.2 and can connect to older firmware with the same major version. Use the reported capability bits to select features. Parameters and diagnostics require firmware 0.2.0 or later. SDK 0.2.3 refuses PC Cartesian modes on firmware 0.3.0 because it cannot report the active TCP. See [compatibility](../compatibility.md) and the [protocol guide](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/protocol.md).
