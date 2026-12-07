---
layout: feature
title: 故障排除
locale: zh-TW
---

# 故障排除

修正特定角色的骨架綁定與動作問題。若檔案遺失、載入失敗或特定平台出現問題，請參閱[一般疑難排解](../troubleshooting)。若骨架辨識有誤，請先檢查[骨骼對應工具](bone_mapper)。

## 逐項檢查設定 {#diagnose-one-change-at-a-time}

使用可重現問題的短動作，每次只調整一個設定，並比對同一格畫面。這些設定可補償模型與動作之間的差異。缺少骨骼的模型需另外修正。

| 症狀 | 可試用的控制項 | 檢查重點 |
|---|---|---|
| 手臂或腿部的關節扭曲 | 啟用 **Twist Correction** 並調整 **Upper Arm Twist**、**Lower Arm Twist** 或 **Leg Twist** | 問題關節是否改善，其他肢體是否仍正常 |
| 手肘彎曲方向錯誤 | **Elbow Axis** | 多格畫面中的彎曲方向 |
| 手部大小不正確 | **Hand Scale** | 從 1 開始小幅調整 |
| BVH 的拇指動作過大 | **BVH Thumb Motion** | 問題片段中的拇指動作 |
| 頸部或頭部旋轉過多 | **Limit Neck Rotation**、**Limit Head Rotation** | 動作和視線是否仍然自然 |
| 身體旋轉需要帶動中心骨骼 | **Apply Body Rotation To Center** | 臀部與軀幹的旋轉是否傳遞至中心骨骼 |

## 物理重設與相容性 {#physics-reset-and-compatibility}

物理重設時，**Reset Transition** 會讓角色從標準姿勢逐漸過渡到動作姿勢，讓服裝和頭髮有時間穩定。**Leg Pose During Reset** 控制重設時的腿部姿勢。若重設後服裝或頭髮的位置不自然，可調整這些設定。

**Skip Kinematic Updates** 會略過沒有動畫的運動學骨骼更新。若開啟後其他部位無法跟隨姿勢，請恢復原設定。**Ignore Diffuse Color** 會影響材質著色。

匯入動作的縮放與 IK 請使用[動作設定](motion_settings)，接地與腳部滑動則可透過[足部調整](feet_adjustment)處理。
