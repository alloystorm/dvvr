---
layout: feature
title: Walking
locale: en-US
toc: true
---

# Walking

In DanceXR Native, characters **walk** to wherever you send them, on motion generated live by NVIDIA MotionBricks. Each walk is planned step by step in the character's own walk, routes around furniture, other actors, and walls, and ends facing the way you chose. Left idle, actors **wander** the room by themselves.

Walking and wandering are free in every edition.

---

## Send an actor walking

An actor walks when its motion is **[Idle]**. An actor playing a dance stays where it is.

**Mouse and keyboard**

1. Left-click an actor to select it. Its name appears in a badge along the top of the screen.
2. Point at the floor. A teardrop marker shows where it will stop and which way it will face.
3. Right-click to go. To choose the facing, right-click and drag before you release, or turn the mouse wheel.

A blue marker stays at the destination while the actor walks there. Send it somewhere else at any time and it changes course from where it is.

**Gamepad:** aim with the camera, rotate the marker with the D-pad, and press **A** to go.
**VR:** point with the controller and press **A**. Hold **A** and sweep your wrist to set the facing before you let go.

Left-dragging a selected actor still moves it directly, without walking. To clear the selection, press **Backspace** (or **B**), or click the **×** on its badge.

## How walks look

- A short trip starts and stops gently. A longer one walks faster, up to **Max Speed**.
- The actor curves into the direction it will end up facing, so it arrives without turning on the spot.
- An actor sitting or leaning gets up first and walks straight on.
- When a destination is inside something, the actor stops at the nearest free spot instead.

The walking model loads a couple of seconds after launch. Until then, actors move straight to their destination.

## Walk Personality

Every character has its own walk. Open **Actors > actor > Motion > Walk Personality** to shape it:

| Control | What it changes |
|---|---|
| **Style** | From an everyday walk (0) to a runway walk (1). |
| **Hips** | From still, square hips to hips that roll and sway with the feet crossing onto one line. Also how the actor shifts its weight when standing. |
| **Stride** | Short steps or long ones. |
| **Energy** | A relaxed push-off or a lively, higher step. |
| **Posture** | Slouched or upright. |
| **Arm Swing** | Arms nearly still, or a big swing. |
| **Walk Speed** | Unhurried or brisk. Every walk the actor takes is paced by it. |

- **Vary the Walk** draws a new walk of the same kind, for another character.
- **Legs**, **Body**, and **Arms** fine-tune the details, including **Hands on Hips**. Fine tuning is kept when you move a personality control.
- **Preview in Place** plays the walk on the spot so you can judge it.
- Hold the row for presets: **Natural**, **Runway**, and your own saved presets, plus **Reset Fine Tuning** and **Reset Walk to Default**.

Each model starts with its own walk and keeps the one you make.

## Walking into place

- **Assigning a dance while the music is paused** walks the actor to where the dance begins, and it picks up the dance there.
- **Returning an actor to [Idle]** walks it from the dance back to its spot.
- Actors **stay where you leave them**. A newly added actor appears in the nearest free spot, and removing an actor moves no one.
- To line the cast up, right-click empty space and choose a **Formation** (Line or Grid), or **Apply Formation**. The actors walk there, or glide into place while music is playing.

## Wandering

With **Wander When Idle** on, actors on [Idle] stand a while, then stroll somewhere else in the room. They sit on seats and sofas, lean on tables and walls, and join each other, never two heading for the same place.

- Each actor has a temperament. Some prefer to sit, some to lean, and some keep moving.
- Nobody sets off while music is playing.
- An actor you move or send somewhere stays put for a while before wandering on.

Open the Wander When Idle row for **Pace** (Calm, Normal, Lively), **Area Radius**, **Spacing**, and switches for **Sit**, **Lean**, and **Stroll**.

## Walk to Targets settings

Walking is switched on with **Motion > Walk to Targets** (on by default). Its settings:

| Setting | What it does |
|---|---|
| **Max Speed** | The fastest a walk goes. Each walk picks its pace from its length, up to this. |
| **Sit from the Walk** | An actor sent to a seat sits down straight out of the walk instead of stopping first. |
| **Route Around Obstacles** | Walks go around props and other actors instead of through them. |
| **Avoid Scene Walls** | The loaded stage's walls and furniture are obstacles too. |
| **Use Scene Furniture** | Chairs, sofas, and tables found in the loaded stage can be sat on and used. See [Furniture and Affordances](affordances). |
| **Wander When Idle** | Idle actors stroll around by themselves. |
| **Walk Keys Follow Camera** | For the player avatar: W walks away from the camera and A to its left. |

## Walking as the player avatar (Pro)

Set **Camera > Player Avatar > Posture** to **Walking** to steer the avatar from an over-the-shoulder view on the desktop. WASD walks; the avatar slides along walls and stops facing the way it went. The seats and actors it faces are offered to you: press **I** / **K** to choose and **L** to go, or use the D-pad on a gamepad. See [Player Avatar](player_avatar).

---

## Related pages

- [Furniture and Affordances](affordances)
- [Interactions](interactions)
- [Player Avatar](player_avatar)
- [Formation](formation)
- [DanceXR Native](native)
