---
layout: feature
title: Furniture and Affordances
locale: en-US
toc: true
---

# Furniture and Affordances

In DanceXR Native, furniture is something characters can use. Each piece offers **affordances**, the things a body can do with it: sit on a chair, lean on a table, lie on a bed, lean against a wall. Send an actor to one and it walks up, turns, and takes the pose. While it is there it stays alive, shifting its weight, breathing, looking around, and changing position now and then.

Affordances are free in every edition, with more poses in Pro (see [Poses](#poses)).

---

## Send an actor to furniture

The actor must be on **[Idle]**.

1. Left-click an actor to select it.
2. Point at a piece of furniture. A **ghost** of the actor's own body shows the pose it will take, and where. A label shows the pose's name and how many there are to choose from.
3. Turn the **mouse wheel** to choose another pose, and **Shift+wheel** to choose another spot on a piece with several places, such as a sofa.
4. Right-click to go.

The actor walks to the furniture, turns, and takes the pose. To get it up, send it somewhere else: it stands up and walks straight on. **Stop / Leave** in the actor's quick menu (right-click the actor) gets it up where it is.

**Keyboard:** **I** / **K** choose the pose, **J** / **L** the spot, and **Enter** goes.
**Gamepad:** D-pad up/down for the pose, left/right for the spot, **A** to go.
**VR:** point with the controller, push the stick up or down to choose, and press **A**.

With no actor selected, the same commands go to the [player avatar](player_avatar), if it is on.

A spot that is taken, or a pose that does not fit, cannot be chosen.

## Moving on the same furniture

An actor already on a piece of furniture moves to another spot or pose on it **without standing up** when it can: from one pose to another, or along a sofa to the next seat. Send it to another piece and it gets up and walks over.

## Furniture

**Scene > Load Props** has furniture ready to use:

| Furniture | What actors can do |
|---|---|
| **Sofa** | Seats three. Sit back, put a foot up, kneel, squat. |
| **Office Chair**, **Stool** | Sit. |
| **Bed** | Kneel, lie down, go on all fours. |
| **Table** | Lean over it with the hands on it, lean back against it, sit up on it. |
| **Wall** | Lean against it, or face it with the hands on it. |
| **Rug** | Sit, go on all fours, or lie down on the floor. |

The **Glass Loft** room comes furnished with a couch, bar stools, and chairs, and its walls can be leaned on.

**Use Scene Furniture** (Motion > Walk to Targets) recognizes chairs, sofas, and tables in a loaded stage, so they can be used like the furniture above.

Move or turn a piece of furniture and anyone using it moves with it. Remove it and they stand up and step off.

## Poses

| Free | Pro |
|---|---|
| Sit back on a chair or sofa | Put a foot on the seat |
| Sit up on a bar stool | Kneel on or by a seat, or on a bed |
| Put the hands on a table | Squat on a seat |
| Lean back on a table | Sit astride a stool |
| Sit on a table | Sit on the floor |
| Put the hands on a wall | Go on all fours |
| Lean against a wall | Lie down |

## Alive in the pose

- Characters shift their weight, breathe, and look around, including at each other.
- Many poses change now and then: crossing the legs on a table, leaning back on a sofa.
- Legs and arms that hang swing and settle naturally, and stay out of the furniture and the body.

## Saved with the scene

A character sitting or lying on furniture is **saved with the scene** and is back in place, without walking there, when the scene loads.

## Physics

Hair, clothing, and PMX physics collide with furniture. The switch is **System > Physics > Collide with Furniture**.

## Wandering

With **Wander When Idle** on, idle actors sit on seats and sofas and lean on tables and walls by themselves, using the free poses. See [Walking](walking#wandering).

---

## Related pages

- [Walking](walking)
- [Interactions](interactions)
- [Player Avatar](player_avatar)
- [Props](props)
- [DanceXR Native](native)
