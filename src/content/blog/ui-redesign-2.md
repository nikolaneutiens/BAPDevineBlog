---
title: "Redesigning the UI, Part 2"
description: The second round of our UI redesign. Sharper cardboard shapes, feet that show which pedals to stand on, pedal arrows above the Boxlings themselves, and new screens for the tutorial, leaving the game, game over and winning.
date: 2026-12-02T12:00:00Z
author: nikola
cover: ./images/ui-redesign-2/game.webp
coverAlt: All four Boxlings on the plank above the canyon, each with a speech bubble showing their pedal arrows, a red warning sign at the top, a progress bar with a flag on the right and four player cards with diamonds along the bottom
tags: [Design]
ai: The UI was designed by hand in Figma, without AI. AI (Claude) helped put the screenshots together and write this post.
---

In [Redesigning the UI](../ui-redesign/), we put our first UI elements on top of the real game and made them smaller and calmer. Since then, the game itself grew a lot: there is a tutorial, a cutscene, falling objects and an ending. So we went through the UI again. This post shows where we started and what it looks like now.

## Where we came from

The first UI was worked out in [Designing the UI Elements](../ui-elements/): big player cards with hearts, P1 to P4 labels and a cardboard countdown.

![The first in-game mockup with four big player cards along the bottom, a big blue GO!!! in the middle and a 1/4 player count in the top right](./images/ui-elements/in-game-mockup.webp)

In the first redesign, the cards became smaller, the hearts became diamonds and the idle screen got a speech bubble and a countdown banner.

![The idle screen after the first redesign, with a rounded banner "We starten in 25s", a speech bubble "Sta op een platform om mee te doen!", a check mark above KRABBEL and a 1/4 player count](./images/ui-redesign/idle-5-countdown-banner.webp)

![The game after the first redesign, with four player cards along the bottom, each with three diamonds and a left and right arrow under the head](./images/ui-redesign/game-four-cards.webp)

That worked, but a few things kept coming back when we looked at it on the big screen:

- The **rounded shapes** looked soft and a bit like a phone app. They didn't feel like cardboard.
- Children had to **read** to know what to do: "Sta op een platform om mee te doen!" means nothing to a child who can't read yet.
- The **pedal arrows** sat in the bottom corners, far away from the Boxling they belong to. To check their arrows, children had to look away from the plank.

## A new style: cut-out cardboard

The first change is visible everywhere. All the round pills are gone. Every element is now a cream shape with **cut-off corners** and a dark edge underneath, as if it was cut out of a box with scissors. The text uses a bolder, sharper font. The banner at the top, the speech bubbles, the player cards and the warning signs all use the same shape, so the whole UI looks like one set.

## The idle screen: feet instead of words

![The new idle screen with a banner "We starten in 10s", the logo, a speech bubble with two feet above every sleeping Boxling, a check mark above SPRIET and a row of player icons at the bottom](./images/ui-redesign-2/idle.webp)

- **Feet instead of a sentence.** The speech bubble with text is gone. Instead, every sleeping Boxling has a small bubble with **two feet**. When a child stands on one pedal, that foot turns into the Boxling's colour. RITS has his left foot red, KRABBEL his right foot blue. When both feet are coloured, the Boxling wakes up. A child sees what to do without reading anything.
- **A shorter countdown.** The banner now says "We starten in 10s" (we start in 10 seconds) instead of 25. During our tests, 25 seconds felt long for children who were already standing on the foot box.
- **Players as icons.** The "1/4" is replaced by a row of little player icons: one, two, three and four players. The ones that have joined turn green, so you see at a glance how many friends are already in.

## In the game: the arrows move to the Boxlings

![All four Boxlings on the plank, each with a speech bubble showing their left and right arrow, a red warning sign at the top, a progress bar with a flag on the right and four player cards along the bottom](./images/ui-redesign-2/game.webp)

This screen shows **all the elements at once**, so you can see them side by side. In the real game, they won't all be visible at the same time. Most of them only show up when they're needed: the warning sign only before an object falls, and the feet with the exclamation mark only when a child isn't standing on their foot box.

