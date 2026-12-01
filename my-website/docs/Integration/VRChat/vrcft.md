---
sidebar_position: 40
title: 面部捕捉（VRCFaceTracking）
slug: /vrchat-vrcft
---

# 面部捕捉（VRCFaceTracking）

通过 [VRCFaceTracking](https://docs.vrcft.io/)（以下简称 VRCFT），可以用道乐师 MONO 或 SAYA 的面捕数据，驱动 VRChat 中 Avatar 的表情。道乐师以 Live Link for Face 方式发送面捕数据，VRCFT 接收后通过 OSC 传给 VRChat。

## 准备

### VRCFaceTracking 端

1. 安装 VRCFT v5.0 或以上版本。
2. 打开 VRCFT 的 **Module Registry** 页，选择 **Live Link** 模块，点击 **Install** 安装。

![](../../img/2026_11_25_20_10_03-D.png)

### 道乐师端

在设置中开启 **Live Link for Face**，IP 填写运行 VRCFT 的电脑的 IP 地址，端口保持默认的 11111。

### VRChat 端

启用 OSC，方法见 [OSC 模式](/vrchat-osc#vrchat-端)。

## 开始使用

1. 启动 VRCFT。
2. 在道乐师产品中开始面捕。VRCFT 启动后，需要在 180 秒内收到数据，否则模块会停止等待。
3. 在 VRChat 中换上支持面部捕捉的 Avatar，即可看到表情随面部变化。
