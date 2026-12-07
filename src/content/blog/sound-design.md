---
title: "Sound Design: Before and After"
description: All the sounds of Samen in Balans, from a test mix in Audition to sound files that are ready for Unity. Footsteps, the idle screen, the countdown, the transition, the tutorial voice and the music, with before and after versions to listen to.
date: 2026-12-07T12:00:00Z
author: ximen
cover: ./images/sound-design/cover.webp
coverAlt: Four waveforms on a beige background, in red, green, blue and yellow, labelled Boxling footsteps, Countdown, Goedzo! Super! Top! and Tutorial music
tags: [Design, Development]
ai: Most sound effects, the voice and the music were generated with AI (ElevenLabs), and a few sounds were downloaded from Freesound. The mixing was done in Adobe Audition. Claude helped cut, time and level the sounds, and helped write this post.
---

A game for children needs sound. When a Boxling steps, gets hit or wakes up, you should *hear* it. For the tutorial it matters even more: the children can't read yet, so a voice has to tell them what to do. In this post, we go through all the sounds of the game. For most of them we made more than one version, so you can listen to the before and after versions.

## Starting with a test mix

We didn't start in Unity. First, we took a screen recording of the game and put sounds under it in **Adobe Audition**, as if it was the real game: footsteps, boxes landing on the plank, a box hitting RITS, a heart that disappears, game over. Some sounds came from free libraries like Freesound, and the rest we generated with **ElevenLabs Sound Effects** by describing the sound in a short prompt.

This way, we could hear which sounds fit our cardboard style before anything was built. We removed what we didn't like, and only the sounds that stayed in the mix went to Unity, each with a clear name like `SFX_Box_LandOnPlank` or `SFX_Boxling_Ouch`.

## Footsteps: one step instead of a loop

The footsteps are the sound you hear the most, so we spent the most time on them. Our first footsteps from ElevenLabs were a **loop of walking**: 5 seconds for the Boxlings and 10 seconds for TIPPER. That works under a video, but not in the game. There, every step happens when a child presses a foot switch, so the sound has to start at the exact moment the foot touches the ground.

So we cut **one single step** out of each recording: 0.50 s for a Boxling and 0.52 s for TIPPER. We took the most average step, not the loudest or the quietest, and removed the silence at the start, so the sound starts right away. In Unity, the same step plays with a slightly different pitch each time, so it doesn't sound like the same sound over and over.

<div class="vo-take"><b>Before: Boxling walking loop</b><audio controls preload="none" src="../../audio/sound-design/sb_before.m4a"></audio></div>
<div class="vo-take"><b>After: one Boxling step, played four times</b><audio controls preload="none" src="../../audio/sound-design/sb_after.m4a"></audio></div>
<div class="vo-take"><b>Before: TIPPER walking loop</b><audio controls preload="none" src="../../audio/sound-design/st_before.m4a"></audio></div>
<div class="vo-take"><b>After: one TIPPER step, played four times</b><audio controls preload="none" src="../../audio/sound-design/st_after.m4a"></audio></div>

## The idle screen

On the [idle screen](../idle-screen/), the Boxlings sleep until a child steps on their foot box. We wanted that moment to feel like a small reward. When a Boxling wakes up, you hear a **pop** with its jump, followed by a short happy voice. We generated several short shouts ("Yay!" and other single words) and kept four. The game picks one at random, so you don't hear the same word four times when all the children step on at once.

When nobody plays for a while, the Boxlings fall back asleep and land on the ground with a soft **bounce**. Under all of it, there's a quiet **forest** ambience that loops every 10 seconds.

<div class="vo-take"><b>Waking up: pop and voice</b><audio controls preload="none" src="../../audio/sound-design/idle_wake.m4a"></audio></div>
<div class="vo-take"><b>The four ready voices</b><audio controls preload="none" src="../../audio/sound-design/idle_ready.m4a"></audio></div>
<div class="vo-take"><b>Back to sleep: landing</b><audio controls preload="none" src="../../audio/sound-design/idle_sleep.m4a"></audio></div>
<div class="vo-take"><b>Forest ambience</b><audio controls preload="none" src="../../audio/sound-design/idle_forest.m4a"></audio></div>

## Hits, lives and losing

During the game, objects fall on the plank. Each one needs a sound that you can recognise without looking: a box that **hits the ground**, the **duck** that lands, a **heart** that disappears when a Boxling gets hit, and the sounds when the game is lost. These are short on purpose (around half a second), so they don't pile up when a lot happens at once.

<div class="vo-take"><b>Box hits the ground</b><audio controls preload="none" src="../../audio/sound-design/box-hit.m4a"></audio></div>
<div class="vo-take"><b>The duck hits the ground</b><audio controls preload="none" src="../../audio/sound-design/duck-hit.m4a"></audio></div>
<div class="vo-take"><b>Losing a life</b><audio controls preload="none" src="../../audio/sound-design/lose-life.m4a"></audio></div>
<div class="vo-take"><b>Death</b><audio controls preload="none" src="../../audio/sound-design/death.m4a"></audio></div>
<div class="vo-take"><b>Fail</b><audio controls preload="none" src="../../audio/sound-design/fail.m4a"></audio></div>

## The transition

Between the screens, there's a transition where cardboard blocks slide in, the hats of SPRIET, PUK, KRABBEL and RITS land one by one, and the blocks slide away again. We had two separate sounds for it: a cardboard sound and a bubbly pop. We went through the video frame by frame and put every sound on its moment: the cardboard sliding in, **one pop per hat**, each a little higher, and the cardboard sliding out. In Audition, we then cut away the parts that were too much, like some low "boops" under the falling hats. The result is one file of exactly 4 seconds, as long as the video.

