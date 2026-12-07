---
layout: feature
title: 臉部控制
locale: zh-TW
---

# 臉部控制

調整所選角色的表情。可用的控制項取決於模型本身的臉部骨架。PMX 模型的表情也能透過[變形清單](morph_list)調整。

## 手動設定表情 {#set-a-manual-expression}

開啟角色的 **Facial Control**。調整嘴形時，先關閉 **Use Lip Sync**，再逐一調整嘴部、眉毛或眼皮的滑桿。嘴部控制包含 A/I/U/E/O、不同的笑容和皺眉表情。眉毛可以上揚、壓低，或做出擔心和生氣的表情。眼皮控制包含眨眼、單眼眨眼和瞇眼。

比較表情時，將編輯過的滑桿恢復到中立值。如果數值在播放期間被改回，請查看其他影響表情的功能，例如目前載入的動作、[逼真動作](lifelike_motions)或口型同步。

## 依音訊帶動嘴部動作 {#audio-driven-mouth-movement}

**Use Lip Sync** 會根據正在播放的音訊更新 A/I/U/E/O 嘴形。請先確認手動控制能帶動嘴部，再開啟此功能。動作不明顯時，請先檢查音訊播放和臉部對應，再調高表情強度。

## XPS 專用控制 {#xps-specific-controls}

在 XPS 模型中，**Disable** 會關閉 XPS 臉部動畫。**Eyelid Extent**、**Mouth Extent** 和 **Eyebrow Extent** 分別調整眼皮、嘴部與眉毛的動作幅度。若閉合過度或臉部變形，請降低相應的數值。

詳細說明請參閱[骨骼對應工具](bone_mapper)與[口型同步](lipsync)。
