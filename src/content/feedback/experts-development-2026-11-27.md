---
title: "Cables, Noise and Strain Relief — Development Expert"
date: 2026-11-27
category: experts
description: "At the development expert desk, we talked about how to wire the foot boxes to the cabinet. The advice: cables you can plug in and out, four long cables bundled with Velcro, a solid base for the Arduino, strain relief at every box, and a test with a long cable for noise."
tags: [Hardware, Arduino]
intro: "At the development expert desk on 27 November, we showed our hardware setup: the foot boxes with their pedals, the Arduino and the cables to the computer. Most of the feedback was about the cables: how to run them from the four foot boxes to the cabinet, how to keep the signal clean, and how to make sure nothing gets pulled loose when children play. We also got a small remark about the blog."
takeaways:
  - "Use cables you can plug in and out, instead of soldering everything."
  - "Four long cables, one per foot box, bundled together with Velcro, is the best setup."
  - "Test a long cable to check for noise on the signal."
  - "Add strain relief: fix the cable around a screw before it leaves the box."
sections:
  - topic: Why Not a Wii Fit Board?
    feedback: "The expert asked why we don't use a Wii Fit Balance Board, since it already measures where someone is standing."
    response: "We explained that it comes down to cost: we need four of them, one per player. Pedals are cheaper and do exactly what our game needs: left foot and right foot."
  - topic: Cables From the Foot Boxes to the Cabinet
    feedback: "Use a network cable to connect the pedals. One network cable can carry two pedals. Because it has eight coloured wires, it's easy to keep track of which wire goes where, and the twisted wires cause less interference."
    details:
      - "Noise can appear on the signal, depending on how long the cable is."
      - "Four long cables, one per foot box, is the best setup. Lay them together and bundle them with Velcro."
      - "Preferably use cables you can plug in and out (repluggable cables)."
    next: "Test a long cable to see if noise appears on the signal before we wire all four foot boxes."
  - topic: The Arduino and the Wiring Inside
    feedback: "Don't leave the Arduino loose. Solder it onto a base, and connect it from the breadboard with short cables to one side of the board."
    details:
      - "Make sure everything is glued properly, so nothing moves when the cabinet is moved."
      - "Put the computer box as far away as possible from the players."
  - topic: Strain Relief
    feedback: "Add strain relief to every cable: fix the cable around a screw before it leaves the box. If a child pulls on the cable or trips over it, the pull goes to the screw and not to the connections inside."
  - topic: Mods
    feedback: "The expert mentioned \"Mod pudge\" as something to look at."
    next: "Find out what was meant by this and whether it's useful for our cabinet."
  - topic: The Blog
    feedback: "Remove the hover animation on the blog site."
actions:
  - text: "Switch to cables we can plug in and out instead of soldered connections."
    status: decided
  - text: "Use four long cables, one per foot box, and bundle them with Velcro."
    status: decided
  - text: "Test a long cable for noise on the signal."
  - text: "Solder the Arduino onto a fixed base and glue everything properly."
  - text: "Add strain relief at every foot box: fix the cable around a screw before it leaves the box."
  - text: "Place the computer box as far away from the players as possible."
  - text: "Remove the hover animation on the blog."
author: lomme
---

## Related

- Our new cables and connectors: [A New Cabinet and New Cables](../../blog/cabinet-cables/)
- How the pedals were wired: [Wiring the New Foot Pedals](../../blog/arduino-pedals/)
- The previous development expert desk: [One Arduino, Eight Pedals](../experts-development-2026-11-13/)
