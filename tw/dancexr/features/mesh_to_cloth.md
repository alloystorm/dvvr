---
layout: feature
title: "網格轉布料"
locale: zh-TW
---

# 網格轉布料

將角色現有的網格當成布料模擬，保留原本的服裝形狀。要新增一層布料，可使用[布料模擬](cloth_simulation)。要帶動已選取的骨骼鏈，可使用[裙襬物理](skirt_physics)。

## 設定第一件服裝 {#first-garment}

1. 開啟角色的 **Mesh To Cloth**，展開 **Select Mesh**。
2. 依顯示名稱選擇服裝網格。每個網格有獨立的啟用開關與設定。
3. 展開 **Anchor**，選取能固定服裝的蒙皮骨骼，例如裙子的腰部骨骼。
4. 啟用網格並播放動作幅度較小的動作。若服裝掉落，請先檢查固定骨骼，再調高作用力。
5. 測試期間保持 **Gradual Enable** 開啟。模擬會在設定的秒數內逐步套用。

## 模擬範圍與作用力 {#simulation-region-and-forces}

可用每個網格的 **Height Range** 和 **Index Range** 限制模擬範圍。先使用預設值，若只需要網格的某一部分參與模擬，再縮小範圍。網格與固定骨骼設定妥當後，使用共用的 **Particle Properties** 調整重力、阻力、摩擦、風力與碰撞圖層。

要與身體接觸，請設定[身體碰撞體](body_colliders)及適當的碰撞圖層。若布料穿過身體，請檢查碰撞體尺寸。

## 還原原始網格 {#returning-to-the-original-mesh}

關閉該網格的啟用開關，即可停止模擬並還原原本的渲染網格。一次測試一件服裝，有助找出固定骨骼或碰撞設定的問題。可選擇的網格會隨載入的角色變動。

## 設定參考 {#settings-reference}

### 粒子屬性 {#particle-properties}

**Gravity** 設定向下的加速度。**Drag (Air)** 和 **Drag (Underwater)** 分別讓粒子在空氣中及水中減速，**Buoyancy** 調整水下浮力。**Wind** 控制風力與亂流的影響，**Friction** 調整接觸時的滑動程度。碰撞圖層決定哪些物件會互相作用。選擇網格與固定骨骼時先使用預設值，再逐項微調。
