---
sidebar_position: 1
title: 选择入口
---

# 选择入口

| 你想要…… | 从这里开始 | 需要的硬件 |
|---|---|---|
| 看看机械臂和它的坐标系 | [查看模型](view-the-model.md) | 不需要 |
| 制作控制器 | [控制底板](../hardware/controller-board.md)，包括打印外壳 | 核心板、屏幕、PCB 打样和贴片；打印外壳需要 3D 打印机 |
| 了解控制器的行为 | [控制模式](../firmware/control-modes.md)和[安全](../safety.md) | 不需要 |
| 编译并烧录固件 | [infrabot-firmware](https://github.com/YaolinDong/infrabot-firmware) · [编译](https://github.com/YaolinDong/infrabot-firmware/blob/main/docs/build.md) · [烧录](https://github.com/YaolinDong/infrabot-firmware/blob/main/docs/flashing.md) | 控制底板；首次烧录需要 CMSIS-DAP 调试器 |
| 安装 Python 包并计算零位法兰位置 | [SDK 离线验证](../software/sdk.md) · [PyPI](https://pypi.org/project/infrabot-sdk/0.2.3/) | 不需要机械臂 |
| 在 RViz 中预览工具 TCP 和规划轨迹 | [ROS 2 与 MoveIt 2](../software/ros2.md) | 不需要机械臂 |
| 标定或切换工具 | [控制板标定](../firmware/touchscreen.md) · [SDK 工具管理](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/tools.zh-CN.md) | 装好的机械臂、工具和控制板 |
| 编程控制机械臂 | [SDK](../software/sdk.md) · [中文使用指南](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/README.zh-CN.md) | 装好的机械臂和控制板 |

:::info[固件发布包]
[升级已安装 A/B 引导程序的控制板](../firmware/updates.md)时，可从 SDK 源码目录运行 `./flash-net --prepare --download v0.3.1`，只下载固件并验签。新板首次安装仍需通过 SWD 完成。
:::
