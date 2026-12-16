---
sidebar_position: 2
title: 触摸屏
---

# 触摸屏

控制器支持野火 4.3 寸 480×272 和 5 寸 800×480 RGB 电容屏，开机时自动识别接的是哪一块。

<div className="lcd-gallery">
  <figure>
    <img src={require('@site/static/img/lcd/zh/menu.png').default} alt="主菜单" />
    <figcaption>主菜单</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/arm.png').default} alt="机械臂与关节" />
    <figcaption>机械臂与关节</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/3d-view.png').default} alt="三维视图" />
    <figcaption>三维视图</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/gravity.png').default} alt="重力补偿" />
    <figcaption>重力补偿</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/joint-impedance.png').default} alt="关节阻抗" />
    <figcaption>关节阻抗</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/cartesian-impedance.png').default} alt="笛卡尔阻抗" />
    <figcaption>笛卡尔阻抗</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/joint-admittance.png').default} alt="关节导纳" />
    <figcaption>关节导纳</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/cartesian-admittance.png').default} alt="笛卡尔导纳" />
    <figcaption>笛卡尔导纳</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/network.png').default} alt="网络设置" />
    <figcaption>网络设置</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/diagnostics.png').default} alt="诊断" />
    <figcaption>诊断</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/language.png').default} alt="显示语言" />
    <figcaption>显示语言</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/motors.png').default} alt="电机参数" />
    <figcaption>电机参数</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/tool-profile.png').default} alt="工具档案" />
    <figcaption>工具档案</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/payload-id.png').default} alt="负载辨识" />
    <figcaption>负载辨识</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/zh/tcp-calibration.png').default} alt="TCP 标定" />
    <figcaption>TCP 标定</figcaption>
  </figure>
</div>

截图由固件的界面代码和三维渲染程序使用模拟关节和工具数据生成。

## 4.3 寸界面

- **主菜单**有 10 个磁贴：机械臂与关节、三维视图、重力补偿、网络、关节阻抗、笛卡尔阻抗、关节导纳、笛卡尔导纳、诊断、设置。每个磁贴显示实时状态，模式运行中变绿，需要注意时变橙。
- **每页顶栏相同**：返回键、页面标题、控制器状态、一个健康状态词，右上角是 **STOP**。
- **柔顺模式页面**列出该模式的参数，点一行选中，用滑条调节。ENTER 按钮按控制器的实际状态显示颜色：未开启为蓝色，过渡中为琥珀色，运行中为绿色。
- **设置**可以把整个 4.3 寸界面切换为英文或简体中文。只有所有驱动器都失能时，语言才会保存到控制器 Flash。

5 寸屏保持原来的英文标签页布局。

## 工具设置

在[固件 0.3.1](updates.md) 上，4.3 寸屏进入**设置 → 工具**，5 寸屏进入 **SETTINGS**。标定前先核对当前工具名称。点“新建工具”创建档案，或进入“工具库”编辑已有档案。除裸法兰外，最多保存 8 个命名工具。

:::caution[自动运动]
点击**开始辨识**后，机械臂会先到中立位，完成 10 个位姿的双向采样，再经中立位回零。请确认整条路径都有足够空间，尤其注意折叠零位时的工具和线缆。固件不做碰撞检测。按“停止”会取消后续运动，包括自动回零。
:::

- **负载辨识**期间保持工具和夹爪开度不变。控制器按裸臂模型计算重力前馈，从两个方向接近每个位姿。对照工具实测质量和安装方向检查结果。未通过检查的结果可以查看原因，不能保存。
- **TCP 标定**默认使用 4 个不同腕姿对准同一固定点，点对应行采集。可调整至最多 9 点、单独重采或用新姿态独立验点。“TCP 方向”可沿用法兰方向、只教 +Z 或先教 +Z 再教 +X。
- **保存并使用**可在机械臂静止且处于空闲保持或已失能时操作。修改先在内存生效，所有驱动失能后才写入 Flash。待写入提示消失后再关闭控制板电源。

进入**三维视图**可选择已保存的工具，预览 TCP 坐标轴和质心。预览不切换当前生效的工具。详细步骤见[固件标定指南](https://github.com/YaolinDong/infrabot-firmware/blob/v0.3.1/docs/lcd.md#工具负载辨识与-tcp-标定)。

使用 [SDK 0.2.3](../software/sdk.md) 时，可用 `Tool.read_active()` 核对生效档案。SDK 可以编辑、保存和切换工具，负载辨识和 TCP 标定在触摸屏上完成。

## 面板按键和状态灯

底板上 **KEY1** 是 STOP，**KEY2** 按住 1 秒是 RESUME，规则和触摸屏按钮相同。使能和失能只能在触摸屏和 PC 上操作。RGB 状态灯显示当前最严重的状态，例如机械臂没上电时红灯慢闪，PC 运动模式下绿灯常亮。
