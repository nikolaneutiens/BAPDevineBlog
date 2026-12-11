---
title: "Beta Pitch: Development"
description: The development slides of our beta pitch. Unity and Arduino, the physical setup, the full game loop and all the bugs we found and fixed, from Boxlings walking off the plank to objects falling through TIPPER.
date: 2026-12-08T12:00:00Z
author: lomme
cover: ./images/beta-pitch-dev/03.webp
coverAlt: A render of the physical setup with the big screen, the Samen in Balans sign and four coloured foot pedals
tags: [Development]
ai: AI (Claude) helped write this post.
---

For the beta pitch, each of us presented their own part. These are the slides of the development part: how the game is built, how the setup works, and the bugs we ran into on the way, each with its fix.

## Tools and setup

![Title slide: Dev Pitch](./images/beta-pitch-dev/01.webp)

![Coding: Unity and Arduino](./images/beta-pitch-dev/02.webp)

![Physical setup: a render of the screen, the sign and the four foot pedals](./images/beta-pitch-dev/03.webp)

![Physical setup: an exploded view of a pedal box with the switches inside](./images/beta-pitch-dev/04.webp)

![Physical setup: a foot pedal and a Wii balance board, the Wii board marked with warning signs](./images/beta-pitch-dev/05.webp)

## The full loop

![The full loop: step on and your Boxling wakes with a 25 second countdown, only ready players play with a card under their Boxling, 3 minutes over the bridge that gets harder every 10 seconds, and after game over back to idle, all day long](./images/beta-pitch-dev/06.webp)

## Bugs and fixes

![Bugs, moving: KRABBEL can't get past, everyone in one spot, walking off the plank and the plank flew away](./images/beta-pitch-dev/07.webp)

![Fixes, moving: they ignore each other's collisions, Boxlings close together get their own layer, an invisible stop with an edge balance animation, and two cameras where only the background moves](./images/beta-pitch-dev/08.webp)

![Bugs, the plank: floating feet, a plank that bounces back, the plank tilts too early and a duck that hangs in the air](./images/beta-pitch-dev/09.webp)

![Fixes, the plank: a plank rider puts the feet on the wood every physics step, the plank always follows the weight, an object weighs nothing until it touches the plank, and colliders that fit with real air resistance](./images/beta-pitch-dev/10.webp)

![Bugs, objects: jumping objects, walking through objects, a box stuck between two Boxlings and objects falling through Boxlings](./images/beta-pitch-dev/11.webp)

![Fixes, objects: no collision with Boxlings so objects are pushed away, objects slide off faster than the Boxling, a stuck object is knocked off and objects bounce off a Boxling to the side](./images/beta-pitch-dev/12.webp)

![Bugs, falling and lives: everyone flies apart, the plank falls through TIPPER, wrong walking steps and playing without lives](./images/beta-pitch-dev/13.webp)

![Fixes, falling and lives: weight spread over the body with damped joints, a rebuilt fall where joints only bend the real way, only the hit animation exported per Boxling, and a skull on the card when a Boxling leaves the plank](./images/beta-pitch-dev/14.webp)

![Bugs, screens: a check mark too early, a countdown that keeps going, UI on top of the cutscene, and game over while everything stays on screen](./images/beta-pitch-dev/15.webp)

![Fixes, screens: linked to the Boxling's ready animation, the countdown checks the players every frame, all idle UI disappears at zero, and the background blurs so only GAME OVER stays](./images/beta-pitch-dev/16.webp)

## Edge cases

![Edge cases: when a player steps off the countdown stops and restarts at 2, only ready players join and weigh on the plank, the whole fall path of fast objects is checked, and when a cable comes loose the pedals are released and reconnect automatically](./images/beta-pitch-dev/17.webp)
