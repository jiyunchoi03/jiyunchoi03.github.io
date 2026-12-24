---
title: "3D Print Recycling Filament Extruder"
order: 7
excerpt: "A filament extruder that converts 3D-printed waste into 3D-printing filament."
description: "A filament extruder for recycling 3D-printing waste back into 3D-printing filament."
contributions:
  - "Specified the required mechanical and electrical components and built the filament-extrusion system."
  - "Adapted an open-source filament-diameter sensor and integrated it into a closed-loop system for consistent filament diameter."
media: /images/filament_extruder.gif
media_alt: "Recycled filament winding onto the motorized spool"
detail_media:
  - src: /images/filament_extruder.png
    alt: "Assembled filament extruder with its drive motor, hopper, heated barrel, cooling fan, electronics, diameter sensor, and winding spool"
    caption: "Completed filament-extrusion system"
  - src: /images/filament_extruder_section_view.png
    alt: "Section view showing shredded plastic moving from the hopper through the heated screw extrusion barrel"
    caption: "Section view of the hopper, screw, barrel, and cooling stage"
  - src: /images/filament_screw.gif
    alt: "Video showing the screw rotating"
    caption: "Screw in action without the outer barrel"
  - src: /images/heater_adapter.png
    alt: "The aluminum adapter that sits between the heater band and the barrel to transfer heat"
    caption: "The CNC-milled aluminum adapter that sits between the heater band and the barrel to transfer heat"
  - src: /images/filament_diameter_sensor.png
    alt: "The filament diameter sensor that is used to maintain consistency of filament diameter"
    caption: "Filament diameter sensor with thick filament (left) and thin filament (right), and a modified version with grooved bearing casings added to keep the filament from slipping out."
collection: portfolio
---

## Project overview

I started this project to address the growing amount of 3D-printing waste in the makerspace at my undergraduate university. I wanted to build a filament extruder that could take ground-up print waste, melt it, and turn it back into usable filament.

The ground-up plastic is fed through a hopper into a heated barrel. A DC wiper motor rotates a screw inside the barrel, moving the plastic through the heating zone and pushing the molten material out through a nozzle. Computer fans then cool the extruded filament before it passes through a diameter sensor. The diameter measurement is used as feedback to adjust the winding-motor speed and keep the filament thickness consistent.

## Role and contributions

I led a three-person undergraduate team. My work included:

- Researching, selecting, and integrating the mechanical and electrical components required to build the filament-extrusion system.
- Solving a mismatch between the band heater and the extrusion barrel. The smallest band heater I could purchase was still too large, so I CNC-milled an aluminum adapter to fit between the heater and barrel and transfer the heat.
- Adapting and implementing Thomas Sander’s open-source filament-diameter sensor. The filament changes the distance between a magnet and a Hall-effect sensor as it passes through. I calibrated the sensor readings to measure filament diameter and used them as feedback for the winding motor. If the filament was too thin, the motor slowed down to increase its diameter; if it was too thick, the motor sped up.

<!-- Add project results here. -->
