---
layout: release
title: 自動舞蹈
locale: zh-TW
toc: true
---

# 自動舞蹈

自動舞蹈利用曲線和姿勢產生動作，可以配合音樂節奏，也可以依音量變化。無需載入 VMD 舞蹈檔案。三代產生器各有獨立的設定。

| 產生器 | 適用情境 | 主要控制項 |
|---|---|---|
| 自動舞蹈 | 使用初代的動作風格 | Extent、Curve、Motion Per Beat、手部姿勢和上半身動作 |
| 自動舞蹈 2 | 使用不同動作，並直接調整音訊反應 | Extent、動作速度、Audio Sensitivity、Audio Threshold、Body Twist |
| [自動舞蹈 3](autodance3) | 按選取的模式播放動作，並設定角色姿勢 | Motion、Anchoring、Actor Pose |

從程序化動作清單選取產生器、播放音訊並確認[音樂節奏](music_timing)。在該動作的設定中調整生成的動作，在角色的動作設定中調整姿勢。

## 初代自動舞蹈 {#auto-dance-1}

**Extent** 控制動作幅度，**Legs Open** 與 **Lower** 控制站姿。**Curve** 調整動作曲線，**Motion Per Beat** 設定動作與節拍的關係。**Upper Body Motion** 調整上半身動作幅度，**Use Loudness For** 啟用依音量變化的動作。

可以分別設定左右手姿勢，也可以使用對稱設定。從較小的動作幅度與中立站姿開始，逐步放大動作並確認腳部位置和服裝的物理效果。如果動作跟不上節拍，請先校正音樂節奏。

## 自動舞蹈 2 {#auto-dance-2}

第二代提供 **Extent**、動作速度、**Audio Sensitivity**、**Audio Threshold** 和 **Body Twist**。可以關閉 **Audio Sensitivity** 的音訊反應，對照原始動作與隨音樂變化的效果。

對音樂的反應太弱時可提高靈敏度，安靜段落出現多餘動作時可調整閾值。**Lower** 和左右手姿勢可調整角色的站姿。每次只調整一個值，較容易看出姿勢與音訊反應各自的變化。

## 比較產生器 {#keeping-a-setup-usable}

使用相同的角色和音樂來比較。各代使用不同的預設姿勢與動作幅度。若要依模式和姿勢設定編排動作，請參閱[自動舞蹈 3](autodance3)。
