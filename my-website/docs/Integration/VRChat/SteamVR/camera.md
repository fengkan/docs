---
sidebar_position: 30
title: Stream Camera
slug: /vrchat-virtual-camera
---

# Stream Camera

VRChat 窗口默认显示随头部移动的第一人称画面。Stream Camera 可切换至固定的第三人称视角，便于直播或录制。

## 打开 Stream Camera

1. 在 SteamVR 中打开 **Display VR View**。切换至 Stream 模式后，需通过 VR View 查看和操作。
2. 在 Bridge 中点击 **鼠标键盘控制**，按 Q 打开快捷菜单。
3. 打开相机，并将模式切换为 **Stream**。

<video controls width="100%">
  <source src="/vrchat-stream-camera-open.mp4"/>
</video>

## Flying 模式

开启 Flying 模式后，相机可脱离 Avatar 自由移动，适合拍摄第三人称画面。

1. 在 VR View 中，点击相机设置里的 **Flying**。

   <video controls width="100%">
     <source src="/vrchat-stream-camera-flying-on.mp4"/>
   </video>

2. 按 Alt+Tab 切换至 VRChat 窗口，用鼠标和键盘移动相机。

   <video controls width="100%">
     <source src="/vrchat-stream-camera-flying-move.mp4"/>
   </video>

3. 按 Alt+Tab 切换至 Bridge，关闭 Flying 模式，再退出鼠标键盘控制。此时 VRChat 窗口将保持固定视角。

   <video controls width="100%">
     <source src="/vrchat-stream-camera-flying-off.mp4"/>
   </video>

:::tip 提示
先关闭 Flying 模式，再退出鼠标键盘控制。顺序相反时，Stream Camera 可能会随 Avatar 放下手而颠倒。重新进入鼠标键盘控制并按 Q 打开相机设置，即可恢复画面。

<video controls width="100%">
  <source src="/vrchat-stream-camera-flipped.mp4"/>
</video>
:::

## 使用 Bridge 开关 Flying 模式

也可以直接点击 Bridge 中的 **相机飞行** 开关 Flying 模式，无需进入鼠标键盘控制，也不用在 VR View 中操作相机设置。这个按钮通过 OSC 控制 VRChat，使用前请先在 VRChat 中启用 OSC，方法见 [OSC 模式](/vrchat-osc#vrchat-端)。

1. 点击 Bridge 中的 **相机飞行**，按钮高亮表示 Flying 模式已开启。
2. 切换至 VRChat 窗口，用鼠标和键盘调整相机的位置和角度。
3. 调整完成后，切换回 Bridge，再次点击 **相机飞行** 退出 Flying 模式。相机将固定在当前位置，之后在 VRChat 窗口中操作鼠标也不会再改变视角。

<video controls width="100%">
  <source src="/vrchat-stream-camera-flying-bridge.mp4"/>
</video>

## 退出 Stream Camera

<video controls width="100%">
  <source src="/vrchat-stream-camera-close.mp4"/>
</video>