This is the biggest change.

- **Pedal arrows above the Boxlings.** The left and right arrow moved out of the player card into a speech bubble right above each Boxling. The arrow of the pedal you press lights up in your colour. Now the children look at their Boxling and their pedals at the same time.
- **Simpler player cards.** What stays in the corners is only the head and three diamonds. A lost life turns into a pale diamond, so you still see how many you had.
- **Feet with a warning.** When a child steps off their foot box, a bubble with two grey feet and a red exclamation mark appears above their card. The grey feet mean that this Boxling's player isn't standing in their place. As long as everyone stands on their foot box, the bubble is gone. In the screenshot, it shows above two cards only to show what it looks like. That way the other children see straight away who left, and can call them back.
- **A warning before something falls.** A red sign with an exclamation mark shows where the next object will fall from the sky. Children get a second to get ready, instead of being surprised.
- **How far is it still?** On the right, a progress bar shows how far TIPPER has walked. The flag at the top is the end of the canyon. The bar fills up in red while you walk, so children can see they're getting close.

## Leaving the game

![A paused screen with a big cream sign "Keer terug op het platform!", a red exclamation mark, the text "Spel verlaten in 10s" and the four Boxling heads with grey feet and exclamation marks above them](./images/ui-redesign-2/leave.webp)

What if a child walks away in the middle of the game? Then the game pauses and a big sign says **"Keer terug op het platform!"** (come back to the platform). Under it, "Spel verlaten in 10s" counts down how long the others still wait. The Boxling heads under it use the same feet with an exclamation mark as in the game, so everyone sees who has to come back.

## The tutorial

Before the real game starts, the tutorial from [Sketching an In-Game Tutorial](../tutorial-storyboard/) teaches the controls in short steps. Every step has one big instruction in a banner at the top, and uses the elements of the game itself, so children already know them when the real game starts.

![The tutorial in a cardboard frame, with a banner "Tutorial" at the top, the four Boxlings on the plank, TIPPER underneath and a progress bar on the right](./images/ui-redesign-2/tut-title.webp)

**"Sta op de juiste knop!"** (stand on the right button): the pedal bubbles appear above every Boxling, and children learn that the coloured arrow is the pedal they have to press.

![The tutorial step "Sta op de juiste knop!" with a pedal bubble above each of the four Boxlings](./images/ui-redesign-2/tut-buttons.webp)

**"Ga naar je plek!"** (go to your spot): pale Boxling heads show the spot on the plank where each Boxling has to walk to, so the plank stays in balance.

![The tutorial step "Ga naar je plek!" with a pale head of each Boxling on the plank next to the real Boxlings](./images/ui-redesign-2/tut-place.webp)

**"Duw de doos eraf!"** (push the box off): the warning sign appears first, then a box lands on the plank with the sign above it. The children have to push it off together.

![The tutorial step "Duw de doos eraf!" with a blue box on the plank and a red warning sign above it](./images/ui-redesign-2/tut-box.webp)

The whole tutorial sits inside a **cardboard frame**, so it's clear that this is practice and not the real game yet.

## The cutscene, game over and winning

During the [intro cutscene](../cutscene-process/), a thin bar at the bottom shows how far the cutscene is, so the children know it won't take long before they can play.

![The intro cutscene in a cardboard frame on a craft table, with the four Boxlings asleep on TIPPER and a progress bar at the bottom](./images/ui-redesign-2/cutscene.webp)

The game ends in one of two big signs. Both are tilted cardboard signs, in the same style as the rest of the UI:

- **GAME OVER** in red, with the skull from the [first sketches](../ui-sketches/) in the middle.
- **JE HEBT HET GEHAALD** (you made it) in green, with the heads of all four Boxlings around it, as if they're celebrating together.

![A tilted cardboard sign "GAME OVER" in red letters with a grey skull in the middle, on top of the game](./images/ui-redesign-2/gameover.webp)

![A tilted cardboard sign "JE HEBT HET GEHAALD" in green letters with the heads of the four Boxlings around it, on top of the game](./images/ui-redesign-2/win.webp)

