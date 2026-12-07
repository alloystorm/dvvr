---
layout: release
title: 水系統
locale: zh-TW
---

# 水系統

水面的外觀與高度可在[地面](ground)中設定。角色碰到水面時產生的漣漪則由[水體互動](water_interaction)控制。

## 設定泳池 {#set-up-a-pool}

1. 開啟地面的 **Stage / Pool**，為表演區設定舞台形狀與高度。
2. 開啟 **Water System** 並啟用水面。舞台範圍內的水面請選 **Pool**，河流或海洋請選 **River** 或 **Ocean**。
3. 依平台和角色的位置調整水面高度，並分別從水面上方和下方查看效果。
4. 在地面的水體控制項中調整波浪、漣漪與可見距離。
5. 開啟各角色的 **Water Interaction**，調整接觸水面時的漣漪強度。

程序化舞台的高度會影響角色與道具的地面位置。若匯入了舞台，請先檢查它與程序化平台的高度關係再調整水位。詳見[地面](ground)與[舞台](stages)。

## 角色接觸水面時的漣漪 {#actor-ripples}

在 HDRP 中，**Intensity** 會縮放接觸漣漪的振幅，**Body**、**Hands**、**Feet** 分別調整各身體部位的效果。先設定較低的強度，想凸顯腳步就調高 **Feet**，想凸顯手部划過的水痕就調整 **Hands**。請先在場景中設定水面。

角色專用的設定請參閱[水體互動](water_interaction)的配置參考。接觸漣漪只在 HDRP 中有效。

## 檢查水面與漣漪 {#check-the-result}

若看不到水面，先確認地面設定中的水面開關與高度。若看得到水面但沒有漣漪，請檢查角色的漣漪強度與渲染管線。若水面晃動太劇烈，請依序降低波浪和接觸漣漪，找出問題來源。

{% include video id="K3WSqEj7K-4" provider="youtube" %}
{% include video id="kOrp7rESrXQ" provider="youtube" %}
