---
sidebar_position: 1
title: C++ / Python SDK
---

# C++ / Python SDK

[SDK 0.2.3](https://github.com/YaolinDong/infrabot-sdk/releases/tag/v0.2.3) 提供 Linux C++17 库和 Python 绑定。一个 `Robot` 对象负责握手、遥测和指令。Qt 控制界面使用同一套接口。

[中文使用指南](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/README.zh-CN.md) · [C++ API](https://yaolindong.github.io/infrabot-sdk/zh/0.2.3/cpp/) · [Python API](https://yaolindong.github.io/infrabot-sdk/zh/0.2.3/python/) · [示例说明](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/examples.zh-CN.md)

## 安装与离线验证

在 Linux x86_64 上，CPython 3.10～3.13 和 glibc 2.34 或更高版本可直接使用 [PyPI 预编译包](https://pypi.org/project/infrabot-sdk/0.2.3/)。建议在虚拟环境中安装。

```bash
python -m pip install --upgrade infrabot-sdk==0.2.3
```

用以下代码检查安装和正运动学。计算在本机完成，无需连接控制板。

```python
from importlib.metadata import version
from infrabot import Robot

print(version("infrabot-sdk"))
pose = Robot.forward([0.0] * 7)
print([round(x * 1000, 3) for x in pose[:3]])
```

预期输出为 `0.2.3` 和 `[53.0, 0.253, 220.675]`。三个数表示七轴零位时裸法兰在基座坐标系中的 XYZ，单位为 mm。

C++ 用户可从[发布页](https://github.com/YaolinDong/infrabot-sdk/releases/tag/v0.2.3)下载 Linux 压缩包或 Ubuntu 22.04、24.04 的 deb 包。Qt 界面与[源码构建步骤](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/README.zh-CN.md#从源码构建)见 SDK 仓库。

## 查询生效工具

配套使用[固件 0.3.1](../firmware/updates.md)。电脑与控制板应在同一子网。按实际配置替换 IP。以下查询不注册遥测接收端，不发送心跳，也不使能驱动。

```python
from infrabot import Tool

tool = Tool.read_active("192.168.0.50")
print(tool.name, tool.revision, tool.mass_kg)
print(tool.tcp_m, tool.rpy_rad)
print(tool.flash_pending, tool.flash_failed)
```

质量单位为 kg。TCP 位置以法兰为参考，单位为 m，姿态为 roll、pitch、yaw（rad）。将工具快照传给 `Robot.forward_tcp(q, tool)` 可求给定关节角下的 TCP 位姿。`Robot.forward(q)` 始终返回裸法兰位姿。

- 在[触摸屏](../firmware/touchscreen.md)上辨识负载、标定 TCP 位置和方向。SDK 可查询、新增、编辑、改名、删除和切换工具档案。
- 在已有连接上，`Tool(robot).params()` 返回生效版本，`params(name)` 返回已保存版本。用 `update()` 保存后，核对档案与实物，再用 `switch()` 启用（C++ 为 `switch_tool()`）。详见[工具管理指南](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/tools.zh-CN.md)。
- 工具库修改先在 RAM 生效，全部驱动失能后写入 Flash。关闭控制板电源前，请重新查询并确认 `flash_pending` 和 `flash_failed` 均为 `False`。
- 进入 PC 笛卡尔模式时，控制器会校验 TCP。切换成功后用 `robot.cartesian_hold()` 获取初始目标。

## 读取控制器状态

下面的只读示例会关闭心跳，打印固件版本，并最多等待半秒读取关节位置（rad）。`connect()` 会注册遥测接收端。如果这台电脑已在控制机械臂，请复用原来的 `Robot` 对象，避免第二个程序接走遥测。

```python
import time
import infrabot

robot = infrabot.Robot("192.168.0.50")
robot.set_heartbeat(False)
robot.connect()
try:
    print("固件", robot.info().firmware)
    for _ in range(50):
        state = robot.state()
        if state.joints.host_time_us:
            print("J1", state.joints.position[0], "rad")
            break
        time.sleep(0.01)
    else:
        raise TimeoutError("未收到遥测")
finally:
    robot.disconnect()
```

## 时序分类

头文件里每个公开函数都标明了类别：

| 类别 | 例子 | 用在哪里 |
|---|---|---|
| 实时（RT） | `state`、`servej`、`servep` | 1 kHz 循环里，不等待控制器回复 |
| 非阻塞 | `info`、`submit_movej`、`hold_command` | 监控和调度代码 |
| 阻塞 | `connect`、`servo_on`、`switch_mode`、`movej` | 初始化、操作员操作和收尾 |

1 kHz 循环里只调用实时函数。降低主机调度延迟的方法见[实时循环指南](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/realtime.zh-CN.md)。

## 兼容性

SDK 0.2.3 使用协议 1.2，可连接主版本相同的旧固件。能用哪些功能取决于控制器报告的能力位。参数服务和诊断查询需要固件 0.2.0 或更高版本。固件 0.3.0 无法报告生效 TCP，SDK 0.2.3 会拒绝进入 PC 笛卡尔模式。详见[版本兼容](../compatibility.md)和[协议说明](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/protocol.zh-CN.md)。
