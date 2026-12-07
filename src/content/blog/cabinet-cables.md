---
title: "A New Cabinet and New Cables"
description: The cabinet for the Mac mini and the Arduino got a lot smaller, and every foot box now plugs in with its own cable. With a 3D model you can turn, open and look through yourself.
date: 2026-12-07T14:00:00Z
author: lomme
cover: ./images/cabinet/cover.jpg
coverAlt: A 3D model of a small wooden cabinet with an open lid, a Mac mini and an Arduino inside, and four black cables plugged into red, green, blue and orange sockets at the front
tags: [Development, Research]
ai: The 3D model of the cabinet was made with Claude, based on our own plan for what has to go inside. The product photos come from the Amazon and autosen pages of the parts we bought.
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

The biggest problem was the soldering. Right now, all our connections are soldered. A solder joint is strong as long as nothing moves, but our cables get pulled, bent and carried around all the time. Some of them have already come loose four times, and every time we had to take out the soldering iron and solder them again.

Now every foot box has its own cable that plugs into the front of the cabinet with an **M12 connector**. M12 plugs screw tight, so a child can't pull one out by tripping over a cable. They're also made to be plugged in and out many times, which we'll do every time the installation is set up. That's the big advantage: we can unplug a cable and plug it back in within seconds, without a soldering iron.

Every socket has the colour of its station: red, green, blue and orange, from left to right. When you set up, you just match the colour of the foot box to the colour on the cabinet.

## The connectors we bought

An M12 connector always comes in two halves: a female part with holes and a male part with pins. Between the cabinet and every foot box runs one long cable of 5 metres, with a plug on both ends. On the cabinet and in the foot box, we put short pieces of cable with the plug already on it, so we only have to connect their open wires to the Arduino or to the pedals. The long cable connects the two.

<div class="shop-item">
  <img src="../../images/cabinet-cables/m12-extension.jpg" alt="Product photo of the M12/M12 connection cable with a male and a female plug" width="580" height="485" />
  <div>
    <p class="name">Connection cable M12/M12, 4-pin, PUR, 5 m (autosen AA210)</p>
    <p class="spec">5 m, IP67 · € 15.48 excl. VAT · <b>4 cables, one per foot box</b></p>
    <p>The long cable over the floor. It has a male plug on one end and a female plug on the other, so it fits straight onto the short pieces. The jacket is made of PUR, a tough plastic that can take being stepped on, bent and dragged across the floor.</p>
    <p><a href="https://autosen.com/nl/Aansluittechniek/Verbindingsleidingen/Standard-Class-verbindingskabel/Verbindingskabel-M12-M12-4-polig-PUR-5-m-IP67-AA210">View at autosen ↗</a></p>
  </div>
</div>

<div class="shop-item">
  <img src="../../images/cabinet-cables/m12-female.jpg" alt="Product photo of a female M12 plug with 4 holes and a metal screw ring, on a 22 cm cable with four open wires: yellow, red, white and black" width="900" height="866" />
  <div>
    <p class="name">M12 cable, female, 4-pin, A-coded</p>
    <p class="spec">22 cm, set of 5 · € 13.80</p>
    <p>The half with the holes and the metal screw ring. The plug is 47 mm long and has 4 wires: yellow, red, white and black.</p>
  </div>
</div>

<div class="shop-item">
  <img src="../../images/cabinet-cables/m12-male.jpg" alt="Product photo of five male M12 plugs with 4 pins, each on a short black cable with open wires" width="820" height="850" />
  <div>
    <p class="name">M12 cable, male, 4-pin, A-coded</p>
    <p class="spec">22 cm, set of 5 · € 13.80</p>
    <p>The half with the pins. It pushes into the female half, and the ring screws them together.</p>
  </div>
</div>

<div class="shop-item">
  <img src="../../images/cabinet-cables/ferrules.jpg" alt="A pack of Haupa wire end ferrules, 25 pieces, 1.5 mm² and 8 mm long" width="378" height="566" />
  <div>
    <p class="name">Wire end ferrules (Haupa)</p>
    <p class="spec">1.5 mm², 8 mm · 25 pieces</p>
    <p>Small metal tubes that you squeeze onto the end of a wire. The wires in these cables are made of many thin copper strands. Without a ferrule, those strands spread out under a screw and slowly come loose.</p>
  </div>
</div>

Four wires is exactly what one foot box needs: one wire for the left pedal, one for the right pedal and one for ground. The fourth wire stays free as a spare, so if a wire breaks, we can switch to it without a new cable.

<img src="../../images/cabinet-cables/m12-wires.jpg" alt="Cross-section of the M12 cable: four coloured copper wires, wrapped in aluminium foil and a braided shield, inside a soft black outer jacket" width="984" height="782" style="width: 100%; height: auto; border-radius: 14px; margin-block: 1.5rem;" />

Inside the black jacket, the four wires are wrapped in aluminium foil and a braided shield. That keeps out interference from other cables, like the power cables of the beamer and the speakers, so a pedal press arrives at the Arduino cleanly.

## Inside the cabinet

The signal wires of each socket go to the screw shield on the Arduino. Screw terminals hold the wires tight without soldering, so we can still change them later. With a ferrule on every wire end, the connection stays tight, even when the cabinet gets carried around. The black ground wires all go into the Wago clamp, and one wire goes from there to the Arduino. That way there aren't eight ground wires fighting for one pin.

## Why this is better

| | Before | Now |
|---|---|---|
| **Cables** | One chain from box to box | One cable per foot box |
| **Connections** | Soldered, came loose 4 times | M12 plug with a screw ring |
| **Unplugging** | Impossible without cutting or desoldering | Unscrew the ring and pull |
| **Wrong way round** | Possible | Impossible: the plug only fits one way |
| **Set up** | Thread cables through every box | Match the colour, plug in, screw tight |
| **A broken cable** | Open several boxes and solder again | Unplug the 5 m cable and plug in another one |
| **Children tripping** | Wires can pull loose | The screw ring keeps the plug in |
| **Interference** | Unshielded wires | Shielded cable |
| **Dust and drinks** | Open contacts | Sealed plug (IP67) |

- **Every box stands on its own.** A problem in one foot box doesn't affect the other three, and we can test each station separately.
- **Nothing can go in wrong.** The plugs are A-coded: a small notch makes sure they only fit one way. Together with the colour per station, nobody can mix up the boxes or turn a plug around.
- **Plugging in and out is easy.** Setting up is just plugging in four cables, and packing away is unplugging them. With soldered wires, every box stayed stuck to the cabinet.
- **No more soldering again and again.** Our soldered joints kept breaking because the cables move. A plug is made to move, so the weak point is gone.
- **It's made for being moved.** The installation gets set up and packed away again, so the cables have to survive that many times. A screwed M12 plug is built for it, a solder joint is not.
- **It's built for rough places.** M12 connectors are normally used in factories and on machines, where they get shaken, kicked and splashed. A play area full of children is not that different.
- **Repairs are quick.** Thanks to the screw terminals and the ferrules, we can change a wire with a screwdriver, without soldering, even on the day itself.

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
