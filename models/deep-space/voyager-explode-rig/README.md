# Voyager 1/2 — explode rig

![Voyager assembled](assembled.png)
![Voyager exploded](exploded.png)

Voyager 1 and 2 are twin spacecraft, launched in 1977. This file has the spacecraft
split into its six main parts, with a keyframed explode, so you can show how it is built.

| | |
| :--- | :--- |
| File | `voyager-explode-rig.blend` (2.2 MB, textures packed) |
| Blender | 5.3 (EEVEE) |
| Units | metric, 1 unit = 1 m |
| Frames | 1 = assembled, 60 = exploded, 90 = end (hold) |
| Used in | Orbitwright — Voyager 1 explainer (2026) |

## What's inside

| Collection | Part | Explode offset (m) |
| :--- | :--- | :--- |
| `bus — Bus (10-sided body)` | 10-sided body with the electronics bays | 0 (stays) |
| `dish — High-gain antenna 3.7 m` | 3.7 m high-gain dish and feed | up 2.0 |
| `rtg — RTG power boom` | three radioisotope power units on their boom | 1.2 in, 1.4 down |
| `sci — Science boom` | cameras and instrument platform | 0.7 in, 0.9 down |
| `mag — Magnetometer boom` | 13 m magnetometer boom | 0.6 in, 1.0 up |
| `pws — Plasma-wave antennas 10 m` | two 10 m plasma-wave antennas | down 1.6 |
| `Lighting` | sun, fill light, camera | — |

Each part group hangs from an empty named `explode_<part>`. The explode is plain location
keyframes on those empties: no drivers, no scripts. Move or re-key the empties to change it.

## Changes from the source model

Based on NASA 3D Resources —
[Voyager Probe (B)](https://github.com/nasa/NASA-3D-Resources/tree/master/3D%20Models/Voyager%20Probe%20(B)).

- Plasma-wave antennas stretched from about 4.7 m to their real length, 10 m.
- Mesh split into six part groups (above), with the explode rig.
- Flat shading, sun and fill lighting, camera, AgX colour, a light glow in the compositor.
- The NASA logo label on the body texture was removed (see the license notes in the root README).

## Known limits

- Simplified model: no thruster nozzles, wiring or blankets in detail.
- The explode positions are for explaining the layout, not real deployment.
- The background is plain black (no star map).
