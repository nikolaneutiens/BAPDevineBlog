---
title: "Who's Playing? Player Icons and Foot Hints"
description: The idle screen got a new player counter with icons instead of numbers, and a balloon with two feet above every sleeping Boxling that lights up when you step on a pedal.
date: 2026-12-01T16:00:00Z
author: lomme
cover: ./images/idle-players/cover.jpg
coverAlt: The idle screen in Unity with SPRIET standing up under a green check mark, balloons with two feet above the other sleeping Boxlings, one of them with a blue foot, and a bar with player icons at the bottom
tags: [Development]
ai: Claude helped me write the scripts for the player counter and the foot hints, and fixed the bugs with me.
---

In the [2D UI post](../ui-2d-unity/), the idle screen showed how many players were ready with a number: **0/2**, **1/2**, **2/4** and so on. It worked, but in our new design, the numbers made way for icons. And there was a second problem: a child who walks up to the game doesn't know what to do with the foot box. In this post I show the new player counter and the foot hints that tell children to step on.

## From numbers to icons

The new counter is a bar with four icons: one player, two players, three players and four players. A small green arrow points at how many players are ready. I removed the old **0/2** text from the idle screen, but that broke more than I expected: the countdown only started when at least two players were ready, and that check lived in the same script. So I had to move that logic to the new counter first.

The first version stood upright on the right side of the screen. I wanted one arrow that slides along the icons, with the positions set by hand in the Inspector, so I could place it exactly next to every icon.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/count-vertical-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/count-vertical.mp4" type="video/mp4" />
</video>

## Lying down, and way too big

Then the design changed: the bar moved to the bottom of the screen and lies down. The icon of the number of players that is ready becomes green and a tiny bit bigger. I exported the bar as a background, plus an active and an inactive version of every icon.

The first time I tested it, the active icons became huge green squares that covered the whole idle screen. Not quite what we meant.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/count-huge-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/count-huge.mp4" type="video/mp4" />
</video>

The active icons got the size of the full exported image instead of the size of the icon they replace. The fix was to put every active icon at the exact same position and size as its inactive icon, and only scale it up a little. In the editor, I checked every state one by one.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/count-editor-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/count-editor.mp4" type="video/mp4" />
</video>

Now the counter does what it should. When a child stands up, the next icon lights up green and the arrow moves along. From two players on, the countdown starts. Every Boxling also has its own little sound when it gets ready.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/count-final-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/count-final.mp4" type="video/mp4" />
</video>

## Foot hints

The counter shows who's playing, but not *how* you join. A child sees four sleeping Boxlings and a wooden box on the floor, and that's it. So we added a balloon with two feet that hangs above every sleeping Boxling. When you put one foot on a pedal, that foot lights up in the colour of your Boxling: red for RITS, green for SPRIET, blue for KRABBEL and yellow for PUK.

I started with RITS only. In my first tests, one test key did nothing and the other lit up both feet at once, because both feet listened to the same input. Once that was fixed, RITS's feet lit up red one by one. But the balloon stayed above his head, even after he woke up and got his check mark.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/feet-first-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/feet-first.mp4" type="video/mp4" />
</video>

Then I added the other three colours, but at first only red kept working: every Boxling needed its own pair of feet linked to its own pedals. I also changed what happens when a player is ready. Now the balloon disappears as soon as the Boxling wakes up with both feet on, so only the children who still have to step on see a balloon. Here RITS lights up one red foot and wakes up, and then SPRIET's foot lights up green.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/feet-delay-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/feet-delay.mp4" type="video/mp4" />
</video>

There was also a timing problem. When a player stepped off, the balloon came back right away, while the Boxling was still playing its animation of going back to sleep. So now the balloon waits a moment, and only comes back when the Boxling is lying down again. Here are all four together: they wake up one by one, and when they step off and fall asleep again, their balloons come back.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/feet-all-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/feet-all.mp4" type="video/mp4" />
</video>

## What's next

The idle screen now explains itself a lot better, but we have to see it with children. At the next user test, we want to know if they understand the foot balloons without help, and if the player icons are clear enough, or if they still look at us to know what to do.

## What I'm taking with me

- **Show, don't write.** Icons and lighting up feet tell a child what to do, without having to read anything.
- **Logic can hide in UI.** Removing the old counter also removed the rule that you need two players. Check what a script does before you delete it.
- **Same place, same size.** Swapping an inactive icon for an active one only works if they sit exactly on top of each other.
- **Start with one, then copy.** Getting RITS right first made it much easier to find what was wrong with the other three.
- **Timing matters.** A balloon that pops back while the Boxling is still lying down looks like a bug, even when it isn't.
