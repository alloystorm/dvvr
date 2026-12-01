---
layout: feature
title: Interactions
locale: en-US
toc: true
---

# Interactions

In DanceXR Native, two characters can **interact**: shake hands, and more. One turns to face the other or stands up, the other walks over, and both move into the pose together. They hold it, move together, and step out of it smoothly when it ends. An interaction can be between two actors, or between an actor and your [player avatar](player_avatar), and one of them can stay on furniture while the other comes to it.

Interactions are a **Pro** feature.

---

## Start an interaction

Both characters must be on **[Idle]**, or on furniture.

1. Left-click an actor to select it.
2. Point at another actor. What the two can do together is listed beside it.
3. Turn the **mouse wheel** to choose, and right-click to start.

**Keyboard:** **I** / **K** choose and **Enter** starts.
**Gamepad:** D-pad up/down chooses and **A** starts.
**VR:** point with the controller, push the stick up or down to choose, and press **A**.

With no actor selected, an actor you point at is offered to the **player avatar** instead. In the avatar's **Walking** posture, the actor you face within a few meters is offered beside the seats.

## Who moves

- Each interaction has two roles. DanceXR works out which character takes which, so it does not matter which one you selected first.
- If one character is **sitting or lying on furniture** and the interaction allows it, it stays there and changes into its role where it is. The other walks over, or climbs onto the furniture.
- The character that arrives first waits, so both move into the pose together.

## Ending an interaction

- A gesture such as a handshake ends by itself.
- Send either actor somewhere else, or choose **End Interaction** or **Stop / Leave** in its quick menu.
- As the avatar, press **B** or a movement key.

Both characters step out of the pose and return to [Idle].

## Saved with the scene

An interaction in progress between two actors is **saved with the scene** and is back in place when the scene loads.

## Built-in interactions

| Interaction | Needs |
|---|---|
| **Handshake** | Two standing characters. |

Interactions are a preview: DanceXR Native ships a built-in set, and the set will grow.

### Adult interactions {: .nsfw}

{: .nsfw}
Blowjob, Sit Blowjob, Handjob, Standing Back, Cowgirl Front, Cowgirl Back, Table Doggy, and Tabletop. Some use furniture (a seat, a bed, or a table), and all of them use **equipment** set up on the actors:

{: .nsfw}
- **Flexible Chain** (Actors > actor > Physics): a simulated chain on the initiating actor, either from the model's own bones (**Existing Bones**) or a **Generated Tube**.
- **Mouth Guide Tube** and **Hips Guide Tube** (Actors > actor > Physics): tubes mounted on the partner that the chain is fed through.

{: .nsfw}
An interaction that needs equipment is offered only when the two actors have it. Flexible Chain and the guide tubes are Pro features.

---

## Related pages

- [Walking](walking)
- [Furniture and Affordances](affordances)
- [Player Avatar](player_avatar)
- [Eye Contact](eyecontact)
- [DanceXR Native](native)
