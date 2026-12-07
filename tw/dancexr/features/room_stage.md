---
layout: feature
title: 房間舞台設定
locale: zh-TW
---

# 房間舞台設定

在場景周圍以程序化方式建立一間房間。先選擇預設，再調整外形與各個表面。如果要建立平台或泳池，請使用地面的 **Stage / Pool** 控制項。要匯入外部模型，請參閱[舞台](stages)。

## 建立房間 {#build-a-simple-room}

1. 開啟 **Room Stage Settings**，選擇 **Wood Seamless** 或箱形的 **Glow Box**。
2. 在 **Shape** 中選擇 **Box** 或 **Circle**，調整 **Radius** 和 **Height**，為角色留出活動空間。
3. 用 **Offset X** 和 **Offset Z** 將房間對準表演區。**Rotation** 會讓整間房間繞垂直軸旋轉。
4. 分別調整 **Ceiling**、**Walls** 和 **Floor**。**Back** 和 **Edge** 也有獨立的表面設定。
5. 確認外形和表面後，再調整[照明](lighting)。若室內太亮，可以降低天空環境光。

## 形狀與外觀 {#shape-and-appearance}

使用 **Edge Radius** 讓邊角變圓，**Edge Steps** 控制邊角的細分程度，**Gap** 調整表面間距。五個表面分別有自己的材質與紋理設定。**Wall Shadow**、**Edge Shadow** 與 **Ceiling Shadow** 可分別切換各處的陰影。

其他預設包括 **Projector Screen Far**、**Projector Screen Near**、**Emissive Screen** 和 **Gloss Circle**。選擇預設會同時套用形狀與外觀。[螢幕](screen)是另外的道具，影片播放由[影片播放器](video_player)控制。

如需保留房間和完整配置，請使用[儲存場景](save_scene)。

## 表面設定參考 {#settings-reference}

各表面的詳細設定和預設值可在「配置參考」分頁查看。

### 卡通著色器 {#toon-shader}

**Shading** 和 **Shadow** 調整明暗，**Outline** 控制輪廓線粗細，**Ambient** 調整補光。**Highlight Area**、**Soft Highlight**、**Shadow Area** 和 **Soft Shadow** 可調整亮部和暗部的範圍與邊緣。**Specular** 和 **Soft Specular** 調整反光。在 HDRP 以外的渲染管線中，**Receive Shadow** 控制是否接收其他物件的陰影。

### 特殊著色器 {#special-shader}

在 **Mode** 選擇預設著色器（Off）、玻璃折射（Refraction Thick/Thin）、僅顯示輪廓線（Outline）、無光照（Unlit）或實驗效果（Experiment）。**Refraction** 控制折射率，**Thickness** 調整薄玻璃的厚度觀感。

### 音訊視覺化 {#audio-visualizer}

在 **Audio Visualizer** 中調整環形圖案的配置與紋理。**Ring Color**、**Background Color** 和 **Foreground Color** 可設定各元素的顏色與發光強度。啟用自動更新後，發光效果會隨音樂節拍變化。
