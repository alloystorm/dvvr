---
layout: release
title: 待机动作
locale: zh-CN
toc: true
---

# 待机动作

待机动作会让角色在休息姿势中转移重心，并做出细微的肢体动作。角色暂时不跳舞时，可以分配这个程序化动作。要给其他动作叠加眨眼、呼吸和视线变化，请使用[逼真的动作](lifelike_motions)。

## 设置待机姿势 {#make-a-resting-pose}

1. 选择 **Idle Motion** 并打开角色的动作设置。
2. 选择 **Stand**、**Sit** 或 **On Floor**。这些预设也会更改手部姿势和站姿，请在当前模型上确认效果。
3. 调整手部姿势，以及 **Lift** 和 **Hip Bend**，设置身体高度和髋部弯曲幅度。
4. 启用 **Shifting** 让角色转移重心。**Shift Interval** 设置间隔，**Random** 让重心转移方式有所变化。
5. 对比 **Micro Twist** 和 **Head Turn** 开启与关闭时的效果，选择适合画面的动作量。

要保持静止，请关闭相应的动作开关。要让角色跳舞，请分配其他动作。要直接拖动四肢或固定脚的位置，请使用[自由姿势动作](free_pose)。

## 观众角色 {#spectators}

观众角色还可使用 **Follow Actor**、**Min Distance**、**Follow Speed**、**Walking** 和 **Turn To Speaker**。要让观众留在原位，请先关闭行走和跟随。开启所需行为后，再检查与其他角色之间的间距。走秀的步幅在[走秀动作](catwalk)中设置。

## 检查模型 {#check-the-model}

如果待机姿势弯曲得不自然，请检查[骨骼映射工具](bone_mapper)和[角色故障排查](troubleshooting)。如果脚浮在空中或陷入地面，请先检查角色高度和[脚部调整](feet_adjustment)，再添加更多待机动作。
