---
title: "Finishing the Intro Cutscene"
description: From pencil sketches to six coloured drawings, taped to a cardboard table in Blender. How the scene and the camera were built, the full video, and three versions of the voice-over, scene by scene.
date: 2026-11-30T14:00:00Z
author: ximen
cover: ./images/cutscene-process/cover.webp
coverAlt: The first drawing of the intro cutscene, the island of the Boxlings floating above the valley, taped in a cardboard frame on a cardboard table with pencils around it
tags: [Design, Development]
ai: The voice-over was generated with AI (ElevenLabs), and the test voice with the Mac's built-in voice. AI (Claude) helped write this post.
---

In [Making the Intro Cutscene](../cutscene/), we chose the scenes for our intro and the idea behind it: the story is told with photos that lie on a table, and the camera moves from one photo to the next. Lomme then put a [test version in Unity](../cutscene-unity/), with only two finished drawings. Now the whole cutscene is finished: six coloured drawings, a cardboard table in Blender, and a voice-over that tells the story.

## The full video

<video controls playsinline preload="metadata" poster="../../videos/intro-cutscene-final-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/intro-cutscene-final.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

The cutscene lasts 25 seconds. That's a bit longer than the 20 seconds we planned, but the voice-over needed the room: when we squeezed it into 20 seconds, the narrator had to talk so fast that the story got lost.

## The drawings

Every scene started as a pencil sketch. When the sketch worked, it got its colours. Here they are next to each other:

<div class="scene-grid" style="grid-template-columns: repeat(2, minmax(0, 1fr));">
  <figure><img src="../../images/cutscene-process/scene-1-sketch.webp" alt="Scene 1 as a pencil sketch: a castle on a floating island, with ropes to the cliffs" loading="lazy" /><figcaption>1. The island, sketch</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-1.webp" alt="Scene 1 in colour: the cardboard castle on its floating island above the valley at sunrise" loading="lazy" /><figcaption>1. The island, colour</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-2-sketch.webp" alt="Scene 2 as a pencil sketch: four sleeping box characters on a plank" loading="lazy" /><figcaption>2. Setting out, sketch</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-2.webp" alt="Scene 2 in colour: the four Boxlings with their hats on the plank on Tipper's back" loading="lazy" /><figcaption>2. Setting out, colour</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-3-sketch.webp" alt="Scene 3 as a pencil sketch: the Boxlings and Tipper in the cardboard forest, one of them carrying a club full of supplies" loading="lazy" /><figcaption>3. The forest, sketch</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-3.webp" alt="Scene 3 in colour: KRABBEL, RITS, SPRIET and PUK collecting supplies in the cardboard forest, with Tipper behind them" loading="lazy" /><figcaption>3. The forest, colour</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-4-sketch.webp" alt="Scene 4 as a pencil sketch: Tipper walks back over a rope with the Boxlings and supplies" loading="lazy" /><figcaption>4. The way back, sketch</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-4.webp" alt="Scene 4 in colour: Tipper walks over the plank bridge with the Boxlings on the plank above his head" loading="lazy" /><figcaption>4. The way back, colour</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-5-sketch.webp" alt="Scene 5 as a pencil sketch: glowing eyes between the trees on the edge of a cliff" loading="lazy" /><figcaption>5. The forest creatures, sketch</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-5.webp" alt="Scene 5 in colour: red eyes in the dark between the green cardboard trees" loading="lazy" /><figcaption>5. The forest creatures, colour</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-6-sketch.webp" alt="Scene 6 as a pencil sketch: Tipper tips over on the rope" loading="lazy" /><figcaption>6. Tipper wobbles, sketch</figcaption></figure>
  <figure><img src="../../images/cutscene-process/scene-6.webp" alt="Scene 6 in colour: Tipper wobbles on the bridge while a barrel and a traffic cone fly at him" loading="lazy" /><figcaption>6. Tipper wobbles, colour</figcaption></figure>
</div>

### Timelapses

Every drawing was recorded while it was made. In these timelapses you can see each scene grow from the first lines to the finished picture, in about 30 seconds each:

