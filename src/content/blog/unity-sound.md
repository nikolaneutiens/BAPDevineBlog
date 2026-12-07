---
title: "Putting the Sounds in Unity"
description: Ximen made all the sounds, and I hooked them up to the game. Ready voices in the idle screen, footsteps that follow the animation, objects that land on the plank, and music that fades out at the end. With the bugs I ran into along the way.
date: 2026-12-02T18:00:00Z
author: lomme
cover: ./images/unity-sound/cover.jpg
coverAlt: The four Boxlings and a box on TIPPER's plank above the canyon, with the four player cards along the bottom and the progress bar at the top right
tags: [Development]
ai: Claude helped me write the sound scripts and find the bugs. The game footage is a screen recording from Unity.
---

Ximen made all the sounds of the game. In [Sound Design: Before and After](../sound-design/) you can hear them all: the footsteps, the ready voices, the hits, the music. When they were ready, they went into `Assets/Audio` in Unity, in three folders: `idle screen`, `game sounds` and `tutorial`. But nothing played them yet. That was my job.

This is what a round looked like before: objects land on the plank, the Boxlings walk, TIPPER keeps balancing, and you hear nothing at all.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/sound-silent-poster.jpg" style="width: 100%; border-radius: 14px; margin-block: 1.5rem;">
  <source src="../../videos/sound-silent.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

## Where does each sound go?

First, I made a list of every moment that needs a sound, and which script knows when that moment happens. That script is the one that plays it.

| Moment | Sound | Script |
| --- | --- | --- |
| A Boxling wakes up in the idle screen | `wakeup`, then its own voice | `BoxlingReady` |
| A Boxling falls back asleep | `sleep` | `BoxlingReady` |
| The cutscene starts | the idle background stops | `SpelFlow` |
| A Boxling or TIPPER takes a step | `Stap Boxling` / `Stap Tipper` | `BoxlingStappen` / `TipperStappen` |
| An object lands on the plank | `DuckhittingTheGround` / `tonhitground` | `FallingObjectMotion` |
| A Boxling loses a life | `LoseLife` | `BoxlingLevens` |
| A Boxling loses its last life | `death` | `BoxlingLevens` |
| The game ends | music fades out, `fail` when you lose | `SpelEinde` |

## The idle screen: four voices at once

I started with RITS: when he wakes up, he should say something. I added an `AudioClip` field to `BoxlingReady`, the script that knows when a Boxling becomes ready, and played it there.

The first time I pressed Play, I heard **all four voices at once**, before anyone was ready. The Audio Source on each Boxling had **Play On Awake** turned on, and RITS's voice was in the Audio Source itself instead of in my new field. So Unity played the sound the moment the scene started. The fix: turn off Play On Awake, leave the Audio Source empty, and put the sound in the script's field. The Audio Source is only the speaker; the script decides what it plays and when.

Then the sound played **non-stop**, like a hundred times on top of each other. My two new lines were just below the closing `}` of the `if` block instead of inside it. So instead of once, when RITS became ready, they ran every frame, about 60 times a second, for as long as he stayed ready. Moving them one line up fixed it.

```csharp
if (IsReady)
    StartCoroutine(SpeelReadyGeluiden());
else
    StartCoroutine(SpeelUnreadyGeluid());
```

Every Boxling first makes the same short pop, and then its own voice. The pop is only 0.17 seconds long, so a **coroutine** plays it, waits exactly that long, and then plays the voice. The rest of the game doesn't have to wait for it.

```csharp
private IEnumerator SpeelReadyGeluiden()
{
    if (wakeupGeluid != null)
    {
        audioSource.PlayOneShot(wakeupGeluid);
        yield return new WaitForSeconds(wakeupGeluid.length);
    }
    if (readyGeluid != null)
        audioSource.PlayOneShot(readyGeluid);
}
```

Going back to sleep works the same way, with a third field for the landing sound. Because it's in `BoxlingReady`, RITS, SPRIET, KRABBEL and PUK all use the same code. Each one just gets its own voice in the Inspector.

<div class="vo-take"><b>Waking up: pop and voice</b><audio controls preload="none" src="../../audio/sound-design/idle_wake.m4a"></audio></div>
<div class="vo-take"><b>Back to sleep</b><audio controls preload="none" src="../../audio/sound-design/idle_sleep.m4a"></audio></div>