## Every element on its own

The screens above show the elements in place. Here they are one by one, with what they do and why they look the way they do.

### The countdown banner

![The dark brown banner "We starten in 10s" with cream letters and cut-off bottom corners](./images/ui-redesign-2/el-banner.webp)

**What:** a dark brown banner that hangs from the top of the idle screen and counts down to the start of the game.

**Why:** it tells the children who are ready how long they still have to wait, and tells the others that they can still join. It's the only dark element on the idle screen, so it stands out against the light forest without needing a bright colour.

### The feet bubbles

![Three speech bubbles with two feet each: one with the left foot red, one with the right foot blue and one with both feet grey](./images/ui-redesign-2/el-idle-feet.webp)

**What:** a speech bubble with two feet above every sleeping Boxling. A foot turns into the Boxling's colour when a child stands on that pedal.

**Why:** children who can't read yet still understand feet. The colour links the bubble to the Boxling and to the foot box with the same colour, and it shows which foot is still missing. Because the bubble always shows two feet, it also makes clear that a child has to stand on the foot box with **both feet** to wake their Boxling up.

### The check mark

![A bright green check mark with a cream border](./images/ui-redesign-2/el-check.webp)

**What:** a green check mark that pops up above a Boxling when he's awake and ready.

**Why:** it's the confirmation for the child: "you're in". Green means "OK" almost everywhere, and this bright green is much lighter than SPRIET's olive green, so it doesn't look like it belongs to one player.

### The player count

![A cream bar with a green player icon, a small green flag, and icons for two, three and four players in dark brown](./images/ui-redesign-2/el-player-count.webp)

**What:** four little icons for one, two, three and four players. The number of players who joined turns green, and a small flag marks the two players you need to start.

**Why:** this was a hard element to show with numbers. You need at least two players to start, and at most four can play. With numbers, that's never fully clear: "1/4" makes it look like you have to wait for three more friends, and "1/2" hides that two more can still join. On top of that, "1/4" is a fraction, and young children don't read fractions. So we solved it with icons: people are easier to count, the row always shows all four places, so you see the maximum, and the flag marks the minimum, so you see at a glance if one more friend is needed.

### The pedal bubbles

![Four speech bubbles with a left and a right arrow, in green, orange, blue and red, with the left arrow lit up and the right arrow dark](./images/ui-redesign-2/el-pedal-bubbles.webp)

**What:** a speech bubble above every Boxling with a left and a right arrow. The arrow of the pedal you press lights up in your colour, the other one stays dark brown.

**Why:** the arrows used to sit on the player cards in the corners. Now they're right above the Boxling the children are looking at, so they see the link between their feet and their Boxling without looking away from the plank.

### The player cards

![The player cards of KRABBEL, RITS, SPRIET and PUK, each with the head and three diamonds, some of them pale](./images/ui-redesign-2/el-cards.webp)

**What:** the head of the Boxling with three diamonds for the lives. A lost life becomes a pale diamond. The cards on the right side of the screen are mirrored, so the head is always on the outside.

**Why:** without the arrows, the card only has to show who you are and how many lives you have left. That makes it small enough for the corners, where it doesn't cover the plank.

### The "not on your foot box" warning

![A speech bubble with two grey feet and a red exclamation mark](./images/ui-redesign-2/el-feet-warning.webp)

**What:** the same feet bubble as on the idle screen, but with grey feet and a red exclamation mark. It only appears above a player card when that child isn't standing on their foot box.

**Why:** it reuses something the children already know from the idle screen. Grey feet mean "nobody is standing here", and the exclamation mark makes it urgent. It's gone again as soon as the child steps back on.

### The falling warning

![A red octagon with a cream exclamation mark](./images/ui-redesign-2/el-fall-warning.webp)

**What:** a red sign with an exclamation mark at the top of the screen, right above the spot where an object is about to fall.

**Why:** an object that just appears is a surprise, and children can't react in time. The sign gives them a second to look and get ready. The shape is a bit like a stop sign, so it reads as "watch out" without any text.

### The progress bar

