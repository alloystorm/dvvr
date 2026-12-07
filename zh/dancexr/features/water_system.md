---
layout: release
title: 水系统
locale: zh-CN
---

# 水系统

水面的外观和高度可以在[地面](ground)中设置。角色接触水面时产生的涟漪由[水体交互](water_interaction)控制。

## 设置泳池 {#set-up-a-pool}

1. 打开地面的 **Stage / Pool**，设置表演区的舞台形状和高度。
2. 打开 **Water System** 并启用水面。舞台内的水面选择 **Pool**，河流或海洋选择 **River** 或 **Ocean**。
3. 根据平台和角色的位置调整水面高度，分别从水面上方和下方检查效果。
4. 在地面的水体控件中调整波浪、涟漪和可见距离。
5. 打开各角色的 **Water Interaction**，调整接触水面时的涟漪强度。

程序化舞台的高度也会影响角色和道具的地面位置。如果导入了舞台，请先查看它与程序化平台的高度关系，再更改水位。详见[地面](ground)和[舞台](stages)。

## 角色接触水面时的涟漪 {#actor-ripples}

在 HDRP 中，**Intensity** 控制接触涟漪的振幅，**Body**、**Hands**、**Feet** 分别调整身体各部位的效果。先设较低的强度。要突出脚步产生的涟漪，请调高 **Feet**；要突出手划过的水痕，请调高 **Hands**。请先在场景中设置水面。

角色专用设置请参阅[水体交互](water_interaction)的配置参考。接触涟漪只在 HDRP 中生效。

## 检查水面和涟漪 {#check-the-result}

如果看不到水面，请先确认地面设置中的水面开关和高度。如果水面可见却没有涟漪，请检查角色的涟漪强度和渲染管线。如果水面晃动过于剧烈，可依次降低波浪和接触涟漪的强度来排查。

{% include video id="K3WSqEj7K-4" provider="youtube" %}
{% include video id="kOrp7rESrXQ" provider="youtube" %}
