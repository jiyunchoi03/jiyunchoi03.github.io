---
title: "Ball Shooter Robot"
order: 5
excerpt: "A robot designed to shoot balls into a hoop in four different positions."
description: "A robot designed to shoot basketballs."
contributions:
  - "Designed and developed ball shooter"
media: /images/shooter.png
media_alt: "Ball shooter"
detail_media:
  - src: /images/ball_shooter.mp4
    type: video
    mime: video/mp4
    alt: "Video of the ball shooter launching balls into the hoop during the final demo"
    caption: "Final demonstration of the ball shooter"
  - src: /images/ball_shooter_labeled.png
    alt: "CAD model of the ball shooter with labeled components"
    caption: "Labeled CAD model of the ball shooter"
  - src: /images/shooter_bottom_view.png
    alt: "Underside of the ball shooter with four pulley bearings"
    caption: "Bottom view showing the four pulley bearings"
  - src: /images/ball_shooter_electrical_architecture.png
    alt: "Wiring diagram"
    caption: "Wiring diagram"
collection: portfolio
---

## Project overview

<!-- Add the project overview here. -->
I developed this project for the design lab of my Vibrations and Dynamic Systems class. The goal was to build a robotic ball shooter that would take 10 shots from each of four positions and make as many as possible in under two minutes. 

## Role and contributions
<!-- Add your role and contribution bullets here. -->
I led a six-person team and designed and developed the ball shooter. My work included:

- **Launch mechanism:** Each of the four shooting positions required its own launch energy and angle. A motor-driven partial pinion pulled back the rack-mounted shooter, extending a spring, then released it to launch the ball. Two motors provided two energy levels, one with a 3-tooth pinion and the other with a 4-tooth pinion. To reduce launch time, I gave the 3-tooth pinion two sets of teeth spaced 180° apart, producing two launches per motor revolution.
- **Angle control:** A linear actuator, pin-jointed at both the base and the end effector, set the shooter's angle by extending or retracting.
- **Friction reduction:** To minimize energy lost to friction, I designed the shooter to slide along the main frame on four pulley bearings.
- **Control and electronics:** Because Bluetooth can be unreliable with many connections in the same room, I used an IR remote and receiver to control the servo motors. I mapped remote buttons to run each motor forward or backward and to increase or decrease its speed.

## Result
<!-- Add project results here. -->
Our team scored 39 of 40 balls with 49 seconds to spare, achieving the highest score in the project's history.
