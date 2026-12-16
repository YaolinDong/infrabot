# InfraBot

[English](README.md) · 简体中文

**开源七轴机械臂：达妙 CAN FD 关节电机，STM32H743 控制器。** 1 kHz 关节控制环直接在机械臂控制器上运行，重力补偿、阻抗和导纳控制也在控制器上完成。PC 通过以太网，用 C++ 或 Python SDK 控制机械臂。

[**文档**](https://yaolindong.github.io/infrabot/zh-Hans/) · [演示视频](https://yaolindong.github.io/infrabot/zh-Hans/docs/demos) · [从这里开始](#从这里开始) · [仓库列表](#仓库列表) · [版本兼容](VERSIONS.md#版本兼容) · [安全说明](SAFETY.md)

<p align="center">
  <img src="website/static/img/h7c-photo.jpg" width="480" alt="InfraBot H7C 七轴机械臂实物">
</p>

| 关节 | 电机 | 本体质量 | 控制环 | 关节总线 | 上位机连接 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 7 轴 + 可选夹爪 | 达妙 DM8009P · DM4340P · DM4310 | 4.63 kg | MCU 上 1 kHz | CAN FD，1 / 5 Mbit/s | 以太网 UDP |

> [!NOTE]
> InfraBot 目前由一个人维护。机器人描述包、机械臂机械图纸、控制底板及其外壳、固件、SDK、ROS 2 驱动和 Isaac Sim 仿真仓库均已公开。工作半径、额定负载和重复定位精度尚未实测。

## 特点

- **控制环运行在控制器上。** STM32H743 负责 1 kHz 关节控制、逆运动学、重力补偿，以及关节和笛卡尔两种阻抗与导纳控制。进入重力补偿、阻抗或导纳模式后，不需要 PC 持续发指令。
- **实时和规划两种运动方式。** PC 可以 1 kHz 发送关节或笛卡尔目标，也可以提交 `movej`、`movep` 目标，由控制器插值执行。
- **中英文触摸屏。** 4.3 寸屏显示电机状态、网络设置、柔顺控制参数和机械臂三维视图，每一页都有 STOP 按钮；5 寸屏使用英文界面。
- **工具管理与 TCP。** [固件 0.3.1](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.1) 可保存最多 8 个命名工具。在触摸屏上辨识质量和质心、标定工具中心点（TCP）和方向，用 [SDK 0.2.3](https://github.com/YaolinDong/infrabot-sdk/releases/tag/v0.2.3) 读取、编辑和切换档案。进入 PC 笛卡尔模式时，控制器会校验 TCP。
- **签名 A/B 固件升级。** 通过以太网升级，需要在触摸屏上确认；试启动失败会回到原来的固件，也支持 SWD 恢复。
- **开放的硬件和模型。** 机械臂提供整机 STEP、全部机加工零件的 STEP 和物料清单；控制底板提供可编辑的嘉立创 EDA 工程和 Gerber，外壳提供可直接打印的 STL 和 STEP，URDF 带有辨识得到的惯量和摩擦参数。
- **有监控的停止。** 指令断流、反馈过期、驱动器故障时，机械臂会受控停止，保持使能。仍然必须另外接一个独立接线的硬件急停。使用前请先读[安全说明](SAFETY.md)。

## 演示

<table align="center">
  <tr>
    <td align="center"><a href="website/static/video/gravity-compensation.mp4"><img src="website/static/img/demo/gravity-compensation.webp" width="240" alt="重力补偿"></a><br><sub>重力补偿</sub></td>
    <td align="center"><a href="website/static/video/joint-impedance.mp4"><img src="website/static/img/demo/joint-impedance.webp" width="240" alt="关节阻抗"></a><br><sub>关节阻抗</sub></td>
    <td align="center"><a href="website/static/video/cartesian-impedance.mp4"><img src="website/static/img/demo/cartesian-impedance.webp" width="240" alt="笛卡尔阻抗"></a><br><sub>笛卡尔阻抗</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="website/static/video/joint-admittance.mp4"><img src="website/static/img/demo/joint-admittance.webp" width="240" alt="关节导纳"></a><br><sub>关节导纳</sub></td>
    <td align="center"><a href="website/static/video/cartesian-admittance.mp4"><img src="website/static/img/demo/cartesian-admittance.webp" width="240" alt="笛卡尔导纳"></a><br><sub>笛卡尔导纳</sub></td>
  </tr>
</table>
<p align="center"><sub>每种模式都在控制器上以 1 kHz 运行，不需要 PC 持续发指令。点击动图查看完整视频。</sub></p>

### 屏幕 3D 视图

控制器根据实测关节角绘制机械臂。选择工具后可预览 TCP 坐标轴和质心，当前生效的工具保持不变。

<table align="center">
  <tr>
    <td align="center"><a href="website/static/video/gravity-compensation-screen.mp4"><img src="website/static/img/demo/gravity-compensation-screen.webp" width="240" alt="重力补偿"></a><br><sub>重力补偿</sub></td>
    <td align="center"><a href="website/static/video/joint-impedance-screen.mp4"><img src="website/static/img/demo/joint-impedance-screen.webp" width="240" alt="关节阻抗"></a><br><sub>关节阻抗</sub></td>
  </tr>
</table>

### 触摸屏操作

在运行中的机械臂上逐页操作：机械臂与关节、3D 视图、重力补偿、主菜单，以及笛卡尔阻抗和导纳的参数页。全部页面见下方[触摸屏](#触摸屏)一节。

<table align="center">
  <tr>
    <td align="center"><a href="website/static/video/touchscreen-tour.mp4"><img src="website/static/img/demo/touchscreen-tour.webp" width="400" alt="触摸屏操作（37 秒）"></a><br><sub>触摸屏操作（37 秒）</sub></td>
  </tr>
</table>

## 触摸屏

<table align="center">
  <tr>
    <td align="center"><img src="website/static/img/lcd/zh/menu.png" width="240" alt="主菜单"><br><sub>主菜单</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/arm.png" width="240" alt="机械臂与关节"><br><sub>机械臂与关节</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/3d-view.png" width="240" alt="三维视图"><br><sub>三维视图</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="website/static/img/lcd/zh/gravity.png" width="240" alt="重力补偿"><br><sub>重力补偿</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/joint-impedance.png" width="240" alt="关节阻抗"><br><sub>关节阻抗</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/cartesian-impedance.png" width="240" alt="笛卡尔阻抗"><br><sub>笛卡尔阻抗</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="website/static/img/lcd/zh/joint-admittance.png" width="240" alt="关节导纳"><br><sub>关节导纳</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/cartesian-admittance.png" width="240" alt="笛卡尔导纳"><br><sub>笛卡尔导纳</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/network.png" width="240" alt="网络设置"><br><sub>网络设置</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="website/static/img/lcd/zh/diagnostics.png" width="240" alt="诊断"><br><sub>诊断</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/language.png" width="240" alt="显示语言"><br><sub>显示语言</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/motors.png" width="240" alt="电机参数"><br><sub>电机参数</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="website/static/img/lcd/zh/tool-profile.png" width="240" alt="工具档案"><br><sub>工具档案</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/payload-id.png" width="240" alt="负载辨识"><br><sub>负载辨识</sub></td>
    <td align="center"><img src="website/static/img/lcd/zh/tcp-calibration.png" width="240" alt="四点 TCP 标定"><br><sub>TCP 标定</sub></td>
  </tr>
</table>
<p align="center"><sub>4.3 寸屏的部分页面，也可切换为英文。截图由固件界面代码使用模拟关节和工具数据生成。点击图片查看原尺寸。</sub></p>

## 从这里开始

没有机械臂也可以试用 [Python SDK](https://pypi.org/project/infrabot-sdk/0.2.3/)。在 Linux x86_64（glibc 2.34 或更高版本）上激活 CPython 3.10～3.13 虚拟环境，运行以下命令。

```bash
python -m pip install --upgrade infrabot-sdk==0.2.3
python -c "from infrabot import Robot; print([round(x * 1000, 3) for x in Robot.forward([0.0] * 7)[:3]])"
```

预期输出为 `[53.0, 0.253, 220.675]`，表示七轴零位时的法兰位置，单位为 mm。计算过程不连接控制板。连接后只读查询生效工具的方法见 [SDK 快速上手](https://yaolindong.github.io/infrabot/zh-Hans/docs/software/sdk)。

| 我想要…… | 去这里 |
|---|---|
| 在 RViz 里查看机械臂，或者加载 URDF | [infrabot-description](https://github.com/YaolinDong/infrabot-description) |
| 加工机械臂零件 | [infrabot-hardware](https://github.com/YaolinDong/infrabot-hardware) · [物料清单](https://github.com/YaolinDong/infrabot-hardware/blob/main/README.zh-CN.md#物料清单) |
| 制作控制底板 | [infrabot-pcb-4p3](https://github.com/YaolinDong/infrabot-pcb-4p3) · [装配指南](https://github.com/YaolinDong/infrabot-pcb-4p3/blob/main/docs/assembly.md) |
| 打印控制器外壳 | [infrabot-pcb-4p3-enclosure](https://github.com/YaolinDong/infrabot-pcb-4p3-enclosure) · [S8 装配](https://github.com/YaolinDong/infrabot-pcb-4p3-enclosure/blob/main/simple/README.zh-CN.md) · [C3 装配](https://github.com/YaolinDong/infrabot-pcb-4p3-enclosure/blob/main/deluxe/README.zh-CN.md) |
| 编译并烧录固件 | [infrabot-firmware](https://github.com/YaolinDong/infrabot-firmware) · [编译](https://github.com/YaolinDong/infrabot-firmware/blob/main/docs/build.md) · [烧录](https://github.com/YaolinDong/infrabot-firmware/blob/main/docs/flashing.md) |
| 标定或切换工具 | [触摸屏标定](https://yaolindong.github.io/infrabot/zh-Hans/docs/firmware/touchscreen) · [SDK 工具管理](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/tools.zh-CN.md) |
| 升级已安装 A/B 引导程序的控制板 | [签名固件](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.1) · [中文升级指南](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/firmware-update.zh-CN.md) |
| 用 C++ 或 Python 控制机械臂 | [SDK 中文指南](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/README.zh-CN.md) · [C++ API](https://yaolindong.github.io/infrabot-sdk/zh/0.2.3/cpp/) · [Python API](https://yaolindong.github.io/infrabot-sdk/zh/0.2.3/python/) · [示例说明](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/examples.zh-CN.md) |
| 用 ROS 2 控制机械臂 | [infrabot-ros2](https://github.com/YaolinDong/infrabot-ros2) · [在 MoveIt 2 中使用工具 TCP 规划](https://yaolindong.github.io/infrabot/zh-Hans/docs/software/ros2) |
| 查看哪些版本可以一起使用 | [VERSIONS.md](VERSIONS.md#版本兼容) |
| 安全地操作机械臂 | [SAFETY.md](SAFETY.md) |

## 仓库列表

<!-- repos:start -->
| 仓库 | 内容 | 状态 | 版本 | 许可证 |
|---|---|---|---|---|
| [infrabot-hardware](https://github.com/YaolinDong/infrabot-hardware) | H7C 机械臂的机械图纸：含关节电机的整机 STEP、43 种机加工零件的 STEP，以及带零件预览的物料清单。 | 已发布 | 0.1.0 | CERN-OHL-S-2.0 · MIT · CC-BY-4.0 |
| [infrabot-description](https://github.com/YaolinDong/infrabot-description) | H7C 的 URDF、网格和辨识得到的惯量与摩擦参数，ROS 2 Jazzy 功能包。 | 已发布 | 0.1.1 | Apache-2.0 |
| [infrabot-pcb-4p3-enclosure](https://github.com/YaolinDong/infrabot-pcb-4p3-enclosure) | 4.3 寸控制器的 3D 打印外壳：简单版 S8 为上下壳两件，精装版 C3 带键帽和导光柱。提供 STL 和 STEP。 | 已发布 | S8 · C3 | CERN-OHL-P-2.0 · MIT · CC-BY-4.0 |
| [infrabot-pcb-4p3](https://github.com/YaolinDong/infrabot-pcb-4p3) | STM32H743 核心板和 4.3 寸屏的四层底板：嘉立创 EDA 工程、原理图、Gerber、BOM 和坐标文件。 | 已发布 | R8 | CERN-OHL-P-2.0 · MIT · CC-BY-4.0 |
| [infrabot-firmware](https://github.com/YaolinDong/infrabot-firmware) | STM32H743 固件，支持 1 kHz 关节控制、重力补偿、阻抗与导纳、触摸屏工具标定、TCP 校验和签名 A/B 升级。 | 已发布 | 0.3.1 | Apache-2.0 |
| [infrabot-sdk](https://github.com/YaolinDong/infrabot-sdk) | 基于以太网的 Linux C++17 和 Python SDK，提供工具管理、Qt 控制界面和固件升级工具。可从 PyPI 安装 Python 包。 | 已发布 | 0.2.3 | Apache-2.0 |
| [infrabot-ros2](https://github.com/YaolinDong/infrabot-ros2) | ROS 2 Jazzy 七轴驱动，提供 1 kHz 控制器管理器、关节轨迹控制、模拟硬件和 Gazebo Harmonic 仿真。MoveIt 2 可按法兰或工具 TCP 规划。 | 已发布 | 0.2.1 | Apache-2.0 |
| [infrabot-sim](https://github.com/YaolinDong/infrabot-sim) | H7C 机械臂的 Isaac Sim 仿真，复用描述包模型和 ROS 2 控制器配置。 | 已发布 | 0.1.0 | Apache-2.0 |
| `lerobot-robot-infrabot` | LeRobot 机器人插件，用于遥操作、数据采集和策略部署。 | 计划中 | — | — |
<!-- repos:end -->

## 整体结构

```text
PC：C++ / Python SDK、Qt 界面
 ▲
 │  以太网 UDP：指令向下，遥测和回复向上
 ▼
控制器：底板上的 STM32H743，带触摸屏
        1 kHz 关节控制环 · 运动学 · 重力补偿 · 阻抗 · 导纳
 ▲
 │  CAN FD：驱动指令向下，电机反馈向上
 ▼
关节电机：J1–J2 DM8009P · J3–J4 DM4340P · J5–J7 DM4310 · J8 夹爪
```

所有驱动器只由控制器直接控制。同一时间只有一台 PC 拥有控制权，触摸屏随时可以按 STOP。通信协议带版本号：SDK 连接时先核对控制器的协议主版本，一致后才开始发送指令。哪些版本可以一起使用，见 [VERSIONS.md](VERSIONS.md#版本兼容)。

## 安全

> [!WARNING]
> 这是一台研究用机械臂，不是经过认证的工业机器人或协作机器人。软件限位和受控停止都不会切断驱动器电源。请接一个独立的硬件急停；机械臂使能时，人员不要进入它的运动范围；失能驱动器或断电之前，先把机械臂支撑好。第一次上电前请阅读 [SAFETY.md](SAFETY.md)。

## 参与和反馈

问题请提交到对应的仓库。文档、跨仓库的问题和网站相关的问题提交到本仓库。请写明固件和 SDK 版本、控制底板版本以及复现步骤。安全漏洞请按 [SECURITY.md](SECURITY.md) 私下报告。欢迎贡献代码和翻译，见 [CONTRIBUTING.md](CONTRIBUTING.md)。

如果 InfraBot 对你的工作有帮助，可以按 [CITATION.cff](CITATION.cff) 引用。

## 致谢

特别感谢 [@crystal0-0](https://github.com/crystal0-0) 和 [@xensexyq](https://github.com/xensexyq) 对 InfraBot 项目的支持。

<p>
  <a href="https://github.com/crystal0-0"><img src="https://github.com/crystal0-0.png?size=128" width="64" height="64" alt="@crystal0-0"></a>
  <a href="https://github.com/xensexyq"><img src="https://github.com/xensexyq.png?size=128" width="64" height="64" alt="@xensexyq"></a>
</p>

## 许可证

每个仓库各自声明许可证。软件、固件和机器人描述使用 Apache-2.0；控制底板和外壳的设计文件使用 CERN-OHL-P-2.0，工具使用 MIT，文档和图片使用 CC-BY-4.0。第三方组件保留各自的许可证，详见各仓库的说明。

本仓库（包括网站、文档和图片）使用 [Apache-2.0](LICENSE) 许可证。底板渲染图 `website/static/img/pcb-4p3.png` 来自 [infrabot-pcb-4p3](https://github.com/YaolinDong/infrabot-pcb-4p3)，仍按 CC-BY-4.0 许可。

Copyright © 2026 **YaolinDong（董耀琳）** · [dong1505lin@gmail.com](mailto:dong1505lin@gmail.com)
