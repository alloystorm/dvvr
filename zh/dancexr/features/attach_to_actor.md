---
layout: feature
title: 附加到角色
locale: zh-CN
---

# 附加到角色

将所选角色的骨骼附加到另一名角色的骨骼。可用于让一只手跟随搭档的手，或配合另一名角色手持物品的动作。请在需要移动骨骼的角色上设置。

## 让手跟随搭档的手 {#example-follow-a-partners-hand}

1. 加载两名角色，在需要跟随的角色上打开 **Attach To Actor**。
2. 使用 **Select Source Bones** 选择要移动的手部骨骼。
3. 使用 **Actor Select** 选择搭档，再用 **Select Target Bones** 选择对方的手部骨骼。选择单个目标骨骼更便于调整。
4. 启用附加，并用 **Offset** 对齐双手接触的位置。
5. 如果双手朝向不同，请调整 **Rotation**。只需跟随目标位置时，请开启 **Ignore Rotation**。

## 位置、朝向和缩放 {#position-orientation-and-scale}

偏移以附加时的旋转为基准。启用 **Ignore Rotation** 后，系统会忽略目标骨骼的旋转。**Scale** 按 2 的幂次缩放，0 为原始大小、1 为两倍、-1 为一半。只需调整手的位置时，请保留 0。

关闭附加即可释放源骨骼。切换源骨骼后，原来的附加会在下次更新时解除。如果没有动作，请确认目标是已加载的另一名角色，并且包含所选骨骼。

## 相关功能 {#related-tools}

[配饰](accessory)可将道具附加到角色自身。[自由姿势动作](free_pose)可手动调整四肢的位置。
