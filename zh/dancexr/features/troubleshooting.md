---
layout: feature
title: 故障排除
locale: zh-CN
---

# 故障排除

修正特定角色的骨架绑定和动作问题。如果文件缺失、加载失败或特定平台上出现问题，请参阅[常规故障排查](../troubleshooting)。骨架识别有误时，先检查[骨骼映射工具](bone_mapper)。

## 逐项检查设置 {#diagnose-one-change-at-a-time}

用能复现问题的短动作测试，每次只调整一个设置，并对比同一帧。这些设置可以补偿模型与动作之间的差异。模型缺少骨骼时，需要另行修复模型。

| 症状 | 可尝试的控件 | 检查重点 |
|---|---|---|
| 手臂或腿部关节扭曲 | 启用 **Twist Correction**，再调整 **Upper Arm Twist**、**Lower Arm Twist** 或 **Leg Twist** | 问题关节是否改善，其他肢体是否正常 |
| 肘部弯曲方向不对 | **Elbow Axis** | 多帧画面中的弯曲方向 |
| 手的大小不合适 | **Hand Scale** | 从 1 开始小幅调整 |
| BVH 的拇指动作过大 | **BVH Thumb Motion** | 问题片段中的拇指动作 |
| 颈部或头部旋转过多 | **Limit Neck Rotation**、**Limit Head Rotation** | 动作和视线是否仍然自然 |
| 身体旋转需要带动中心骨骼 | **Apply Body Rotation To Center** | 臀部和躯干的旋转是否传递到中心骨骼 |

## 物理重置和兼容性 {#physics-reset-and-compatibility}

重置物理时，**Reset Transition** 会让角色从标准姿势逐步过渡到动作姿势，给服装和头发留出稳定的时间。**Leg Pose During Reset** 控制重置时的腿部姿势。如果重置后服装或头发的位置不自然，可调整这些设置。

**Skip Kinematic Updates** 会跳过未受动画驱动的运动学骨骼。如果开启后其他部位无法跟随姿势，请恢复原设置。**Ignore Diffuse Color** 会影响材质着色。

导入动作的缩放和 IK 请使用[动作设置](motion_settings)，接地和脚部滑动可通过[脚部调整](feet_adjustment)处理。
