---
layout: release
title: 自动舞蹈
locale: zh-CN
toc: true
---

# 自动舞蹈

自动舞蹈通过曲线和姿势生成动作，可以配合音乐节奏，也可以随音量变化。无需加载 VMD 舞蹈文件。三代生成器各有独立的设置。

| 生成器 | 适用场景 | 主要控件 |
|---|---|---|
| 自动舞蹈 | 使用初代的动作风格 | Extent、Curve、Motion Per Beat、手部姿势和上半身动作 |
| 自动舞蹈 2 | 使用不同动作，并直接调整音频响应 | Extent、动作速度、Audio Sensitivity、Audio Threshold、Body Twist |
| [自动舞蹈 3](autodance3) | 按选定模式播放动作，并设置角色姿势 | Motion、Anchoring、Actor Pose |

从程序化动作列表中选择生成器，播放音频并确认[音乐同步](music_timing)。在所选动作的设置中调整生成的动作，在角色的动作设置中调整姿势。

## 初代自动舞蹈 {#auto-dance-1}

**Extent** 控制动作幅度，**Legs Open** 和 **Lower** 控制站姿。**Curve** 调整动作曲线，**Motion Per Beat** 设置动作与节拍的关系。**Upper Body Motion** 调整上半身动作的幅度，**Use Loudness For** 启用随音量变化的动作。

可以分别设置左右手姿势，也可以使用对称设置。从较小的动作幅度和中立站姿开始，逐步放大动作并检查脚的位置和服装的物理效果。如果动作跟不上节拍，请先校准音乐节奏。

## 自动舞蹈 2 {#auto-dance-2}

第二代提供 **Extent**、动作速度、**Audio Sensitivity**、**Audio Threshold** 和 **Body Twist**。可以关闭 **Audio Sensitivity** 的音频响应，比较原始动作和随音乐变化的效果。

如果对音乐反应太弱，可以提高灵敏度。如果安静段落触发了多余动作，可以调整阈值。**Lower** 和左右手姿势可调整角色的站姿。每次只调整一个控件，便于分辨姿势和音频响应的变化。

## 比较生成器 {#keeping-a-setup-usable}

用相同的角色和音乐进行比较。各代的默认姿势和动作幅度不同。有关按模式和姿势编排动作的步骤，请参阅[自动舞蹈 3](autodance3)。
