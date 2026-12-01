---
title: "Lives and Hits on the Head"
description: Every Boxling now has three lives. An object that lands on a Boxling's head costs a life and plays the hit animation. Getting the game to recognise a real hit on the head, and nothing else, took a few rounds.
date: 2026-11-29T12:00:00Z
author: lomme
cover: ./images/lives-head-hits/cover.jpg
coverAlt: RITS alone on TIPPER's plank in the canyon, with two red diamonds left on his card, while SPRIET's card shows a grey skull
tags: [Development]
ai: I used AI (Claude) to help with the code and the bug fixes.
---

Until now, the [falling objects](../falling-objects-plank/) only made the plank heavier. In the game, they're also dangerous: an object that falls on a Boxling's head costs a life. Every Boxling has three lives, shown as three diamonds on their player card, and Ximen made a [hit animation](../hit-animation/) where the Boxling folds into a box and pops back out. This time I put that into the game.

## Losing a life

The player cards already had three diamonds in each Boxling's colour. When an object lands on a Boxling's head, three things happen:

- **One diamond is lost.** It turns into an empty outline, in exactly the same spot, so the child can count how many lives are left.
- **The hit animation plays.** The Boxling folds into his box for a moment and comes back out.
- **The object bounces off.** It bounces up a bit, with part of the speed it fell with, and away from the middle of the head, then lands on the plank and counts as weight again.

## Only the animation, not a new Boxling

The hit animation was in a newer version of the Boxlings' Blender files. The first try brought in those whole Boxlings again. The lives already worked, but it also replaced their walk and idle animations: their steps looked wrong, and they kept standing on one leg.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/lives-step-problem-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/lives-step-problem.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

So now only the hit animation itself is exported from Blender, as a small separate file per Boxling, and it plays on the Boxlings we already had. Their walking and standing still stay exactly as they were.

## What counts as a hit?

This was the hardest part. A hit on the head should only count when the object really lands on top of the head. Not when it brushes past the side, and not when it's still far above.

**Too big.** In the first version, objects counted from far above or next to the head. The zone on top of the head was almost three times too big, because the size of the Boxlings, which are scaled down in the game, wasn't taken into account. Now the game measures the real head of every Boxling when the game starts, and puts a thin layer on top that moves along with the animation.

**Too strict.** Then only the middle half of the head counted. An object that clearly fell on the head, but a bit off-centre, didn't count, and bounced away sideways. Now an object counts as soon as its centre is above the head, up to near the edge. If its centre is past the edge, it only brushes the head and bounces off without costing a life. The first touch decides: an object that brushes the edge and then slides to the middle still doesn't count.

**Too fast.** Later in the game, objects fall faster. A barrel could move more than the thickness of the head zone in one physics step, so it jumped right over it and was never seen. Now the game doesn't wait for the object to touch the zone: every step, it looks at the whole path the object fell during that step, so nothing can jump over the head.

**Walking.** At first, a life was only lost when a Boxling stood still. In this video, a barrel lands on the head of a Boxling who is walking, and his card keeps all three diamonds.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/lives-no-hit-walking-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/lives-no-hit-walking.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

When a Boxling walked, his head leaned forward, and the object first touched the invisible body around the Boxling and bounced away before the head could count it. Now only the head decides: an object above the head falls through to the head, and the hit counts while walking too.

## Out of lives

At first, losing all your lives didn't do anything. In this video, PUK, KRABBEL and RITS have no diamonds left on their cards, but they're still walking around on the plank and the game just goes on.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/lives-no-lives-bug-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/lives-no-lives-bug.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

Now, when a Boxling loses his last life, his face on the card turns into a grey cardboard skull, the one Nikola drew in the [UI elements](../ui-elements/). The Boxling leaves the plank, and the others play on.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/lives-one-out-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/lives-one-out.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

Here, SPRIET loses his lives one by one, until his card shows the skull. RITS, PUK and KRABBEL keep playing without him.

When every player has lost all their lives, the game is over.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/lives-all-out-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/lives-all-out.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

In this round, SPRIET is out first and RITS keeps balancing alone, until he loses his last life too. Then the game over screen appears.

## What's next

- Make the game last about three minutes, with a progress bar that shows how far TIPPER is.
- Add a game over screen that goes back to the idle screen.
- Test with children whether they understand that an object on the head costs a life.

## What I'm taking with me

- **Only add what's new.** Exporting just the hit animation kept everything else about the Boxlings the same.
- **Fair hits matter.** A life lost for an object that didn't really touch the head feels unfair to a child. A hit that's clearly on the head and doesn't count feels just as wrong.
- **Fast things need a different check.** Checking the whole path of a falling object, instead of only where it is, makes sure nothing slips through.
- **Test while moving.** The hit worked when a Boxling stood still, but not while walking, and the players are almost always walking.
