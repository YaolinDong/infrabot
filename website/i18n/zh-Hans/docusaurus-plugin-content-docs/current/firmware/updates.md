---
sidebar_position: 3
title: 固件升级
---

# 固件升级

Flash 里有一个常驻 Loader 和 A、B 两个应用槽。发布包（`.ifw`）包含两个槽各自的签名镜像。

1. SDK 的升级工具先在 PC 上校验发布包签名。
2. 通过以太网升级时，控制器在触摸屏上显示来源地址和镜像 ID，必须在 60 秒内点**允许**。拒绝或超时都会在擦写之前取消升级。
3. 控制器写入未使用的槽，并试启动新固件。
4. SDK 确认新固件已经运行。未确认或试启动失败时，会回到原来的固件。

用 CMSIS-DAP 调试器走 SWD 是独立的升级方式，使用同一个签名包，不需要网线和触摸屏。新板或空板需要先用 SWD 烧一次出厂镜像。

**开始写入前**，请可靠支撑机械臂和末端负载，失能全部驱动，物理断开电机动力电源。保持控制板供电。

## 安装[固件 0.3.1](https://github.com/YaolinDong/infrabot-firmware/releases/tag/v0.3.1)

进入 [SDK 0.2.3 源码根目录](https://github.com/YaolinDong/infrabot-sdk/tree/v0.2.3)。`flash-net` 和 `flash-swd` 随 SDK 源码及[独立升级工具包](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/update-kit.zh-CN.md)提供。以下命令通过网络下载签名包并在本机验签，不连接控制板。

```sh
./flash-net --prepare --download v0.3.1
```

已安装配套 v2 A/B 引导程序的控制板，可按 [SDK 中文固件升级指南](https://github.com/YaolinDong/infrabot-sdk/blob/v0.2.3/docs/firmware-update.zh-CN.md)完成安装。重启后用 `./flash-net --probe` 核对已确认的槽位和镜像标识，在设置页核对版本。详见[触摸屏标定](touchscreen.md)和 [SDK 工具管理](../software/sdk.md)。

## 发布者密钥

板子只接受板上 Loader 信任的发布者签名的固件。公钥随固件和 SDK 一起提供。如果要发布自己编译的固件，请生成自己的 Ed25519 密钥，私钥不要放进任何仓库，并给板子烧写用这把公钥编译的 Loader。更换板子信任的发布者需要通过 SWD 操作。