When the countdown is over and the cutscene starts, the forest sound of the idle screen fades out in half a second, so you only hear the cutscene.

## Footsteps that follow the animation

For the steps, I didn't want a timer that plays a sound every half second. Then the steps would keep going when a Boxling stops, and they would be out of sync when it walks faster or slower.

So `BoxlingStappen` and `TipperStappen` look at the walking animation itself. A walk cycle has two steps, so the script plays the step sound twice per cycle: at the start (0) and halfway (0.5). If the animation runs faster, the steps come faster too. There are no steps when:

- the Boxling stands still or only moves a tiny bit (below 15% of its speed);
- it's balancing on the edge or getting hit;
- it has fallen off the plank as a ragdoll.

Four Boxlings walk at the same time, so their steps are a bit quieter (60%). And every step gets a slightly different pitch, up to 8% higher or lower, so it doesn't sound like a machine.

<div class="vo-take"><b>One Boxling step, played four times</b><audio controls preload="none" src="../../audio/sound-design/sb_after.m4a"></audio></div>
<div class="vo-take"><b>One TIPPER step, played four times</b><audio controls preload="none" src="../../audio/sound-design/st_after.m4a"></audio></div>

That pitch trick caused a new bug. The life sounds used the same Audio Source as the steps, so sometimes "losing a life" sounded out of tune, because it got the pitch of the last step. Now `BoxlingLevens` makes its own Audio Source for the life sounds.

## Objects landing on the plank

The duck and the barrel make a sound when they land. `FallingObjectMotion` plays it **only once per object**: the first time it lands on the plank, or on another object that's already lying there. Otherwise, you'd hear it again every time an object bounces or gets pushed.

A hard fall sounds louder than a small tap. The script looks at how fast the object was falling when it hit, and sets the volume between 40% and 100% from that. Each landing also gets a slightly different pitch.

```csharp
float klap = Mathf.Clamp01(Mathf.Abs(collision.relativeVelocity.y) / volleKlapSnelheid);
audioSource.PlayOneShot(landGeluid, landVolume * Mathf.Lerp(0.4f, 1f, klap));
```

<div class="vo-take"><b>The duck lands</b><audio controls preload="none" src="../../audio/sound-design/duck-hit.m4a"></audio></div>

## Lives, death and the end

When a Boxling gets hit, `BoxlingLevens` plays the life sound. At the last life, only the death sound plays, so the two don't sound through each other.

<div class="vo-take"><b>Losing a life</b><audio controls preload="none" src="../../audio/sound-design/lose-life.m4a"></audio></div>
<div class="vo-take"><b>Death</b><audio controls preload="none" src="../../audio/sound-design/death.m4a"></audio></div>

At the end, `SpelEinde` takes over. The game music fades out in one second, whether the plank tipped over, everyone died, or the players won. When they lose, `fail` plays right away, while they're still falling, before the game over animation starts.

<div class="vo-take"><b>Fail</b><audio controls preload="none" src="../../audio/sound-design/fail.m4a"></audio></div>

While I was there, I also swapped the still GAME OVER image for the new [game over and victory animations](../victory-gameover/). They play over the blurred game, just like the image did. The original videos had a black background and were 4K, about 800 MB each. Claude converted them to 1080p `.webm` files with a transparent background, of about 4.5 MB each, so you can still see the blurred canyon behind them.

## What's next

- **The box doesn't have a landing sound yet.** Only the duck and the barrel have one. We still need a cardboard sound for the box.
- **Test it on the real speakers.** Everything was tuned on my laptop. In the cabinet, with a speaker and noisy children around it, the balance between music, steps and voices will be different.
- **Record a round with sound.** All the clips in this post are separate files. A recording of the whole game would show how it all sounds together.

## What I'm taking with me

- **The Audio Source is the speaker, not the sound.** Keep it empty, turn off Play On Awake, and let the script decide what plays.
- **Watch where your code is.** One line outside the `if` turned one sound into sixty per second.
- **Let the sound follow what you see.** Steps from the animation and volume from the impact stay in sync without any extra timing.
- **Give sounds their own speaker.** When one sound changes the pitch, other sounds on the same Audio Source change with it.
