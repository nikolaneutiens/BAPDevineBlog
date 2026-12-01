---
title: "How the Pedals Talk to Unity"
description: What happens between a child pressing a foot pedal and a Boxling taking a step. The Arduino turns eight pedals into one short line of zeros and ones, and Unity turns that line into eight buttons that work just like keys on a keyboard.
date: 2026-11-18T18:00:00Z
author: lomme
cover: ./images/pedals-unity/cover.jpg
coverAlt: A diagram of one line from the Arduino, 00100000, as eight coloured boxes in pairs for KRABBEL, PUK, RITS and SPRIET, with only pedal 3 pressed
tags: [Development]
ai: I used AI (Claude) to help write the Arduino code and the pedal reader in Unity.
---

In [Wiring the New Foot Pedals](../arduino-pedals/), I soldered the foot switches, connected them to an Arduino and made one Boxling walk with my feet. That post showed *that* it works. This one goes a bit deeper: how does a foot on a pedal turn into a Boxling that walks? There are four steps.

<img src="../../images/pedals-unity/flow.svg" alt="A diagram in four steps: the foot pedals, the Arduino that reads 8 pins and sends one line of 8 digits, the pedal reader in Unity on the Mac, and the Input System with 8 buttons that each Boxling listens to" width="1200" height="400" />

## Step 1: a pedal is just a switch

Each foot switch has three wires. We use two of them: the white one goes to the ground of the Arduino, the red one to its own pin. As long as nobody stands on the pedal, the pin reads "high". When a foot presses the pedal, the red wire touches the ground and the pin reads "low". So for the Arduino, low means pressed.

There are eight pedals: a left and a right one for each of the four foot boxes. They go to pins 2 to 9 of the Arduino.

## Step 2: the Arduino sends one short line

The Arduino checks all eight pins over and over, very fast. Two things make that reliable:

- **It ignores bouncing.** When a switch closes, the metal bounces for a moment, and the signal flickers between pressed and not pressed. The Arduino only accepts a change when the signal stays the same for 15 milliseconds. Otherwise a Boxling could take a few tiny steps from one press.
- **It sends a line of eight digits.** Every time a pedal changes, it sends a line with a 1 for every pressed pedal and a 0 for every other one. It also sends that same line every tenth of a second, even when nothing changes, so the game knows the Arduino is still there.

<img src="../../images/pedals-unity/message.svg" alt="One line from the Arduino, 00100000, drawn as eight boxes: two blue ones for KRABBEL, two orange ones for PUK, two red ones for RITS and two green ones for SPRIET. Only pedal 3, PUK's left pedal, is a 1" width="1200" height="400" />

The order of the digits is the order of the pins: pedal 1 and 2 belong to KRABBEL, 3 and 4 to PUK, 5 and 6 to RITS, and 7 and 8 to SPRIET, each with a left and a right pedal. So `00100000` means: only pedal 3 is pressed, and PUK walks to the left.

## Step 3: Unity reads the line

The Arduino is connected to the Mac with a USB cable. In Unity, a small **pedal reader** listens to that cable:

- **It finds the Arduino by itself.** It looks for the USB port the Arduino uses, so we don't have to type in a port name on every computer.
- **It reads in the background.** Reading the cable happens next to the game, not inside it. So even when the game is busy, no line gets lost, and the game doesn't stutter while it waits for the cable.
- **It checks every line.** Only a line of exactly eight zeros and ones is accepted. Anything else, like half a line when the cable is plugged in, is ignored.
- **It's safe when the cable comes loose.** If nothing arrives for half a second, all pedals count as released, so no Boxling keeps walking on his own. The reader keeps trying to reconnect, and as soon as the Arduino is back, the pedals work again.

We didn't use Unity's usual way of reading a USB port, because it needs extra settings in the project that we couldn't easily change. Instead, the reader opens the port like a normal file on the Mac. That works with Unity's standard settings.

## Step 4: eight buttons, like a keyboard

The reader turns every line into a new device in Unity's Input System, called **Boxling Pedals**, with eight buttons: `pedal1` to `pedal8`. To Unity, a pedal is now just a button, exactly like a key on a keyboard.

That has a big advantage. Every Boxling already had a "move left" and "move right" action, linked to keys. Now each action also listens to two pedals:

| Boxling | Pedals (left / right) | Keys (left / right) |
|---|---|---|
| KRABBEL | 1 / 2 | ← / → |
| PUK | 3 / 4 | S / D |
| RITS | 5 / 6 | G / H |
| SPRIET | 7 / 8 | K / L |

The rest of the game doesn't know or care whether a step came from a pedal or a key. That's why we can test everything at a desk with the keyboard, and play the real game with our feet, without changing anything else.

<video autoplay loop muted playsinline preload="metadata" poster="../../videos/arduino-pedals-test-poster.jpg" style="display: block; width: 100%; max-width: 22rem; margin: 1.5rem auto; border-radius: 14px;">
  <source src="../../videos/arduino-pedals-test.mp4" type="video/mp4" />
  Your browser can't play this video.
</video>

## What's next

- Connect all eight pedals in the [foot boxes](../foot-box-build/) and test them together.
- Make the cables long enough to reach the cabinet with the Mac mini.
- Test how it feels when four children stand on the pedals at the same time.

## What I'm taking with me

- **Keep the message simple.** One line of eight digits is easy to send, easy to check and easy to read when something goes wrong.
- **Expect the cable to come loose.** At a festival, someone will trip over a cable. Releasing all pedals and reconnecting by itself keeps the game safe.
- **Make the pedals look like keys.** Because a pedal is just a button for Unity, the keyboard and the pedals work the same way, and testing stays easy.