<div class="vo-take"><b>Transition</b><audio controls preload="none" src="../../audio/sound-design/transition.m4a"></audio></div>

## The countdown

Before the game starts, the screen counts down: 3, 2, 1. We downloaded a countdown sound, but it didn't fit. It was 8.6 seconds long, with **2 seconds** between the beeps and silence at the start. Our countdown changes every second.

So we rebuilt it: two low beeps and one high beep, each **exactly 1.000 second** apart, starting right on the first beep. Now the sound fits the numbers on the screen, and the high beep tells you the game starts now.

![Two waveforms. Top: the original countdown download with four beeps, 2 seconds apart. Bottom: the new countdown with three beeps exactly 1 second apart, labelled 3, 2 and 1](./images/sound-design/countdown.webp)

<div class="vo-take"><b>Before: the downloaded countdown</b><audio controls preload="none" src="../../audio/sound-design/cd_before.m4a"></audio></div>
<div class="vo-take"><b>After: 3, 2, 1</b><audio controls preload="none" src="../../audio/sound-design/cd_after.m4a"></audio></div>

## A voice for the tutorial

For the [intro cutscene](../cutscene-process/), we already used a Flemish narrator voice from ElevenLabs: Hans Claesen. We used the same voice for the tutorial, the victory and the game over, so the game has one voice that guides the children all the way through.

<div class="vo-take"><b>Victory</b><audio controls preload="none" src="../../audio/sound-design/victory.m4a"></audio></div>
<div class="vo-take"><b>Game over</b><audio controls preload="none" src="../../audio/sound-design/lost.m4a"></audio></div>

### More than one "Goedzo!"

When a child does a tutorial step right, the voice says **"Goedzo!"**. After a few steps, the same word over and over gets boring, so we added two more: **"Super!"** and **"Top!"**.

The first new versions didn't sound right. They sounded less natural and less Flemish than the original. Looking back in the ElevenLabs history, we found out why: "Goedzo!" was made with the newer **Eleven v4** model and the tag `[friendly]`, while the new ones were made with an older model. With the exact same settings (`[friendly] Super` and `[friendly] Top`), they sound like they belong together. We also gave all three the same volume and the same silence before and after, so they're interchangeable in Unity.

<div class="vo-take"><b>Goedzo! · Super! · Top!</b><audio controls preload="none" src="../../audio/sound-design/confirms.m4a"></audio></div>

### The first tutorial step, rewritten

During testing, the first tutorial step wasn't always clear. The children didn't understand that they had to press the button with **one foot** and keep the **other foot in the air**. The old sentence also had three instructions in one breath, and the voice was quieter and duller than the rest.

<q lang="nl">Kijk eens boven je Boxling! Zie je die knop? Druk met je voet op diezelfde knop… zo stap je van kant naar kant!</q>

We rewrote it so it says exactly what to do, in short pieces with a pause in between:

<q lang="nl">Zie je de knop boven je Boxling? … Eén voet erop… de andere in de lucht! … Zo beweeg je van kant naar kant!</q>

The new version is about the same length, but with longer pauses, so the children have time to look and move. We also made the voice a bit louder and clearer, so it stands out above the music.

<div class="vo-take"><b>Before</b><audio controls preload="none" src="../../audio/sound-design/t1_old.m4a"></audio></div>
<div class="vo-take"><b>After</b><audio controls preload="none" src="../../audio/sound-design/t1_new.m4a"></audio></div>

## Music for the game and the tutorial

The game music was made with **ElevenLabs Music**: playful but tense adventure music, with pizzicato, marimba, a funky bassline, toms and bongos, at **130 BPM**. That's perfect while you're trying to keep TIPPER in balance, but too exciting for the tutorial, where the children have to listen to the voice.

So we made a tutorial track from the same prompt, with the same instruments but **without the tension**: no build-ups, no suspenseful turns, a slower **110 BPM**, and a lot less going on, so there's room for the voice. It's in C major, which uses the same notes as the A minor of the game music, so going from the tutorial to the game sounds natural.

<div class="vo-take"><b>Game music</b><audio controls preload="none" src="../../audio/sound-design/music_game.m4a"></audio></div>
<div class="vo-take"><b>Tutorial music</b><audio controls preload="none" src="../../audio/sound-design/music_tutorial.m4a"></audio></div>

The tutorial can take as long as the children need, so the music has to **loop** without you hearing where it starts again. The generated track ended with a fade-out, so we looked for two moments in the song that sound almost the same and are exactly **48 bars** apart. We cut the loop between those two moments with a short crossfade, and lined up the beat to the millisecond, so the rhythm doesn't stumble at the seam. Below, you hear the end of the loop going straight into the start.

<div class="vo-take"><b>The loop seam: end, then start again</b><audio controls preload="none" src="../../audio/sound-design/music_loopseam.m4a"></audio></div>

## What we're taking with us

- **Make a test mix first.** Putting sounds under a video in Audition showed us quickly what fits, before anything was built in Unity.
- **Game sounds are single sounds.** A walking loop works in a video, but in the game, every step has to start the moment a foot comes down.
- **Timing is part of the sound.** The countdown and the transition only felt right once every beep and pop landed on its frame.
- **Keep your settings.** The new "Super!" and "Top!" only matched "Goedzo!" once we used the exact same model and tag. Writing those down saves a lot of tries.
- **Test the voice with children.** The first tutorial step sounded fine to us, but children only understood it once it said exactly what to do with their feet.

## What's next

- Test the new first tutorial step and the tutorial music with children.
- Turn the music down while the voice talks, so the instructions are always clear.
