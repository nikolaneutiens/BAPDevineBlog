---
title: "From the Idle Screen to the Game"
description: The idle screen, the cutscene and TIPPER's game were three separate projects. Now they form one flow. Only the children who stood ready play along, they start at the right place on the plank, and their player cards stand under their own Boxling.
date: 2026-11-28T12:00:00Z
author: lomme
cover: ./images/idle-to-game/cover.jpg
coverAlt: TIPPER on the bridge in the canyon with all four Boxlings spread over the plank, and four player cards along the bottom of the screen, each under its own Boxling
tags: [Development]
ai: I used AI (Claude) to help connect the projects and with the code.
---

The [idle screen](../ui-2d-unity/) worked, and so did [TIPPER walking through the canyon](../tipper-unity/), but they were separate Unity projects. After the countdown, the [cutscene](../cutscene-unity/) played, and then nothing happened. This time I brought everything together in one new project, so a full round of the game runs from start to end: the idle screen, the cutscene, and then the game itself.

## One flow

The idle screen and the game are now two scenes in the same project. When the cutscene starts, the game scene already loads in the background. When the cutscene ends, the game starts right away, without any waiting. If the video can't play for some reason, the game starts straight away too, so the children are never stuck on a black screen.

The two projects used slightly different light and effect settings, so each scene kept its own. That way the forest and the canyon both look the way they were made.

## Only the players who are ready

At the idle screen, the countdown only starts when at least two Boxlings are ready. At the moment it reaches zero, the game remembers which Boxlings are standing ready. Only those play along. The other Boxlings, and their player cards, are left out of the game. They don't count as weight on the plank either.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/flow-ready-only-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/flow-ready-only.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

In this video, RITS and KRABBEL are ready at the idle screen. After the cutscene, only those two stand on TIPPER's plank.

## The same pedals everywhere

For this to work, every Boxling needs the same pedals in the idle screen and in the game. The pedals stand next to each other in front of the screen, so the Boxlings follow the same order from left to right: **RITS, SPRIET, KRABBEL and PUK**. The two most left pedals belong to RITS, the next two to SPRIET, and so on. A child who stands on the left foot box always plays with the Boxling on the left.

## Starting at the edges

With two players, the Boxlings first both started in the middle of the plank. Now, the Boxling with the most left pedals starts at the left end of the plank, and the other one at the right end. That way the plank starts in balance, and each child immediately sees which side is theirs.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/flow-at-edges-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/flow-at-edges.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

At first they stood right on the edge, so they started their [edge animation](../edge-unity/) as soon as the game began. Now they start a little further in, just outside the zone where they start to wobble. With three or four players, the outer two stand near the ends and the others are spread evenly in between, in the same order as the pedals.

## Player cards under their Boxling

The player cards along the bottom still stood in fixed places. With three players, PUK's card stood in the middle, while PUK was at the right end of the plank. That makes it hard for a child to find their own lives.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/flow-three-players-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/flow-three-players.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

Now every card moves under its own Boxling at the start of the game. The game looks where each Boxling stands on the screen and slides the card with the same name below it. The cards of Boxlings that aren't playing stay hidden.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/flow-cards-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/flow-cards.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

## All four together

To test with four players without the pedals, there was a problem: four Boxlings need eight keys held down at the same time, and a laptop keyboard can't register that many. So in the editor, a Boxling can now be set to ready with one press of a number key, 1 to 4, in the same order as the pedals. That's only a test tool: it isn't in the version the children play.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/flow-four-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/flow-four.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

With all four ready, the Boxlings spread over the whole plank in the order RITS, SPRIET, KRABBEL, PUK, each with their card right below them.

## What's next

- Make the game last about three minutes, and get harder along the way.
- Show how far TIPPER is with a progress bar.
- Add a game over screen that goes back to the idle screen, so the next group can play.

## What I'm taking with me

- **Build the parts apart, then connect them.** The idle screen and TIPPER's game each worked on their own first, which made it much easier to find problems when they came together.
- **Keep the same order everywhere.** The pedals, the Boxlings on the plank and the cards all follow the same order from left to right, so a child never has to search for their Boxling.
- **Start the game fair.** Putting the players at the edges keeps the plank in balance at the start.
- **Make testing easy.** A test shortcut saved a lot of time without needing four people and eight pedals.
