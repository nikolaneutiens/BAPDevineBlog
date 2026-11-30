---
title: "Sketching an In-Game Tutorial"
description: At the Chiro, many children didn't know how to play when the game started. So I sketched a short tutorial in three steps, made for four players who all look at one screen.
date: 2026-11-30T12:00:00Z
author: ximen
cover: ./images/tutorial/sketches.webp
coverAlt: A sketch sheet with three tutorial steps for Samen in Balans, each showing the four coloured Boxlings on the plank on top of TIPPER
tags: [Design]
ai: AI helped write out this post from my sketches.
---

In our [user test at the Chiro](../playtest-chiro/), the children loved the game, but in many games the Boxlings fell off within a few seconds. They were still figuring out the foot boxes while the game had already started. So before the real game begins, we want a short tutorial that teaches the basics by playing.

There is one big challenge: **four children play on one screen**. An instruction like "step on your left foot" only works if every child knows which Boxling, and which buttons, are theirs. So every instruction in my sketches stays in the colour of the player it's for, and appears right above their own Boxling.

![The full sketch sheet with the three tutorial steps](./images/tutorial/sketches.webp)

The tutorial has three steps. Each one teaches one thing, and builds on the step before.

## 1. Understanding the controls

![Step 1: above every Boxling, two buttons in their own colour. One is an empty outline, the other one is filled and shows an arrow. The text says "only press the button that lights up"](./images/tutorial/controls.webp)

**"Only press the button that lights up."**

Above every Boxling there are two buttons, one for each foot plate, in that Boxling's colour. The button you have to press lights up, gets bigger and blinks. The other one stays an empty outline.

The tutorial goes through all the controls in order: **left, right and both**. Both buttons lit means standing on both plates, so the Boxling stands still.

Because the buttons appear above each Boxling in its own colour, every child only has to look at their own colour. Red doesn't have to wonder whether a blinking button is meant for them or for blue.

## 2. Learning the balance concept

![Step 2: the plank tilts to the left. Red and green have both buttons filled and stand still, while blue and yellow have a right arrow lit and walk to the right. The text says "keep the plank balanced"](./images/tutorial/balance.webp)

**"Keep the plank balanced."**

Now the plank starts to tilt. The children learn what the game is really about: the plank follows the weight of the Boxlings, so you have to spread out to keep it level.

The buttons from step 1 come back, but now they tell each player what to do to fix the plank. In the sketch, the plank tilts to the left. Red and green get both buttons lit, so they stay where they are. Blue and yellow get the right arrow, so they walk to the right until the plank is level again.

This way children don't have to work out the balance on their own the first time. They feel what happens to the plank when they move, and the next time it tilts, they know what to do.

## 3. Falling objects

![Step 3: a warning sign with an exclamation mark, and a cardboard box falling from above. The text says "dodge the objects!" and "life UI elements appear now"](./images/tutorial/falling.webp)

**"Dodge the objects!"**

The last step adds the falling objects. A warning sign shows where something is about to fall, so the children see it coming and have time to get out of the way.

This is also the moment the **lives appear**: the hearts on the [player cards](../ui-elements/) only show up now. During the first two steps there is nothing to lose, so the children can try everything without being afraid of making mistakes. Only when the objects start falling does it really count.

## Why in this order

Every step adds one new thing:

1. **Your own Boxling**: which buttons are mine, and what do they do?
2. **The plank**: what happens when we move?
3. **The danger**: what do we need to watch out for?

At the Chiro, children had to learn all three at once, in the first few seconds of the game. That was too much. Spread over three short steps, every child can learn one thing at a time.

## What's next

- Decide how long each step lasts, and when the tutorial moves on: when everyone has done it, or after a fixed time.
- Build the blinking buttons and the warning sign in Unity.
- Test the tutorial with children, and check if they last longer in the real game afterwards.
