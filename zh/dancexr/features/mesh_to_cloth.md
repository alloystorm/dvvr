---
layout: feature
title: "网格转布料"
locale: zh-CN
---

# 网格转布料

对角色已有的网格进行布料模拟，保留服装原本的形状。需要添加一层新布料时，请使用[布料模拟](cloth_simulation)。需要驱动选定的骨骼链时，请使用[裙摆物理](skirt_physics)。

## 设置第一件服装 {#first-garment}

1. 打开角色的 **Mesh To Cloth**，展开 **Select Mesh**。
2. 按显示名称选择服装网格。每个网格有独立的启用开关和配置。
3. 展开 **Anchor**，选择用于固定服装的蒙皮骨骼，例如裙子的腰部骨骼。
4. 启用网格并播放一段幅度较小的动作。如果服装掉落，请先检查固定骨骼，再增大作用力。
5. 测试时保持 **Gradual Enable** 开启。模拟会在设定的时间内逐步生效。

## 模拟范围和作用力 {#simulation-region-and-forces}

可以用各网格的 **Height Range** 和 **Index Range** 限制模拟范围。先用默认值，需要仅模拟部分网格时再缩小范围。设置好网格和固定骨骼后，用共用的 **Particle Properties** 调整重力、阻力、摩擦、风力和碰撞层。

要让服装与身体接触，请配置[身体碰撞体](body_colliders)和相应的碰撞层。如果布料穿过身体，请检查碰撞体尺寸。

## 恢复原始网格 {#returning-to-the-original-mesh}

关闭网格的启用开关即可停止模拟，并恢复原始渲染网格。每次测试一件服装，便于排查固定骨骼或碰撞设置。可选网格取决于当前加载的角色。

## 设置参考 {#settings-reference}

### 粒子属性 {#particle-properties}

**Gravity** 设置向下的加速度。**Drag (Air)** 和 **Drag (Underwater)** 分别让粒子在空气和水中减速，**Buoyancy** 调整水下浮力。**Wind** 控制风力与湍流的影响，**Friction** 调整接触时的滑动程度。碰撞层决定哪些物体会相互作用。选择网格和固定骨骼时先用默认值，再逐项调整。
