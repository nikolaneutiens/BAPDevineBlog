---
title: "A New Cabinet and New Cables"
description: The cabinet for the Mac mini and the Arduino got a lot smaller, and every foot box now plugs in with its own cable. With a 3D model you can turn, open and look through yourself.
date: 2026-12-07T14:00:00Z
author: lomme
cover: ./images/cabinet/cover.jpg
coverAlt: A 3D model of a small wooden cabinet with an open lid, a Mac mini and an Arduino inside, and four black cables plugged into red, green, blue and orange sockets at the front
tags: [Development, Research]
ai: The 3D model of the cabinet was made with Claude, based on our own plan for what has to go inside.
---

In the [setup post](../technical-setup/), the cabinet was a big wooden cupboard next to the play area, and the cables ran from foot box to foot box before they went to the cabinet together. Since then we worked out what really has to go inside, and it's a lot less than we thought. So the cabinet became a small box, and the cables changed too.

## Try it yourself

This is the new cabinet in 3D. You can turn it, zoom in, open the lid to look inside, or make the wood see-through. Click a number to see what that part is.

<div style="position: relative; width: 100%; aspect-ratio: 4 / 3; min-height: 380px; margin-block: 1.5rem; border-radius: 14px; overflow: hidden; border: 1px solid rgba(0,0,0,.12);">
  <iframe src="../../3d/cabinet/index.html" title="Interactive 3D model of the cabinet with the Mac mini and the Arduino" style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;" loading="lazy"></iframe>
</div>

<p style="text-align: center; margin-top: -0.75rem;"><a href="../../3d/cabinet/index.html" target="_blank" rel="noopener">Open the 3D model in full screen</a></p>

## Only what's needed

The cabinet holds just two devices: the Mac mini that runs the game, and the Arduino that reads the foot panels. They lie flat next to each other, so the box doesn't have to be high. That's why it's only **32 × 22 × 11 cm**, made of 9 mm plywood.

These are the numbers in the model:

1. **The cabinet** in 9 mm plywood, 32 × 22 × 11 cm. Just big enough.
2. **Four M12 sockets** in the front, one for every foot box, each with a colour sticker of its station.
3. **The Arduino Leonardo** with a screw shield, on small spacers on the bottom.
4. **A Wago clamp** where all the black ground wires come together, with one wire to the Arduino.
5. **The Mac mini**, on its own feet, with room behind it for the hot air.
6. **A short USB cable** from the Arduino to the Mac mini, about 30 cm.
7. **An air vent** at the back, right behind the Mac mini.
8. **A cable hole** at the back, with a brush strip, for power, HDMI and audio.
9. **A hinged lid**, with two hinges at the back and a handle at the front.
10. **A lock with a key** in the front wall, so the lid stays shut.

## New cables: one per foot box

Before, the cables went from box to box, and from the last box together to the cabinet. That keeps the floor tidy, but it also means the foot boxes are tied to each other. If one cable has a problem, you have to open several boxes to find it, and setting up or packing away takes longer.

Now every foot box has its own cable that plugs into the front of the cabinet with an **M12 connector**. M12 plugs screw tight, so a child can't pull one out by tripping over a cable. They're also made to be plugged in and out many times, which we'll do every time the installation is set up.

Every socket has the colour of its station: red, green, blue and orange, from left to right. When you set up, you just match the colour of the foot box to the colour on the cabinet.

Inside, the signal wires of each socket go to the screw shield on the Arduino. Screw terminals hold the wires tight without soldering, so we can still change them later. The black ground wires all go into the Wago clamp, and one wire goes from there to the Arduino. That way there aren't eight ground wires fighting for one pin.

## Safe and cool

The cabinet stands in a place full of children, so it has to stay closed. The lock in the front wall has a latch that turns under the lid, so only we can open it with the key.

A closed box can get warm, and the Mac mini runs all day. That's why there's room behind it and an air vent in the back wall, right where the Mac mini blows out its hot air. The power, HDMI and audio cables leave through a separate hole at the back, with a brush strip so the hole stays mostly closed.

## What's next

Next we'll buy the M12 sockets and cables and build the cabinet. Then we can connect the first foot box and test if every pedal still reaches the game in the right way, now with a plug in between.

## What I'm taking with me

- **Start from what goes inside.** Once we knew it was only a Mac mini and an Arduino, the cabinet could be four times smaller.
- **Make setting up easy.** One cable per box and one colour per station means anyone can set it up without a manual.
- **Think about the children.** Screwed plugs and a lock aren't extras: in a play area, everything will get pulled and opened.
- **A 3D model says more than a list.** Being able to open the lid and look inside made it clear to the whole team where everything goes.
