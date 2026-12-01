---
title: "Three Minutes, a Progress Bar and Game Over"
description: A round of Samen in Balans now lasts about three minutes and slowly gets harder. A progress bar shows how far TIPPER has walked, and when the plank tips over, a game over screen appears before the game goes back to the idle screen.
date: 2026-11-28T15:00:00Z
author: lomme
cover: ./images/game-end/cover.jpg
coverAlt: The blurred canyon behind a big red GAME OVER with a cardboard skull, after TIPPER and the Boxlings fell off the bridge
tags: [Development]
ai: I used AI (Claude) to help with the code.
---

In [From the Idle Screen to the Game](../idle-to-game/), the idle screen, the cutscene and TIPPER's game became one flow. But a round still had no real length and no real end. TIPPER reached the end of the bridge after about 30 seconds, and when everyone fell, the game just stopped. This time I gave the game a beginning, a middle and an end.

## Three minutes, getting harder

The bridge was 16 planks long, about 24 metres. TIPPER walks less than a metre per second, so he reached the end in about half a minute. Now the bridge is made longer at the start of the game, to about 95 planks, so TIPPER needs about **three minutes** to cross it. When he stops to balance, that time is added, so a round often takes a bit longer.

The game also gets harder along the way, in small steps every ten seconds instead of big jumps:

- **More objects.** At the start, an object falls about every 7 seconds. At the end, it's every 1.5 seconds.
- **Faster objects.** The objects fall faster and faster, up to almost twice as fast.
- **The hardest part comes last.** The most difficult moment is at the end of the three minutes, right before the finish.

That way children can get used to the pedals at the start, and the end feels exciting.

## A progress bar

Three minutes is long for a child who doesn't know how far they still have to go. So there's now a progress bar in the top right corner, with a forest at the start, a castle with a flag at the finish, and a little TIPPER in between.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/end-progress-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/end-progress.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

The little TIPPER moves from the forest to the castle, following how far the real TIPPER has walked over the bridge. The red bar grows along behind him. When TIPPER stops to balance, the bar stops too, so it always shows where he really is.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/end-progress-zoom-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/end-progress-zoom.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

Getting the red bar right took a few tries. At first it started at a width of zero, so you hardly saw it for the first minutes. Then it got thicker instead of longer, because the images keep their own proportions. Now it starts as a short rounded piece at the forest and grows to the right, always just as thin, with its round ends intact.

## Game over

When the plank tips over and everyone falls, or when all players have lost their lives, the game is over. The first version showed the GAME OVER sign, but all the other UI stayed on the screen: the player cards and the progress bar.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/end-gameover-first-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/end-gameover-first.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

Now, game over goes like this:

1. **The fall.** You first see TIPPER and the Boxlings fall for a moment, so it's clear what happened.
2. **No more objects.** Nothing new falls from the sky.
3. **A blurry background.** The canyon becomes blurry and a bit darker in half a second, while the game keeps moving behind it.
4. **Only GAME OVER.** The player cards and the progress bar fade out, and only the big GAME OVER sign stays.
5. **Back to the start.** After eight seconds, the game goes back to the idle screen, where the next group of children can step on.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/end-gameover-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/end-gameover.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

With that, the whole circle is complete: idle screen, countdown, cutscene, three minutes of balancing, and back to the idle screen.

## What's next

- Make a finish for when the players reach the castle, so a good round ends with a win instead of only game over.
- Test with children whether three minutes is too long or too short, and whether the game gets harder fast enough.
- Test on a real beamer, to check that the progress bar and the cards are easy to read on a big screen.

## What I'm taking with me

- **Show how far you still have to go.** A progress bar makes three minutes feel shorter, because children can see the finish coming.
- **Start easy, end hard.** Small steps in difficulty let children learn the controls before it gets really busy.
- **Clean up at the end.** When the game is over, only the message that matters should stay on the screen.
- **Close the circle.** Going back to the idle screen by itself means the installation can keep running all day without anyone touching it.
