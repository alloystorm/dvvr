---
layout: release
title: T台动作
locale: zh-CN
toc: true
---

# T台动作

走秀动作是随音乐节奏循环播放的程序化步态。从程序化动作列表中选择它并播放音乐，确认[音乐同步](music_timing)后再调整步幅、臀部动作和姿势。

## 调整步幅和脚部动作 {#shape-the-stride}

先用 **Distance** 调整腿部摆动角度，再用 **Step Height** 设置抬脚高度。**Step Rise** 小于 0.5 时，脚较早到达最高点，大于 0.5 时则较晚。**Step Shape** 改变抬脚轨迹，**Curve** 为负值时，动作会在脚支撑身体的中段放慢。

用 **Stance Knee** 调整支撑腿的膝盖，用 **Toe Off** 调整蹬地动作，再用 **Heel Strike** 调整落脚前的脚跟角度。每次调整后，请查看完整的步态循环。

## 姿势和上半身 {#posture-and-upper-body}

**Swing** 和 **Twist** 控制臀部的摆动和扭转。**Torso Swing** 和 **Torso Twist** 设置这些动作传递到胸部的程度。**Lean** 控制胸部倾斜，**Head Follow** 控制头部跟随躯干转动的程度。**Head Follow** 为 0 时，头部会保持在世界坐标中的朝向。

最后设置手部姿势。双臂需要对称时，开启 **Hands Symmetrical**。先确认腿部动作自然，再微调臀部和躯干。

## 故障排查 {#troubleshooting}

鞋子穿过地面时，请检查 **Heel**、抬脚高度和[脚部调整](feet_adjustment)。如果腿部扭曲或向错误方向弯曲，请检查骨骼映射和[角色故障排查](troubleshooting)。要停止走秀，请切换到[待机动作](idle_motion)或其他动作。