<div class="scene-grid timelapse-grid">
  <figure><video controls playsinline preload="none" poster="../../videos/scene-1-timelapse.jpg" style="width: 100%; border-radius: 10px; display: block;"><source src="../../videos/scene-1-timelapse.mp4" type="video/mp4" /></video><figcaption>1. The island</figcaption></figure>
  <figure><video controls playsinline preload="none" poster="../../videos/scene-2-timelapse.jpg" style="width: 100%; border-radius: 10px; display: block;"><source src="../../videos/scene-2-timelapse.mp4" type="video/mp4" /></video><figcaption>2. Setting out</figcaption></figure>
  <figure><video controls playsinline preload="none" poster="../../videos/scene-3-timelapse.jpg" style="width: 100%; border-radius: 10px; display: block;"><source src="../../videos/scene-3-timelapse.mp4" type="video/mp4" /></video><figcaption>3. The forest</figcaption></figure>
  <figure><video controls playsinline preload="none" poster="../../videos/scene-4-timelapse.jpg" style="width: 100%; border-radius: 10px; display: block;"><source src="../../videos/scene-4-timelapse.mp4" type="video/mp4" /></video><figcaption>4. The way back (the recording stops before the background got its colour)</figcaption></figure>
  <figure><video controls playsinline preload="none" poster="../../videos/scene-5-timelapse.jpg" style="width: 100%; border-radius: 10px; display: block;"><source src="../../videos/scene-5-timelapse.mp4" type="video/mp4" /></video><figcaption>5. The forest creatures</figcaption></figure>
  <figure><video controls playsinline preload="none" poster="../../videos/scene-6-timelapse.jpg" style="width: 100%; border-radius: 10px; display: block;"><source src="../../videos/scene-6-timelapse.mp4" type="video/mp4" /></video><figcaption>6. Tipper wobbles</figcaption></figure>
</div>

A few things changed between the sketches and the colour versions. The rope became the [cardboard bridge](../cardboard-bridge/) that Tipper walks on in the game, and in the last scene the barrel and the traffic cone from our [falling objects](../falling-objects/) fly at him. That way the cutscene shows the same world, and the same danger, as the game that comes right after it.

## The table in Blender

The drawings don't just fill the screen. They lie as photos on a table, like someone is telling the story with pictures they made. I built that table in Blender:

- **A cardboard table top**, with the same old cardboard material as the rest of our world.
- **Six photos in cardboard frames.** Every drawing sits in its own frame, held down with two pieces of tape. The frames are all turned a little, so they don't look perfectly lined up.
- **Things lying around**: coloured pencils, two markers, a pair of scissors, crumpled paper, cardboard snippets and cardboard leaves and tree pieces from the game world. They fill the gaps between the photos and come into view when the camera moves.
- **Warm light**: a low, warm sun from the side, and a soft light from above, so the tape and the paper balls cast small shadows.

This is the whole table seen from above. The red line is the path of the camera, from photo 1 to photo 6:

![The whole cardboard table seen from above: six photos in cardboard frames, with pencils, scissors, crumpled paper and leaves around them. A red line with the numbers 1 to 6 shows how the camera moves from photo to photo](./images/cutscene-process/table-overview.webp)

## The camera

There is one camera, which looks straight down at the table. For every photo, it does the same thing:

1. **It stays still** for about 1.6 seconds above the photo, so you have time to look at the drawing.
2. **It moves to the next photo** in about 2 seconds. On the way, it rises a little and turns to the angle of the next photo, so the photo is straight in the picture when the camera arrives.

Rising a little in the middle of every move makes it feel like someone lifts a camera from one photo to the next, instead of a machine sliding over the table. During the move, you also see the table itself, with the pencils, scissors and paper:

![The camera halfway between two photos: the drawing of Tipper on the bridge on the right, the edge of the previous photo on the left, with a marker and paper on the table between them](./images/cutscene-process/camera-move.webp)

I rendered the animation frame by frame in Blender (1920 × 1080, 24 frames per second). In After Effects, those frames were put together with the voice-over and the music into the final video.

