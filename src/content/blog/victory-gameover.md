---
title: "Animating Victory and Game Over"
description: The end of a round got its own animation. A title that pops in, a painted illustration that slides up like a photo, and the narrator who tells you how it ended. How the victory and game over screens were made in Procreate and After Effects.
date: 2026-12-07T14:00:00Z
author: nikola
cover: ./images/victory-gameover/cover.webp
coverAlt: The victory screen, a painted illustration of TIPPER and the Boxlings building a cardboard castle in a cream frame, with the title JE HEBT HET GEHAALD and four little Boxling heads in the top right corner
tags: [Design]
ai: The voice-overs were generated with AI (ElevenLabs). AI (Claude) helped write this post.
---

In [Three Minutes, a Progress Bar and Game Over](../game-end/), Lomme gave a round of Samen in Balans a real end. When the plank tipped over, a big GAME OVER sign appeared on top of the game. That worked, but it didn't feel like an ending. Children who just played for three minutes deserve a moment that tells them *what happened*: did TIPPER make it home, or did everyone fall into the canyon?

So we made two animated endings: one for **victory** and one for **game over**.

<video controls playsinline preload="metadata" poster="../../videos/end-gameover-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/end-gameover.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

*Before: only the GAME OVER sign on top of the game.*

## One style for both endings

Both endings work the same way, so children recognise them right away:

1. A **title** pops in, like a sticker: green "JE HEBT HET GEHAALD" ("you made it") for victory, red "GAME OVER" with a little cardboard skull for game over. The titles use the same cream shapes and the same font as the rest of our [UI](../ui-redesign-2/), and the victory title has the heads of the four Boxlings around it.
2. A **painted illustration** slides up in a cream frame. It looks like one of the photos on the table in our [intro cutscene](../cutscene-process/), so the ending feels like the last page of the same story.
3. The **narrator** tells the children what happened, in the same Flemish voice as the cutscene and the tutorial.

![The two titles next to each other: the green JE HEBT HET GEHAALD on a cream shape, and the red GAME OVER on a cream shape that's tilted to the right](./images/victory-gameover/titles.webp)

## The illustrations

The illustrations had to tell the end of the story without any text.

**Victory.** In the intro, the Boxlings go to the forest because their island is too small. So when they make it home, you see what they do with everything they carried: TIPPER and the Boxlings build a **cardboard castle**. TIPPER holds up a wall, RITS is on the ladder, PUK carries a plank, KRABBEL waves and SPRIET walks in, with boxes and rolls of tape on the grass.

We started from our own composition: the big TIPPER on the left, the ladder in the middle and the castle on the right. We turned it into a quick line sketch with our characters in it, and then drew and painted the final version by hand in Procreate, with the same orange sky and green, blocky trees as the rest of the game.

![A quick pencil line sketch: TIPPER with his hat and basket holding up a castle wall, a Boxling on a ladder, one carrying a plank, one waving and one with a hammer, with boxes and tape in front](./images/victory-gameover/victory-sketch.webp)

![The final victory illustration in a cream frame: TIPPER and the four Boxlings building a cardboard castle with red flags, in front of an orange sky and green trees](./images/victory-gameover/victory-art.webp)

**Game over.** Here, everything goes wrong at once. The Boxlings tumble through the air above the canyon, together with pencils and pieces of cardboard, while RITS tries to hold on to the cliff and SPRIET's green hat fills the corner. It's a big fall, but the faces and the bright sunset keep it funny instead of scary, because we don't want children to feel bad when they lose.

![The final game over illustration in a cream frame: the Boxlings falling through an orange sky above the canyon, with pencils and pieces of cardboard flying around, RITS holding on to the cliff and SPRIET's green hat in the bottom right corner](./images/victory-gameover/gameover-art.webp)

## The animation in After Effects

I put both endings together in **After Effects**, with the title, the illustration and the Boxling heads on separate layers, so every part could move on its own.

- **The title pops in.** It starts in the middle of the screen, tilted, and bounces in with a little overshoot, so it feels like a sticker being slapped on.
- **The illustration slides up.** After about two seconds, the framed illustration comes up from the bottom, and the title moves to the top right corner, on top of the frame, like a label on a photo.
- **It settles with a tilt.** The frame ends slightly crooked, just like the photos on the table in the intro. Nothing in our game is perfectly straight, because it's all made of cardboard.

![Three moments from the victory animation: the tilted title alone in the middle, the framed illustration sliding up with the title on top, and the final screen with the title in the top right corner of the frame](./images/victory-gameover/victory-steps.webp)

![Three moments from the game over animation: the GAME OVER title alone, the framed illustration coming in, and the final screen with GAME OVER in the top right corner](./images/victory-gameover/gameover-steps.webp)

## The voice-over

Under each ending, the narrator says what happened and what's next. For victory, he's excited and warm. For game over, he starts sad but ends encouraging, so children want to try again instead of walking away.

<div class="vo-take"><b>Victory</b><q lang="nl">Het is gelukt! TIPPER is veilig thuis, met alle Boxlings aan boord. Met al dat karton, de potloden en de tape kunnen ze hun rijk nu eindelijk uitbreiden!</q></div>

<small>We did it! TIPPER is safely home, with all the Boxlings on board. With all that cardboard, the pencils and the tape, they can finally make their kingdom bigger!</small>

<div class="vo-take"><b>Game over</b><q lang="nl">Oh nee… TIPPER wankelde te veel, en de Boxlings zijn in de kloof gevallen. Maar geef niet op! Probeer het nog een keer, en breng iedereen veilig thuis!</q></div>

<small>Oh no… TIPPER wobbled too much, and the Boxlings fell into the canyon. But don't give up! Try again, and bring everyone home safely!</small>

## The result

Turn the sound on to hear the voice-over.

<video controls playsinline preload="metadata" poster="../../videos/victory-gameover-victory-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/victory-gameover-victory.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

<video controls playsinline preload="metadata" poster="../../videos/victory-gameover-gameover-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/victory-gameover-gameover.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

## What I'm taking with me

- **An ending is part of the story.** The castle shows children *why* they kept TIPPER in balance. It's the answer to the problem from the intro.
- **Losing can still be fun.** The bright colours, the funny poses and the encouraging voice make game over feel like "try again", not "you failed".
- **Reuse your own style.** The cream frames, the tilted titles and the Boxling heads all come from our UI and the cutscene, so the endings feel like they belong to the same game.

## What's next

- Test with children if they understand both endings without reading the titles.
- Check the timing in Unity, so the game goes back to the idle screen right after the voice-over.
