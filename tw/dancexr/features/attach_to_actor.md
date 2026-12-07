---
layout: feature
title: 附加至角色
locale: zh-TW
---

# 附加至角色

將所選角色的骨骼附加到另一個角色的骨骼。可用來讓一隻手跟隨搭檔的手，或配合另一個角色手持物品的動作。請在需要移動骨骼的角色上設定。

## 讓手跟隨搭檔的手 {#example-follow-a-partners-hand}

1. 載入兩個角色，在需要跟隨的角色上開啟 **Attach To Actor**。
2. 使用 **Select Source Bones** 選取要移動的手部骨骼。
3. 使用 **Actor Select** 選取搭檔，再用 **Select Target Bones** 選取對方的手部骨骼。選擇單一目標骨骼較容易調整。
4. 啟用附加，並以 **Offset** 調整雙手接觸的位置。
5. 如果雙手朝向不同，請調整 **Rotation**。只需跟隨目標位置時，請開啟 **Ignore Rotation**。

## 位置、朝向與縮放 {#position-orientation-and-scale}

偏移會以附加時的旋轉為基準。開啟 **Ignore Rotation** 後，會忽略目標骨骼的旋轉。**Scale** 按 2 的冪次縮放，0 為原始大小、1 為兩倍、-1 為一半。只需調整手的位置時，請保留 0。

關閉附加即可釋放來源骨骼。選取不同的來源骨骼後，舊的附加會在下次更新時解除。若沒有動作，請確認目標是已載入的另一個角色，且包含所選骨骼。

## 相關功能 {#related-tools}

[配件](accessory)可將道具附加到角色本身。[自由姿勢動作](free_pose)可手動調整四肢的位置。
