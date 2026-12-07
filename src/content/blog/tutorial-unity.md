---
title: "Building the Practice Round in Unity"
description: Ximen's tutorial sketches became a playable practice round. Three phases teach the children their feet, how to move on the plank and how to push off a falling object, before the real game starts.
date: 2026-12-03T16:00:00Z
author: lomme
cover: ./images/tutorial-unity/cover.jpg
coverAlt: The practice round in Unity with the banner "Duw de doos eraf!", a duck, a box and a cone on TIPPER's plank, each with a red exclamation mark above it, and a red progress bar on the right
tags: [Development]
ai: Claude helped me write the scripts for the tutorial steps, the progress bar and the timing, and fixed bugs with me along the way.
---

At the [Chiro test](../playtest-chiro/), many children were still finding out how the foot boxes worked while the game had already started. Ximen [sketched a tutorial](../tutorial-storyboard/) to fix that: a short practice round that teaches the basics by playing. This week I built it in Unity. In this post I show how it grew, from an empty frame to a full practice round with TIPPER, the plank and falling objects.

## An empty frame first

The assets were already made in Figma: a frame with a banner at the top, and a progress bar on the right with a flag at the end. I started with only those, on an empty background, to get the steps working before anything else.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-first-window-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-first-window.mp4" type="video/mp4" />
</video>

Every step of the tutorial is its own object under a TutorialManager. A step has three settings in the Inspector: the banner text, the window it shows, and how long it waits. The manager goes through the steps one by one and sets the banner text by itself. In the first test, the steps were "Sta op de juiste knop", "Ga naar je plek!" and "Duw de doos eraf!", each with its own icons.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-first-steps-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-first-steps.mp4" type="video/mp4" />
</video>

## The progress bar

The progress bar shows how far the children are in the practice round. It took a few tries. At first the fill sat on top of the bar instead of behind it, it was green, and it never reached the top.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-progress-green-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-progress-green.mp4" type="video/mp4" />
</video>

In the end, the fill sits behind the frame of the bar, in the red of the game, and it fills all the way up to the flag. The little green arrow moves up with it.

## Into the canyon

Then the empty background had to go. The whole TIPPER scene now plays inside the frame, and around the frame everything is our dark brown, `#472714`. TIPPER stands still during the tutorial: he only walks in the real game.

### Phase 1: left, right, both

The first phase teaches the feet. The banner says "Linkervoet erop!", then "Rechtervoet erop!" and then "Beide voeten erop!". Above every Boxling hangs a balloon with its two pedals, and the pedal you have to press lights up in the colour of that Boxling.

In the first version, the plank already tilted while the children were still learning their feet. The Boxlings walked around and slid off before the tutorial had even started.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-plank-too-early-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-plank-too-early.mp4" type="video/mp4" />
</video>

So now the plank stays completely still during phase 1. Only when everyone stands still with both feet does it start to move. A few more fixes made this phase feel right:

- **No delay on the buttons.** There was a short delay after pressing a pedal, which felt broken. It's gone now.
- **The balloons follow the heads.** Every balloon stays above the head of its own Boxling, with a bit of space above it.
- **All balloons at the same height.** RITS is a little smaller than the others, so his balloon hung lower. Now all four float at the same height.
- **Really walk.** A balloon only disappears after its Boxling has walked in that direction for 1.5 seconds. That way the children feel what the pedal does.
- **Done is done.** When the last player finishes a step, the balloon disappears right away.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-plank-still-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-plank-still.mp4" type="video/mp4" />
</video>

### Phase 2: go to your spot

After phase 1, all the Boxlings stand on the right, so the plank tips over. In phase 2 they have to bring it back in balance. The banner says "Ga naar je plek!", and the head of every Boxling appears at the spot where it has to go: RITS and SPRIET on the left, PUK and KRABBEL on the right. When a Boxling reaches its spot, its head disappears and it waits there for the next phase.

In the first version, the spots were too close together. The Boxlings bunched up in pairs, and it didn't look like a real game.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-heads-close-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-heads-close.mp4" type="video/mp4" />
</video>

So I spread them out much more, the way they really stand on the plank in the game. I also made sure the Boxlings have to cross each other. If a spot is right next to where a Boxling already stands, it barely has to move, and it doesn't learn anything. Now every player always has to walk a bit.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-heads-apart-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-heads-apart.mp4" type="video/mp4" />
</video>

### Only the players who join

Not every game has four players. Just like in the [idle screen](../idle-to-game/), only the players who joined take part in the tutorial. The others don't get a balloon and don't need to do anything. The Boxlings also start at the same spots as in the real game, not against the edge of the plank. With fewer players, the outer Boxlings still stand where the outer ones stand in the game.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-three-players-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-three-players.mp4" type="video/mp4" />
</video>

### Phase 3: push the box off

In the real game, objects fall on the plank, and the players have to push them off. That's what phase 3 practises. Three objects fall, a duck, a box and a cone: one on the left, one in the middle and one on the right. They fall one at a time, like in the game, and only when one is gone does the next one come. Above every object on the plank, an exclamation mark shows that it has to go.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-boxes-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-boxes.mp4" type="video/mp4" />
</video>

Every step also has its own voice line, and "Goed zo!" only plays when all the Boxlings have done the step and the previous sound has finished.

## The whole practice round

This is the full tutorial from start to finish: three phases, about a minute long.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/tut-final-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/tut-final.mp4" type="video/mp4" />
</video>

## Not every time

A tutorial is great the first time, but annoying the second time. So the game remembers who just played:

- **Playing again.** When a game ends and the players stay on their foot boxes, the idle screen counts down 3, 2, 1 right away, and the game skips the cutscene and the tutorial.
- **Four players ready.** When all four players are ready at once in the idle screen, the countdown starts at 3 instead of 10.
- **A new group.** The cutscene and the tutorial only come back when everyone has stepped off for 15 seconds, or when new players join.

## What's next

The tutorial works, but we haven't tested it with children yet. In the first build, the third phase also had a glitch where only one box fell and the players had to wait a long time. That's the first thing to test. At the next user test, we want to see if the children understand the pedals better after the practice round, and if a minute isn't too long before the real game starts.

## What I'm taking with me

- **Build the logic before the looks.** An empty frame with working steps made it easy to test, before the whole scene was in it.
- **Make the children move.** Every step only counts when the Boxlings really walk, so the players learn what their feet do.
- **Small details matter.** A balloon that hangs a bit lower or a short delay on a pedal makes the whole thing feel broken.
- **Don't repeat the tutorial.** Players who just finished a game want to play again, not learn it again.
