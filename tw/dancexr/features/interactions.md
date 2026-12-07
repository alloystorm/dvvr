---
layout: feature
title: 互動
locale: zh-TW
toc: true
---

# 互動

在 DanceXR Native 中，兩個角色可以握手或進行其他互動。一方轉身或起身，另一方走近，接著雙方同時擺出姿勢，並在互動結束時自然恢復原來的姿勢。角色也能和[玩家化身](player_avatar)互動，有些互動允許一方繼續使用家具。

互動屬於 **Pro** 功能。

---

## 開始互動

雙方角色都必須處於 **[Idle]** 狀態，或正處於家具上。

1. 左鍵點擊選取一位角色。
2. 指向另一位角色，它身旁會列出雙方可以進行的所有互動。
3. 捲動**滑鼠滾輪**選擇，右鍵點擊開始。

**鍵盤**：**I** / **K** 選擇，**Enter** 開始。

**遊戲控制器**：方向鍵上/下選擇，**A** 開始。

**VR**：用控制器指向，上下推搖桿選擇，按 **A** 開始。

未選取任何角色時，指向的角色會自動作為**玩家化身**的互動對象提供。在化身的 **Walking** 姿態下，正前方幾公尺內的角色會與座位一併向你提示。

## 誰來移動

- 每種互動都有兩個角色分工。DanceXR 會自動判斷哪位角色承擔哪個分工，因此先選取誰並無影響。
- 如果其中一位角色正**坐在或躺在家具上**且該互動允許，它會留在原地並直接切換到對應姿勢，另一位角色則走過來或爬上家具。
- 先到達的一方會等待，讓雙方同步進入姿勢。

## 結束互動

- 握手這類短動作會自動結束。
- 將任意一方派往別處，或在其快捷選單中選擇 **End Interaction** 或 **Stop / Leave**。
- 作為玩家化身時，按 **B** 或任意移動鍵即可退出。

雙方角色都會平滑退出姿勢並返回 [Idle]。

## 隨場景儲存

兩位角色之間正在進行的互動會**隨場景一同儲存**，場景載入後會直接還原到位。

## 內建互動

| 互動 | 所需條件 |
|---|---|
| **Handshake** | 兩位站立的角色。 |

互動目前為預覽功能：DanceXR Native 已內建基礎組合，後續還會不斷擴充。

### 成人互動 {: .nsfw}

{: .nsfw}
包括 Blowjob、Sit Blowjob、Handjob、Standing Back、Cowgirl Front、Cowgirl Back、Table Doggy 和 Tabletop。部分動作需要家具（座位、床或桌子），且全部需要為角色設定**裝備**：

{: .nsfw}
- **Flexible Chain**（Actors > actor > Physics）：裝配在發起方角色上的物理鏈條，可使用模型自帶骨骼（**Existing Bones**）或 **Generated Tube**。
- **Mouth Guide Tube** 與 **Hips Guide Tube**（Actors > actor > Physics）：裝配在伴侶角色上的導管，用於讓鏈條穿過。

{: .nsfw}
需要裝備的互動只會在兩位角色均已設定時出現。Flexible Chain 與導管均為 Pro 功能。

---

## 相關頁面

- [行走](walking)
- [使用家具](affordances)
- [玩家化身](player_avatar)
- [眼神接觸](eyecontact)
- [DanceXR Native](native)
