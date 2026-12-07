---
layout: feature
title: 面部控制
locale: zh-CN
---

# 面部控制

调整所选角色的表情。可用的控件取决于模型自身的面部骨架。PMX 模型的表情也可以通过[变形列表](morph_list)调整。

## 手动设置表情 {#set-a-manual-expression}

打开角色的 **Facial Control**。调整嘴形时，先关闭 **Use Lip Sync**，再逐一调整嘴部、眉毛或眼皮的滑块。嘴部控件包括 A/I/U/E/O、各种笑容和愁容。眉毛控件可以调出抬眉、压眉、担忧和生气的表情。眼皮控件包括眨眼、单眼眨眼和眯眼。

比较表情时，将调整过的滑块恢复到中立值。如果数值在播放时被改回，请查看其他影响表情的功能，例如当前加载的动作、[逼真的动作](lifelike_motions)或口型同步。

## 随音频驱动嘴部动作 {#audio-driven-mouth-movement}

**Use Lip Sync** 会根据正在播放的音频更新 A/I/U/E/O 嘴形。请先确认手动控件可以带动嘴部，再开启此功能。如果动作不明显，请先检查音频播放和面部映射，再提高表情强度。

## XPS 专用控件 {#xps-specific-controls}

在 XPS 模型中，**Disable** 会关闭 XPS 面部动画。**Eyelid Extent**、**Mouth Extent** 和 **Eyebrow Extent** 分别调整眼皮、嘴部和眉毛的动作幅度。如果闭合过度或面部变形，请降低相应数值。

详细说明请参阅[骨骼映射工具](bone_mapper)和[口型同步](lipsync)。
