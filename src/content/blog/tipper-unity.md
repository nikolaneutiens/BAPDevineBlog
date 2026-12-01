---
title: "TIPPER in Unity"
description: TIPPER walks over the cardboard bridge with the plank and the four Boxlings in his hands. How he keeps holding the plank, uses his own balancing animations, falls in a believable way, and finally walks through the canyon with objects falling from the sky.
date: 2026-11-27T12:00:00Z
author: lomme
cover: ./images/tipper-unity/cover.jpg
coverAlt: TIPPER walking over the cardboard bridge in the canyon, carrying the plank with the four Boxlings and two crown boxes on it
tags: [Development]
ai: I used AI (Claude) to bring TIPPER and the bridge from Blender into Unity, and to help with the code and the bug fixes.
---

Until now, the plank with the Boxlings floated in the air in front of the [canyon](../canyon-unity/). In the real game, [TIPPER](../tipper/) carries that plank above his head while he walks over a [cardboard bridge](../cardboard-bridge/). Ximen made TIPPER, his [walk cycle](../tipper-walk-cycle/) with the plank, and his balancing animations in Blender. This time I brought all of it together in Unity: this is the real gameplay.

## Step 1: TIPPER on the bridge

TIPPER and the bridge came into Unity the same way as the other models: their cardboard colours were baked from Blender into one texture, so they don't turn grey. TIPPER came with five animations: his walk cycle and his balancing to the left and to the right, for his body and for the plank.

TIPPER has to keep walking until he reaches the end of the bridge. But if TIPPER really moved forward, the plank, the Boxlings and the camera would all have to move with him. So I turned it around: **TIPPER stays in the same place, and the bridge slides under his feet**, like a treadmill. That way, the plank and the Boxlings work exactly the same as in the [balancing plank](../balance-plank/) project.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tipper-first-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tipper-first.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

In this first version, the plank could tilt up to 30°. That's further than TIPPER's arms can reach, so the plank came loose from his hands.

## Step 2: the plank stays in his hands

The plank must always stay in TIPPER's hands, however crooked it hangs. So after every frame of his animation, his arms are pulled back to fixed points under the plank, the same spots where his hands hold it in Ximen's walk cycle. If an arm is too short, he lifts his shoulder. The more the plank tilts, the further it sinks onto his hands, just like in his Blender animation.

His arms can't reach further than about 20°, so that's now the maximum tilt. Later, his hands also moved 25 cm further outwards, because holding the plank close to his hat looked strange.

## Step 3: his own balancing animations

The first version only used a bit of the balancing animations, on his upper body. Ximen's full animation, where TIPPER balances on one leg, never played. Now it depends on how far the plank tilts:

| Tilt of the plank | What TIPPER does |
|---|---|
| Less than 12° | He keeps walking and leans a little with his upper body. |
| From 12° | He stops and plays his full balancing animation to the left or right, on one leg. The plank moves along with it. Below 6°, he walks on. |
| From 18° | It's too late: everyone falls. |

## Step 4: falling, take one, two and three

When the plank tilts too far, TIPPER and the four Boxlings fall. For that, they become **ragdolls**: their animation stops and physics takes over every body part, so they tumble like real puppets. Getting that to look right took a few tries.

In the first version, everyone flew apart. A Boxling's head weighed about 40 times as much as an arm, and the joints could bend in every direction, so arms and legs whipped around.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tipper-ragdoll-wild-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tipper-ragdoll-wild.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

To calm it down, the plank stopped colliding with the bodies. But then the plank fell straight through TIPPER, which of course isn't how it works.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tipper-ragdoll-through-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tipper-ragdoll-through.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

The fall was rebuilt to make it believable:

- **The weight is spread more evenly** over the body parts, and the joints are damped, so the cardboard bends a little instead of swinging around.
- **Knees only bend backwards and elbows only forwards**, and the joints are made from the pose TIPPER is in at the moment he falls, so his limbs don't snap back to another pose.
- **The plank collides with everyone again.** It keeps turning a bit in the direction it was tilting, slides off the low side and pulls TIPPER with it.

Now TIPPER stumbles to the low side and goes over the edge of the bridge with the plank, and the Boxlings tumble down next to him.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tipper-fall-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tipper-fall.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

## Step 5: into the canyon

Then the canyon came behind the bridge, the same layers as in the [canyon post](../canyon-unity/). The background camera's ride is now linked to how far TIPPER is on the bridge: the island slowly moves back while he walks, and when he stops to balance, the background stops too. When everyone falls, they disappear into the canyon.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tipper-canyon-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tipper-canyon.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

## Step 6: falling objects and more room

Last, the [falling objects](../falling-objects-plank/) came in. To make room for them, the plank became wider (14 m instead of 10 m), the Boxlings a bit smaller and further apart, and the whole picture with TIPPER moved lower. Now there's space at the top of the screen to see the objects coming, and they fall in from above the edge instead of suddenly appearing. As the game goes on, they come more often and fall faster.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tipper-objects-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tipper-objects.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

This is the game the children will play: TIPPER walks through the canyon, the objects fall on the plank, and the players have to keep it in balance together.

## What's next

- Give every Boxling lives, and let them lose one when an object falls on their head.
- Put the idle screen, the cutscene and this game together in one flow.
- Add the UI on top of the game, with the player cards.

## What I'm taking with me

- **Let the world move instead of the character.** Keeping TIPPER in place and moving the bridge kept everything else the same.
- **Use all the animations.** Ximen's balancing animations make TIPPER feel alive. Only using a bit of them would waste his work.
- **A fall has to feel real.** A ragdoll that flies apart or a plank that goes through a body breaks the moment straight away.
- **Make room for what's coming.** Moving the picture down a bit gave the falling objects the space they need.
