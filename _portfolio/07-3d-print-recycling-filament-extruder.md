---
title: "3D Print Recycling Filament Extruder"
order: 7
excerpt: "A filament extruder for recycling 3D-printing waste back into 3D-printing filament."
description: "A filament extruder for recycling 3D-printing waste back into 3D-printing filament."
contributions:
  - "Specified the required mechanical and electrical components and built the filament-extrusion system."
  - "Adapted Thomas Sander's open-source filament-diameter sensor and integrated it into a closed-loop system for consistent filament diameter."
media: /images/filament_extruder.gif
media_alt: "Recycled filament winding onto the extruder's take-up spool"
detail_media:
  - src: /images/filament_extruder.png
    alt: "Assembled filament extruder with its drive motor, hopper, heated barrel, cooling fan, electronics, diameter sensor, and winding spool"
    caption: "Completed filament-extrusion system"
  - src: /images/filament_extruder_section_view.png
    alt: "Section view showing shredded plastic moving from the hopper through the heated screw extrusion barrel"
    caption: "Section view of the hopper, screw, heated barrel, and cooling stage"
collection: portfolio
---

## Project overview

This project was developed to address the accumulation of 3D-printing waste in my undergraduate makerspace. The system converts ground-up print waste into reusable filament by feeding the material through a hopper into a heated extrusion barrel. A DC wiper motor rotates a screw inside the barrel, melting and forcing the plastic through a nozzle. Computer fans cool the extruded filament before it passes through a diameter sensor. The measured diameter is then used as feedback to regulate the winding-motor speed and maintain a consistent filament diameter.

## Role and contributions

I led a three-person undergraduate team. My work included:

- Researching, selecting, and integrating the mechanical and electrical components required to build the filament-extrusion system.
- Solving a heater-to-barrel diameter mismatch by CNC-machining an aluminum adapter that transferred heat from the smallest commercially available band heater to the extrusion barrel.
- Adapting and implementing Thomas Sander's open-source filament-diameter sensor. The filament's diameter changes the distance between a magnet and a Hall-effect sensor; I calibrated the sensor readings to filament diameter and used them as feedback for the winding motor. When the filament was too thin, the controller slowed the winding motor to increase its diameter; when it was too thick, the controller increased the winding speed.

## Result

<!-- Add project results here. -->
