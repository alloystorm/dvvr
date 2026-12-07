---
layout: feature
title: 互动
locale: zh-CN
toc: true
---

# 互动

在 DanceXR Native 中，两个角色可以握手或进行其他互动。一方转身或起身，另一方走近，随后双方同时摆出姿势，并在互动结束时自然恢复原来的姿势。角色也可以和[玩家化身](player_avatar)互动，有些互动允许一方继续使用家具。

互动属于 **Pro** 功能。

---

## 开始互动

双方角色都必须处于 **[Idle]** 状态，或正处于家具上。

1. 左键点击选中一位角色。
2. 指向另一位角色，它身旁会列出双方可以进行的所有互动。
3. 滚动**鼠标滚轮**选择，右键点击开始。

**键盘**：**I** / **K** 选择，**Enter** 开始。

**手柄**：方向键上/下选择，**A** 开始。

**VR**：用手柄指向，上下推摇杆选择，按 **A** 开始。

未选中任何角色时，指向的角色会自动作为**玩家化身**的互动对象提供。在化身的 **Walking** 姿态下，正前方几米内的角色会与座位一并向你提示。

## 谁来移动

- 每种互动都有两个角色分工。DanceXR 会自动判断哪位角色承担哪个分工，因此先选中谁并无影响。
- 如果其中一位角色正**坐在或躺在家具上**且该互动允许，它会留在原地并直接切换到对应姿势，另一位角色则走过来或爬上家具。
- 先到达的一方会等待，让双方同步进入姿势。

## 结束互动

- 握手这类短动作会自动结束。
- 将任意一方派往别处，或在其快捷菜单中选择 **End Interaction** 或 **Stop / Leave**。
- 作为玩家化身时，按 **B** 或任意移动键即可退出。

双方角色都会平滑退出姿势并返回 [Idle]。

## 随场景保存

两位角色之间正在进行的互动会**随场景一同保存**，场景加载后会直接还原到位。

## 内置互动

| 互动 | 所需条件 |
|---|---|
| **Handshake** | 两位站立的角色。 |

互动目前为预览功能：DanceXR Native 已内置基础组合，后续还会不断扩充。

### 成人互动 {: .nsfw}

{: .nsfw}
包括 Blowjob、Sit Blowjob、Handjob、Standing Back、Cowgirl Front、Cowgirl Back、Table Doggy 和 Tabletop。部分动作需要家具（座位、床或桌子），且全部需要为角色配置**装备**：

{: .nsfw}
- **Flexible Chain**（Actors > actor > Physics）：装配在发起方角色上的物理链条，可使用模型自带骨骼（**Existing Bones**）或 **Generated Tube**。
- **Mouth Guide Tube** 与 **Hips Guide Tube**（Actors > actor > Physics）：装配在伴侣角色上的导管，用于让链条穿过。

{: .nsfw}
需要装备的互动只会在两位角色均已配置时出现。Flexible Chain 与导管均为 Pro 功能。

---

## 相关页面

- [行走](walking)
- [使用家具](affordances)
- [玩家化身](player_avatar)
- [眼神接触](eyecontact)
- [DanceXR Native](native)
