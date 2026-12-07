---
layout: release
title: 待機動作
locale: zh-TW
toc: true
---

# 待機動作

待機動作是在休息姿勢中加入重心轉移與細微肢體動作。角色暫時不跳舞時，可指派這個程序化動作。要在其他動作上加入眨眼、呼吸和視線變化，請使用[逼真動作](lifelike_motions)。

## 設定待機姿勢 {#make-a-resting-pose}

1. 選擇 **Idle Motion** 並開啟角色的動作設定。
2. 選擇 **Stand**、**Sit** 或 **On Floor**。這些預設也會改變雙手和站姿，請在目前的模型上確認效果。
3. 調整手部姿勢，以及 **Lift** 和 **Hip Bend**，設定身體的高度與彎曲幅度。
4. 開啟 **Shifting** 讓角色轉移重心。**Shift Interval** 設定間隔，**Random** 讓移動方式有些變化。
5. 比較 **Micro Twist** 和 **Head Turn** 開啟或關閉的效果，選擇適合畫面的動作量。

若要保持靜止，請關閉各動作開關。要跳舞時，為角色指派其他動作。若要直接拖曳四肢或固定雙腳，請使用[自由姿勢動作](free_pose)。

## 觀眾角色 {#spectators}

觀眾角色還有 **Follow Actor**、**Min Distance**、**Follow Speed**、**Walking** 和 **Turn To Speaker**。若要讓觀眾留在原位，請先關閉行走與跟隨。開啟需要的行為後，再確認與其他角色的間距。走秀的步幅則在[走秀動作](catwalk)中設定。

## 檢查模型 {#check-the-model}

若休息姿勢出現不自然的彎曲，請檢查[骨骼對應工具](bone_mapper)和[角色疑難排解](troubleshooting)。若雙腳浮空或陷入地面，請先檢查角色的高度與[足部調整](feet_adjustment)，再加入更多動作。