## The voice-over

The story has to be clear without any text on screen, so a narrator tells it. The voice-over went through three versions:

1. **Mac voice.** First, I used the voice that's built into the Mac. It sounds flat, but it was quick to make, and it showed us how long every sentence takes, so we could time the sentences to the photos.
2. **First ElevenLabs version.** Then we generated the same sentences with ElevenLabs, with a Flemish narrator voice. With small tags like "slowly" or "urgently", you can tell the voice how to say a sentence. Every sentence now sounded like a real story, but the story itself still wasn't clear enough. Why do they go over the bridge? Why to the forest? And who is in the forest?
3. **Final version.** So we rewrote sentences 2 to 6. Now they say exactly what happens: the island is too small, so they cross the bridge to find material in the forest, and the creatures of the forest don't want them to take it. The last sentence uses the name of the game, *Samen in Balans*, and tells the players what to do. We tried a lot of takes for that one: too calm, then too extreme, until it sounded a little stressed, but in the same atmosphere as the rest.

Listen to the three versions of every scene to hear the difference:

<div class="vo-scene">
  <img src="../../images/cutscene-process-thumbs/scene-1.webp" alt="" loading="lazy" />
  <div>
    <h3>Scene 1: the island</h3>
    <div class="vo-take"><b>1. Mac voice (timing test)</b><q lang="nl">Hoog boven de vallei zweeft het eiland van de Boxlings…</q><audio controls preload="none" src="../../audio/cutscene/mac-1.m4a"></audio></div>
    <div class="vo-take"><b>2. First ElevenLabs version</b><q lang="nl">Hoog boven de vallei zweeft het eiland van de Boxlings…</q><audio controls preload="none" src="../../audio/cutscene/elevenlabs-first-1.mp3"></audio></div>
    <div class="vo-take"><b>3. Final version</b><q lang="nl">Hoog boven de vallei zweeft het eiland van de Boxlings…</q><audio controls preload="none" src="../../audio/cutscene/final-1.mp3"></audio></div>
    <p><small>High above the valley floats the island of the Boxlings…</small></p>
  </div>
</div>

<div class="vo-scene">
  <img src="../../images/cutscene-process-thumbs/scene-2.webp" alt="" loading="lazy" />
  <div>
    <h3>Scene 2: setting out</h3>
    <div class="vo-take"><b>1. Mac voice (timing test)</b><q lang="nl">Maar het is te klein geworden. Dus gaan ze op pad, op de rug van Tipper.</q><audio controls preload="none" src="../../audio/cutscene/mac-2.m4a"></audio></div>
    <div class="vo-take"><b>2. First ElevenLabs version</b><q lang="nl">Maar het is te klein geworden. Dus gaan ze op pad, op de rug van Tipper.</q><audio controls preload="none" src="../../audio/cutscene/elevenlabs-first-2.mp3"></audio></div>
    <div class="vo-take"><b>3. Final version</b><q lang="nl">Maar hun rijk is te klein. Dus gaan ze met Tipper over de brug naar het bos.</q><audio controls preload="none" src="../../audio/cutscene/final-2.mp3"></audio></div>
    <p><small>But their kingdom is too small. So they cross the bridge to the forest with Tipper.</small></p>
  </div>
</div>

<div class="vo-scene">
  <img src="../../images/cutscene-process-thumbs/scene-3.webp" alt="" loading="lazy" />
  <div>
    <h3>Scene 3: the forest</h3>
    <div class="vo-take"><b>1. Mac voice (timing test)</b><q lang="nl">Diep in het bos verzamelen ze alles wat ze kunnen dragen.</q><audio controls preload="none" src="../../audio/cutscene/mac-3.m4a"></audio></div>
    <div class="vo-take"><b>2. First ElevenLabs version</b><q lang="nl">Diep in het bos verzamelen ze alles wat ze kunnen dragen.</q><audio controls preload="none" src="../../audio/cutscene/elevenlabs-first-3.mp3"></audio></div>
    <div class="vo-take"><b>3. Final version</b><q lang="nl">Daar zoeken ze materiaal om hun eiland groter te maken.</q><audio controls preload="none" src="../../audio/cutscene/final-3.mp3"></audio></div>
    <p><small>There they look for material to make their island bigger.</small></p>
  </div>
