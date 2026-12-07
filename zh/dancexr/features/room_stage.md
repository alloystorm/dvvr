---
layout: feature
title: 房间舞台设置
locale: zh-CN
---

# 房间舞台设置

在场景周围以程序化方式创建一间房间。先选择预设，再调整形状和各个表面。如果要创建平台或泳池，请使用地面的 **Stage / Pool** 控件。要导入外部模型，请参阅[舞台](stages)。

## 创建房间 {#build-a-simple-room}

1. 打开 **Room Stage Settings**，选择 **Wood Seamless** 或箱形的 **Glow Box**。
2. 在 **Shape** 中选择 **Box** 或 **Circle**，调整 **Radius** 和 **Height**，为角色留出活动空间。
3. 用 **Offset X** 和 **Offset Z** 将房间对准表演区。**Rotation** 让整个房间绕竖直轴旋转。
4. 分别调整 **Ceiling**、**Walls** 和 **Floor**。**Back** 和 **Edge** 也有各自的表面设置。
5. 确定形状和表面后，再调整[照明](lighting)。如果室内过亮，可以降低天空环境光。

## 形状和外观 {#shape-and-appearance}

用 **Edge Radius** 将边角变圆，用 **Edge Steps** 控制边角细分程度，用 **Gap** 调整表面间距。五个表面各有独立的材质和纹理设置。**Wall Shadow**、**Edge Shadow** 和 **Ceiling Shadow** 可以分别切换相应位置的阴影。

其他预设包括 **Projector Screen Far**、**Projector Screen Near**、**Emissive Screen** 和 **Gloss Circle**。选择预设会同时应用相应的形状和外观。[屏幕](screen)是单独的道具，视频播放由[视频播放器](video_player)控制。

如果需要保留房间和完整布置，请使用[保存场景](save_scene)。

## 表面设置参考 {#settings-reference}

各个表面的详细设置和默认值可以在“配置参考”选项卡中查看。

### 卡通着色器 {#toon-shader}

**Shading** 和 **Shadow** 调整明暗，**Outline** 控制轮廓线粗细，**Ambient** 调整补光。用 **Highlight Area**、**Soft Highlight**、**Shadow Area** 和 **Soft Shadow** 调整亮部与暗部的范围和边缘。**Specular** 和 **Soft Specular** 调整高光反射。在 HDRP 以外的渲染管线中，**Receive Shadow** 控制是否接收其他物体的阴影。

### 特殊着色器 {#special-shader}

在 **Mode** 中选择默认着色器（Off）、玻璃折射（Refraction Thick/Thin）、仅显示轮廓线（Outline）、无光照（Unlit）或实验效果（Experiment）。**Refraction** 控制折射率，**Thickness** 调整薄玻璃的厚度观感。

### 音频可视化 {#audio-visualizer}

在 **Audio Visualizer** 中调整环形图案的布局和纹理。用 **Ring Color**、**Background Color** 和 **Foreground Color** 设置各元素的颜色和发光强度。开启自动更新后，发光会随音乐节拍变化。
