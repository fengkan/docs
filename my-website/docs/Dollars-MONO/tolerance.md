---
unlisted: true
sidebar_position: 110
title: （已过时）动捕容错度
---

# 动捕容错度

:::warning 已过时

自 MONO v.260828 起，相关选项已移除。

本页内容仅适用于旧版本。

:::


容错度的高低直接影响动捕系统的表现，可根据具体使用场景进行调整。

**容错度高：**

系统更容易追踪到目标人物，即使在姿势或位置有一定偏差时也能快速开始追踪。然而，这也可能导致误识别率的增加，例如将背景或非目标物体误认为是目标。

**容错度低：**

系统对目标人物的识别要求更严格，需要长时间正面、稳定地识别后才能开始追踪。这有效降低了误识别率，但可能导致追踪启动时间的延迟，尤其是在目标姿势不稳定或被部分遮挡时。

这种设置适用于对准确性要求更高的场景，例如现场展示、演示或需要避免干扰的公开场合。

您可以在以下视频中看到，同一个视频在不同容错度设置下所产生的动捕结果差异。

<iframe src="//player.bilibili.com/player.html?bvid=BV1s9CPYvEFL&autoplay=0" width="640" height="360" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"> </iframe>