</div>

<div class="vo-scene">
  <img src="../../images/cutscene-process-thumbs/scene-4.webp" alt="" loading="lazy" />
  <div>
    <h3>Scene 4: the way back</h3>
    <div class="vo-take"><b>1. Mac voice (timing test)</b><q lang="nl">Zwaar beladen stapt Tipper terug… voetje voor voetje.</q><audio controls preload="none" src="../../audio/cutscene/mac-4.m4a"></audio></div>
    <div class="vo-take"><b>2. First ElevenLabs version</b><q lang="nl">Zwaar beladen stapt Tipper terug… voetje voor voetje.</q><audio controls preload="none" src="../../audio/cutscene/elevenlabs-first-4.mp3"></audio></div>
    <div class="vo-take"><b>3. Final version</b><q lang="nl">Volgeladen stapt Tipper terug over de wiebelige brug, met de Boxlings op zijn rug.</q><audio controls preload="none" src="../../audio/cutscene/final-4.mp3"></audio></div>
    <p><small>Fully loaded, Tipper walks back over the wobbly bridge, with the Boxlings on his back.</small></p>
  </div>
</div>

<div class="vo-scene">
  <img src="../../images/cutscene-process-thumbs/scene-5.webp" alt="" loading="lazy" />
  <div>
    <h3>Scene 5: the forest creatures</h3>
    <div class="vo-take"><b>1. Mac voice (timing test)</b><q lang="nl">Maar… ze zijn niet alleen…</q><audio controls preload="none" src="../../audio/cutscene/mac-5.m4a"></audio></div>
    <div class="vo-take"><b>2. First ElevenLabs version</b><q lang="nl">Maar… ze zijn niet alleen…</q><audio controls preload="none" src="../../audio/cutscene/elevenlabs-first-5.mp3"></audio></div>
    <div class="vo-take"><b>3. Final version</b><q lang="nl">Maar de wezens van het bos willen niet dat ze hun spullen meenemen…</q><audio controls preload="none" src="../../audio/cutscene/final-5.mp3"></audio></div>
    <p><small>But the creatures of the forest don't want them to take their things…</small></p>
  </div>
</div>

<div class="vo-scene">
  <img src="../../images/cutscene-process-thumbs/scene-6.webp" alt="" loading="lazy" />
  <div>
    <h3>Scene 6: Tipper wobbles</h3>
    <div class="vo-take"><b>1. Mac voice (timing test)</b><q lang="nl">Snel! Hou Tipper samen in balans!</q><audio controls preload="none" src="../../audio/cutscene/mac-6.m4a"></audio></div>
    <div class="vo-take"><b>2. First ElevenLabs version</b><q lang="nl">Snel! Hou Tipper samen in balans!</q><audio controls preload="none" src="../../audio/cutscene/elevenlabs-first-6.mp3"></audio></div>
    <div class="vo-take"><b>3. Final version</b><q lang="nl">Houd Tipper samen in balans, en breng iedereen veilig thuis!</q><audio controls preload="none" src="../../audio/cutscene/final-6.mp3"></audio></div>
    <p><small>Keep Tipper in balance together, and bring everyone home safely!</small></p>
  </div>
</div>

## What's next

- Play the final video in Unity, in place of the test version.
- Test with children whether they understand the story, and whether they know what to do when the game starts.
- Make the ending cutscene in the same style, so the story also has an end.

## What I'm taking with me

- **Test the timing with a quick voice.** The flat Mac voice wasn't nice to listen to, but it told us how much story fits in the video before we spent time on the real voice.
- **A clear story beats a nice sentence.** The first ElevenLabs version sounded good, but it skipped the "why". The final sentences are simpler, and they explain much more.
- **Small movement makes it feel handmade.** The tape, the crooked frames and the camera that rises a little between photos make the cutscene feel like the cardboard world of the game.
