---
sidebar_position: 30
title: OSC 模式
slug: /vrchat-osc
---

import FbtCalibration from './_fbt-calibration.md';

# OSC 模式

OSC 模式由道乐师通过 OSC 直接将腰部和双脚的位置发送给 VRChat，搭配实体头显和手柄实现全身动捕，无需安装 SteamVR 插件。

:::warning 注意
OSC 模式和混合模式类似，都是用动捕数据补充实体设备的追踪。不过在混合模式下，我们可以对追踪数据进行更全面的处理和优化，全身动捕更加稳定准确。

因此，在电脑上运行 VRChat 时，推荐优先使用[混合模式](/vrchat-hybrid)。在一体机上独立运行 VRChat 时，再使用 OSC 模式。
:::

## 准备

### VRChat 端

1. 长按手柄的菜单键，打开动作菜单（Action Menu）。

   ![](../../img/vrchat-osc-1-action-menu.jpg)

2. 选择 **Options**。

   ![](../../img/vrchat-osc-2-options.jpg)

3. 选择 **OSC**。

   ![](../../img/vrchat-osc-3-osc.jpg)

4. 选择 **Enabled**，打开 OSC。

   ![](../../img/vrchat-osc-4-enabled.jpg)

### 道乐师端

在设置的 **传输** 页中开启 **VRChat OSC**，端口保持默认的 9000，并在 **真人身高** 中填写您的身高。追踪器的位置会按这个身高缩放，与您在 VRChat 中的身体对齐。

![](../../img/mono-stream-vrchat-osc.png)

然后在同一页顶部的 **目标 IP** 中，填写运行 VRChat 的设备 IP。

![](../../img/mono-stream-target-ip.png)

| 目标 IP | 适用的 VRChat 运行方式 |
| --- | --- |
| 电脑 IP | 在电脑上运行，包括通过 Steam Link 等方式串流到头显 |
| 一体机 IP | 在一体机上独立运行 |

## 全身校准

<FbtCalibration />