![A tall cream bar with a red fill from the bottom, a green arrow at the top of the red part and a red flag above the bar](./images/ui-redesign-2/el-progress.webp)

**What:** a vertical bar on the right of the screen. It fills up in red as TIPPER walks, the green arrow shows where you are now, and the flag at the top is the end of the canyon.

**Why:** children keep going longer when they can see the finish. The bar stands upright so it fits in the edge of the screen next to the canyon.

### The tutorial banner

![A cream banner with the text "Ga naar je plek!"](./images/ui-redesign-2/el-tut-banner.webp)

**What:** a cream banner at the top of the tutorial with one short instruction per step, like "Ga naar je plek!" (go to your spot).

**Why:** one instruction at a time is easier than a whole explanation. The text is always short and starts with what you have to do.

### The pale heads

![The heads of SPRIET, PUK, KRABBEL and RITS, each with a small pointer underneath in their colour](./images/ui-redesign-2/el-ghost-heads.webp)

**What:** the heads of the Boxlings with a small pointer in their colour. In the tutorial, they show up pale on the plank, on the spot where each Boxling has to walk to.

**Why:** "go to your spot" only works if you can see where your spot is. The head and the colour tell every child which spot is theirs.

### The "come back" sign

![A big cream sign with the text "Keer terug op het platform!" and a red exclamation mark in the top right corner](./images/ui-redesign-2/el-leave-sign.webp)

**What:** a big sign that says "Keer terug op het platform!" (come back to the platform), with the same red exclamation mark as the other warnings.

**Why:** when a child walks away, the game can't go on. A big sign in the middle of the screen makes that clear to everyone, and the countdown under it ("Spel verlaten in 10s") gives the child time to come back.

### The cutscene bar

![A thin horizontal bar with a red fill on the left and a green arrow on top](./images/ui-redesign-2/el-cutscene-bar.webp)

**What:** a thin bar under the intro cutscene that fills up while the cutscene plays.

**Why:** children waiting to play want to know how long it still takes. The bar uses the same red fill and green arrow as the progress bar in the game, so they recognise it later.

### The end signs

![A tilted cream sign with "GAME OVER" in red letters and a grey skull in the middle](./images/ui-redesign-2/el-gameover-sign.webp)

![A tilted cream sign with "JE HEBT HET GEHAALD" in green letters, with the heads of the four Boxlings around it](./images/ui-redesign-2/el-win-sign.webp)

**What:** two big tilted signs for the end of the game: a red **GAME OVER** with a skull, and a green **JE HEBT HET GEHAALD** (you made it) with the four Boxlings around it.

**Why:** the end of the game should feel like a moment. The signs are tilted, like a piece of cardboard that was just slapped onto the screen. Red with a skull for losing and green with the whole team for winning makes the difference clear before you read a single word, and the heads around the win sign show that you made it together.

## Before and after

| | First redesign | Now |
|---|---|---|
| **Shapes** | Rounded pills | Cardboard with cut-off corners and a dark edge |
| **Call to action** | A sentence: "Sta op een platform om mee te doen!" | Two feet above every Boxling |
| **Player count** | 1/4 | A row of player icons that turn green |
| **Countdown** | 25 seconds | 10 seconds |
| **Pedal arrows** | On the player card, in the corner | In a bubble above the Boxling |
| **Player card** | Head, diamonds and arrows | Head and diamonds |
| **New** | | Falling warning, progress bar, leave warning, tutorial, game over and win signs |

## What we're taking with us

- **Show, don't write.** Not every child can read. Feet, arrows and colours work for everyone.
- **Put the information where the children are looking.** They watch their Boxling, not the corners of the screen. So the arrows moved to the Boxling.
- **One shape for everything.** Using the same cut-out cardboard shape for every element makes the UI feel like part of the world.
- **Warn before something happens.** A warning sign before an object falls, and a countdown before the game is left, give children time to react.

## What's next

- Build the new elements in Unity: the feet bubbles, the pedal bubbles above the Boxlings, the warning sign and the progress bar.
- Test the tutorial with children, and check if they understand the feet and the pale heads without help.
