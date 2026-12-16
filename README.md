# InfraBot

English · [简体中文](README.zh-CN.md)

**An open-source seven-axis arm with Damiao CAN FD joints and an STM32H743 controller.** The controller runs the joint loop at 1 kHz on the arm. It also runs gravity compensation, impedance and admittance control. A PC drives it over Ethernet with a C++ or Python SDK.

[**Documentation**](https://yaolindong.github.io/infrabot/) · [Demo videos](https://yaolindong.github.io/infrabot/docs/demos) · [Quick start](#start-here) · [Repositories](#repositories) · [Compatibility](VERSIONS.md) · [Safety](SAFETY.md)

<p align="center">
  <img src="website/static/img/h7c-photo.jpg" width="480" alt="The InfraBot H7C seven-axis arm">
</p>

| Joints | Actuators | Arm mass | Control loop | Joint bus | Host link |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 7 + optional gripper | Damiao DM8009P · DM4340P · DM4310 | 4.63 kg | 1 kHz on the MCU | CAN FD, 1 / 5 Mbit/s | Ethernet UDP |

> [!NOTE]
> InfraBot is maintained by one person. The robot description, arm CAD, controller board and enclosure, firmware, SDK, ROS 2 driver and Isaac Sim integration are public. Reach, payload capacity and repeatability have not yet been measured.

## Highlights

- **Controller runs the control loop.** The STM32H743 runs 1 kHz joint control, inverse kinematics, gravity compensation, joint and Cartesian impedance, and joint and Cartesian admittance. Gravity, impedance and admittance modes keep running without a PC stream.
- **Real-time and planned motion.** The host can stream 1 kHz joint or Cartesian targets, or submit `movej` and `movep` goals that the controller interpolates.
- **Touchscreen in English and Chinese.** The 4.3-inch panel shows drive status, network settings, compliance parameters and a 3D view of the arm, with STOP on every page. The 5-inch panel uses an English layout.
- **Tools and TCP.** [Firmware 0.3.1](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.1) stores up to eight named tools. Use the touchscreen to estimate the payload mass and center of mass, then calibrate the tool center point (TCP) and orientation. [SDK 0.2.3](https://github.com/YaolinDong/infrabot-sdk/releases/tag/v0.2.3) can read, edit and switch profiles. The controller checks the TCP when the PC enters Cartesian mode.
- **Signed A/B firmware updates.** Updates are installed over Ethernet with approval on the touchscreen. A failed trial boot reverts to the previous application. SWD recovery is also supported.
- **Open hardware and models.** The arm ships with an assembly STEP, STEP files for every machined part and a BOM. The carrier board ships with editable EasyEDA sources and Gerbers, and its 3D-printed enclosure with STL and STEP. The URDF includes identified inertia and friction.
- **Supervised stopping.** Stream loss, stale feedback and drive faults bring the arm to a controlled stop in an enabled hold. A separately wired hardware emergency stop is still required. Read the [safety guide](SAFETY.md) first.

## Demos

<table align="center">
  <tr>
    <td align="center"><a href="website/static/video/gravity-compensation.mp4"><img src="website/static/img/demo/gravity-compensation.webp" width="240" alt="Gravity compensation"></a><br><sub>Gravity compensation</sub></td>
    <td align="center"><a href="website/static/video/joint-impedance.mp4"><img src="website/static/img/demo/joint-impedance.webp" width="240" alt="Joint impedance"></a><br><sub>Joint impedance</sub></td>
    <td align="center"><a href="website/static/video/cartesian-impedance.mp4"><img src="website/static/img/demo/cartesian-impedance.webp" width="240" alt="Cartesian impedance"></a><br><sub>Cartesian impedance</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="website/static/video/joint-admittance.mp4"><img src="website/static/img/demo/joint-admittance.webp" width="240" alt="Joint admittance"></a><br><sub>Joint admittance</sub></td>
    <td align="center"><a href="website/static/video/cartesian-admittance.mp4"><img src="website/static/img/demo/cartesian-admittance.webp" width="240" alt="Cartesian admittance"></a><br><sub>Cartesian admittance</sub></td>
  </tr>
</table>
<p align="center"><sub>Each mode runs at 1 kHz on the controller, without a PC command stream. Click a clip for the full video.</sub></p>

### On-screen 3D view

The controller draws the arm from measured joint angles. Select a tool to preview its TCP axes and center of mass without changing the active tool.

<table align="center">
  <tr>
    <td align="center"><a href="website/static/video/gravity-compensation-screen.mp4"><img src="website/static/img/demo/gravity-compensation-screen.webp" width="240" alt="Gravity compensation"></a><br><sub>Gravity compensation</sub></td>
    <td align="center"><a href="website/static/video/joint-impedance-screen.mp4"><img src="website/static/img/demo/joint-impedance-screen.webp" width="240" alt="Joint impedance"></a><br><sub>Joint impedance</sub></td>
  </tr>
</table>

### Touchscreen tour

A walk through the pages on the running arm: arm and joints, 3D view, gravity compensation, the main menu, and the Cartesian impedance and admittance parameters. Every page is shown in the [touchscreen](#touchscreen) section below.

<table align="center">
  <tr>
    <td align="center"><a href="website/static/video/touchscreen-tour.mp4"><img src="website/static/img/demo/touchscreen-tour.webp" width="400" alt="Touchscreen tour (37 s)"></a><br><sub>Touchscreen tour (37 s)</sub></td>
  </tr>
</table>

## Touchscreen

<table align="center">
  <tr>
    <td align="center"><img src="website/static/img/lcd/en/menu.png" width="240" alt="Main menu"><br><sub>Main menu</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/arm.png" width="240" alt="Arm and joints"><br><sub>Arm and joints</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/3d-view.png" width="240" alt="3D view"><br><sub>3D view</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="website/static/img/lcd/en/gravity.png" width="240" alt="Gravity compensation"><br><sub>Gravity compensation</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/joint-impedance.png" width="240" alt="Joint impedance"><br><sub>Joint impedance</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/cartesian-impedance.png" width="240" alt="Cartesian impedance"><br><sub>Cartesian impedance</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="website/static/img/lcd/en/joint-admittance.png" width="240" alt="Joint admittance"><br><sub>Joint admittance</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/cartesian-admittance.png" width="240" alt="Cartesian admittance"><br><sub>Cartesian admittance</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/network.png" width="240" alt="Network settings"><br><sub>Network settings</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="website/static/img/lcd/en/diagnostics.png" width="240" alt="Diagnostics"><br><sub>Diagnostics</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/language.png" width="240" alt="Display language"><br><sub>Display language</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/motors.png" width="240" alt="Motor table"><br><sub>Motor table</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="website/static/img/lcd/en/tool-profile.png" width="240" alt="Tool profile"><br><sub>Tool profile</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/payload-id.png" width="240" alt="Payload identification"><br><sub>Payload identification</sub></td>
    <td align="center"><img src="website/static/img/lcd/en/tcp-calibration.png" width="240" alt="Four-point TCP calibration"><br><sub>TCP calibration</sub></td>
  </tr>
</table>
<p align="center"><sub>Selected 4.3-inch screens, also available in Simplified Chinese. The firmware renders these images with simulated joint and tool data. Click an image for full size.</sub></p>

## Start here

Try the [Python SDK](https://pypi.org/project/infrabot-sdk/0.2.3/) without hardware. In a virtual environment on Linux x86_64 with CPython 3.10–3.13 and glibc 2.34 or newer, run the following commands.

```bash
python -m pip install --upgrade infrabot-sdk==0.2.3
python -c "from infrabot import Robot; print([round(x * 1000, 3) for x in Robot.forward([0.0] * 7)[:3]])"
```

The expected flange position at zero joint angles is `[53.0, 0.253, 220.675]` mm. This calculation runs locally. See the [SDK quick start](https://yaolindong.github.io/infrabot/docs/software/sdk) for a read-only query of the active tool.

| I want to… | Go to |
|---|---|
| See the arm in RViz or load the URDF | [infrabot-description](https://github.com/YaolinDong/infrabot-description) |
| Machine the arm's parts | [infrabot-hardware](https://github.com/YaolinDong/infrabot-hardware) · [BOM](https://github.com/YaolinDong/infrabot-hardware#bill-of-materials) |
| Build the controller board | [infrabot-pcb-4p3](https://github.com/YaolinDong/infrabot-pcb-4p3) · [assembly guide](https://github.com/YaolinDong/infrabot-pcb-4p3/blob/main/docs/assembly.md) |
| Print an enclosure for the controller | [infrabot-pcb-4p3-enclosure](https://github.com/YaolinDong/infrabot-pcb-4p3-enclosure) · [S8 assembly](https://github.com/YaolinDong/infrabot-pcb-4p3-enclosure/blob/main/simple/README.md) · [C3 assembly](https://github.com/YaolinDong/infrabot-pcb-4p3-enclosure/blob/main/deluxe/README.md) |
| Build and flash the firmware | [infrabot-firmware](https://github.com/YaolinDong/infrabot-firmware) · [build](https://github.com/YaolinDong/infrabot-firmware/blob/main/docs/build.md) · [flashing](https://github.com/YaolinDong/infrabot-firmware/blob/main/docs/flashing.md) |
| Calibrate or switch tools | [Touchscreen calibration](https://yaolindong.github.io/infrabot/docs/firmware/touchscreen) · [SDK tool management](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/tools.md) |
| Update an existing A/B controller | [Signed firmware](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.1) · [Update guide](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/firmware-update.md) |
| Program the arm in C++ or Python | [SDK guides](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/README.md) · [C++ API](https://yaolindong.github.io/infrabot-sdk/en/0.2.3/cpp/) · [Python API](https://yaolindong.github.io/infrabot-sdk/en/0.2.3/python/) · [Examples](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/examples.md) |
| Drive the arm from ROS 2 | [infrabot-ros2](https://github.com/YaolinDong/infrabot-ros2) · [Plan with a tool in MoveIt 2](https://yaolindong.github.io/infrabot/docs/software/ros2) |
| Check which versions work together | [VERSIONS.md](VERSIONS.md) |
| Operate the arm safely | [SAFETY.md](SAFETY.md) |

## Repositories

<!-- repos:start -->
| Repository | Contents | Status | Version | License |
|---|---|---|---|---|
| [infrabot-hardware](https://github.com/YaolinDong/infrabot-hardware) | H7C arm mechanical CAD: assembly STEP with the joint motors, STEP files for the 43 machined parts, and a BOM with part previews. | Available | 0.1.0 | CERN-OHL-S-2.0 · MIT · CC-BY-4.0 |
| [infrabot-description](https://github.com/YaolinDong/infrabot-description) | H7C URDF, meshes and identified inertia and friction. ROS 2 Jazzy package. | Available | 0.1.1 | Apache-2.0 |
| [infrabot-pcb-4p3-enclosure](https://github.com/YaolinDong/infrabot-pcb-4p3-enclosure) | 3D-printable enclosures for the 4.3-inch controller: Simple S8 with two shells and Deluxe C3 with keycaps and light pipes. STL and STEP. | Available | S8 · C3 | CERN-OHL-P-2.0 · MIT · CC-BY-4.0 |
| [infrabot-pcb-4p3](https://github.com/YaolinDong/infrabot-pcb-4p3) | Four-layer carrier board for the STM32H743 core module and 4.3-inch panel: EasyEDA project, schematics, Gerbers, BOM and CPL. | Available | R8 | CERN-OHL-P-2.0 · MIT · CC-BY-4.0 |
| [infrabot-firmware](https://github.com/YaolinDong/infrabot-firmware) | STM32H743 firmware with 1 kHz joint control, gravity compensation, impedance and admittance, touchscreen tool calibration, TCP checks and signed A/B updates. | Available | 0.3.1 | Apache-2.0 |
| [infrabot-sdk](https://github.com/YaolinDong/infrabot-sdk) | Linux C++17 and Python SDK for Ethernet control, tool management, a Qt control GUI and firmware updates. Python wheels on PyPI. | Available | 0.2.3 | Apache-2.0 |
| [infrabot-ros2](https://github.com/YaolinDong/infrabot-ros2) | ROS 2 Jazzy driver for J1–J7 with a 1 kHz controller manager, joint trajectory control, mock hardware, MoveIt 2 planning at the flange or tool TCP, and Gazebo Harmonic simulation. | Available | 0.2.1 | Apache-2.0 |
| [infrabot-sim](https://github.com/YaolinDong/infrabot-sim) | Isaac Sim integration for the H7C arm using the description model and ROS 2 controllers. | Available | 0.1.0 | Apache-2.0 |
| `lerobot-robot-infrabot` | LeRobot robot plugin for teleoperation, recording and policy deployment. | Planned | — | — |
<!-- repos:end -->

## How it fits together

```text
PC: C++ / Python SDK, Qt GUI
 ▲
 │  Ethernet UDP: commands down, telemetry and replies up
 ▼
Controller: STM32H743 on the carrier board, with a touch panel
            1 kHz joint loop · kinematics · gravity · impedance · admittance
 ▲
 │  CAN FD: drive commands down, motor feedback up
 ▼
Joint motors: J1–J2 DM8009P · J3–J4 DM4340P · J5–J7 DM4310 · J8 gripper
```

The controller is the single owner of the drives. One PC holds the control lease at a time. The touchscreen can STOP the arm at any time. The wire protocol is versioned: the SDK checks the controller's protocol major version before it starts sending commands. See [VERSIONS.md](VERSIONS.md) for which releases work together.

## Safety

> [!WARNING]
> This is a research arm, not a certified industrial or collaborative robot. Its software limits and controlled stop do not remove drive power. Wire an independent hardware emergency stop. Keep people outside the reach of the arm while it is enabled. Support the arm before you disable the drives or cut power. Read [SAFETY.md](SAFETY.md) before the first power-up.

## Contributing and support

Open an issue in the repository the problem belongs to. Use this repository for documentation, cross-repository questions and the website. Include the firmware and SDK versions, the controller board revision and the steps to reproduce the problem. Report security issues privately as described in [SECURITY.md](SECURITY.md). Contributions and translations are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

If InfraBot helps your work, you can cite it using [CITATION.cff](CITATION.cff).

## Acknowledgments

Special thanks to [@crystal0-0](https://github.com/crystal0-0) and [@xensexyq](https://github.com/xensexyq) for their support of InfraBot.

<p>
  <a href="https://github.com/crystal0-0"><img src="https://github.com/crystal0-0.png?size=128" width="64" height="64" alt="@crystal0-0"></a>
  <a href="https://github.com/xensexyq"><img src="https://github.com/xensexyq.png?size=128" width="64" height="64" alt="@xensexyq"></a>
</p>

## License

Each repository states its own license. Software, firmware and the robot description use Apache-2.0. The carrier board and enclosure designs use CERN-OHL-P-2.0, their tools use MIT, and their documentation and images use CC-BY-4.0. Third-party components keep their original licenses. Each repository lists them in its own notices.

This repository, including its website, documentation and images, is licensed under [Apache-2.0](LICENSE). The carrier board render `website/static/img/pcb-4p3.png` comes from [infrabot-pcb-4p3](https://github.com/YaolinDong/infrabot-pcb-4p3) and stays under CC-BY-4.0.

Copyright © 2026 **YaolinDong (董耀琳)** · [dong1505lin@gmail.com](mailto:dong1505lin@gmail.com)
