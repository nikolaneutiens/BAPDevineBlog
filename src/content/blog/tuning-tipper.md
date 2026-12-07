---
title: "When Does TIPPER Fall? Tuning the Game"
description: How far can the plank tilt before everyone falls, and how long should a round take? To find out, I made the game faster to test, put the settings in the Inspector, and tried 18°, 3° and 30°.
date: 2026-11-30T11:00:00Z
author: lomme
cover: ./images/tuning-tipper/cover.jpg
coverAlt: TIPPER on the bridge holding the plank at a steep angle, with SPRIET, RITS and PUK low on the left side and KRABBEL high on the right, and the four player cards along the bottom
tags: [Development]
ai: No AI was used for this post.
---

The whole game is about one question: **when does the plank tip over?** If that happens too fast, children lose before they understand the game. If it happens too late, nothing is exciting. The only way to find the right point is to play it again and again. So before tuning anything, I made testing faster.

## Skipping the idle screen

Every time I pressed Play, Unity started in the idle screen. Then I had to make four Boxlings ready, wait for the countdown and watch the cutscene, just to test a few seconds of balancing.

Our game has two scenes: `IdleScreen` (with the countdown and the cutscene) and `Tipper` (the game itself). Unity normally starts in the scene that's open, but an editor script in our project, `OpenIdleScreen.cs`, forces Play to always start in the idle screen. That's what you want for the real installation, but not while testing.

The script adds a menu item: **Tools → Full Game → Altijd starten vanaf IdleScreen**. With the check mark off, I open the `Tipper` scene, press Play, and I'm in the game right away. All four Boxlings play then, because nobody chose players in the idle screen. With the check mark on again, I test the whole flow from the start. Unity remembers the setting, even after closing the project.

## Where does TIPPER fall?

The fall is set in the `BalancePlank` script, on the **PlankPivot** object. Under *Tipping over*, there are three settings that matter:

| Setting | What it does |
| --- | --- |
| **Tip Angle** | At this angle, everyone falls. Higher means harder to fall. |
| **Max Angle** | The plank never tilts further than this. Tip Angle can't be higher, so to raise Tip Angle, you raise Max Angle first. |
| **Rearm Margin** | After a fall, the plank first has to come back 4° under the Tip Angle before it can "fall" again. |

The script had 25° as its default, but in the scene it was set to **18°**, with a Max Angle of 20°. So that's what we were playing with. To see what happens, `BalancePlank` shows a small debug text in the top left corner: the current tilt, the tip angle, which side is heavier and how many Boxlings are on the plank. It only shows in the editor, never in the build.

Then I tested the same thing every time: start the game and let the Boxlings walk to one side.

**18°.** The Boxlings walk to one side, the plank follows, and at 18° everyone slides off. It works, but it happens quickly: a few steps to one side and it's over.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tune-18-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tune-18.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

**3°.** To check the other end, and to quickly test the game over, I set it very low. Two Boxlings take a few steps to the right, the plank barely moves, and it already tips over. Straight to GAME OVER.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tune-3-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tune-3.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

**30°.** Then very high, with the Max Angle raised as well. Now the plank gets so steep that the Boxlings slide down it to the low side, a box flies off, and TIPPER can barely hold it. That's fun to watch, but by the time it really tips, there's no way to save it anymore.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tune-30-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tune-30.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

In the end, we went for something in between: a **Tip Angle of 22°** with a **Max Angle of 30°**. The plank can tilt a lot further than before, so children see it coming and have time to react, but it still falls before it looks like a slide.

## How long is a round?

The length of a round was in a script, `SpelDuur.cs`, as a number: 180 seconds. To change it, you had to open the code. Now there's a small component, **Spel Duur Instellingen**, with two fields in the Inspector:

- **Doel Duur**: how long TIPPER walks over the bridge, in seconds.
- **Stap Seconden**: every how many seconds the game gets a bit harder.

The game doesn't use a timer. At the start, the bridge is made long enough for TIPPER to walk over it in that time. Balancing stops come on top of that, so a round always takes a bit longer than the number. The difficulty scales with it: objects fall more often and faster, and the hardest level only comes at the end.

Two things to know:

- **The bridge only gets longer, never shorter.** Our bridge has 16 planks, and TIPPER needs about 80 seconds to cross it. A shorter time only works if you also lower the number of planks.
- **The progress bar follows by itself.** It doesn't look at the time but at how far TIPPER is on the bridge. When he stops to balance, the bar stops too.

## What's next

- Test 22° with children. On paper it gives them more time, but only playing it will tell if it's too easy or still too hard.
- Choose the final length of a round after the next user test.
- Test it on the real foot boxes, where children can't move as precisely as with the keyboard.

## What I'm taking with me

- **Make testing fast first.** Skipping the idle screen saved me a minute every test, and I tested dozens of times.
- **Put settings in the Inspector.** A number in the Inspector is easy to try out; a number in a script is something you just don't change.
- **Test the extremes.** 3° and 30° showed what goes wrong on both sides, which made it easier to find the point in between.
- **Show the numbers while you play.** The debug text made it clear at which angle it really fell, instead of guessing.
