---
layout: release
title: 走秀動作
locale: zh-TW
toc: true
---

# 走秀動作

走秀動作是跟隨音樂節奏循環播放的程序化步態。從程序化動作清單選取它並播放音樂，確認[音樂節奏](music_timing)後再調整步幅、臀部動作與姿勢。

## 調整步幅與腳部動作 {#shape-the-stride}

先用 **Distance** 調整腿部擺動角度，再以 **Step Height** 設定抬腳高度。**Step Rise** 小於 0.5 時，腳較早到達最高點，大於 0.5 則較晚。**Step Shape** 改變抬腳軌跡，**Curve** 為負值時，動作會在腳部支撐身體的中段放慢。

使用 **Stance Knee** 調整支撐腿的膝蓋，以 **Toe Off** 調整蹬地動作，再用 **Heel Strike** 調整落腳前的腳跟角度。每次調整後請查看完整的步態循環。

## 姿勢與上半身 {#posture-and-upper-body}

**Swing** 和 **Twist** 控制臀部擺動與扭轉。**Torso Swing** 與 **Torso Twist** 設定這些動作傳到胸部的程度。**Lean** 控制胸部傾斜，**Head Follow** 控制頭部跟隨軀幹轉動的程度。**Head Follow** 為 0 時，頭部會維持在世界座標中的朝向。

最後設定手部姿勢。雙臂需要對稱時請開啟 **Hands Symmetrical**。先確認腿部動作自然，再細調臀部與軀幹。

## 疑難排解 {#troubleshooting}

鞋子穿過地面時，請檢查 **Heel**、抬腳高度與[足部調整](feet_adjustment)。如果腿部扭曲或向錯誤方向彎曲，請檢查骨骼對應和[角色疑難排解](troubleshooting)。要停止走秀，可切換到[待機動作](idle_motion)或其他動作。
