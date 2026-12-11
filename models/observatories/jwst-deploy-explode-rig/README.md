# James Webb Space Telescope — deploy + explode rig

![JWST stowed](stowed.png)
![JWST deployed](deployed.png)
![JWST exploded](exploded.png)

The James Webb Space Telescope launched on 25 December 2021, folded to fit inside its rocket.
This file goes from **folded → unfolded → taken apart**, so you can show how it opens and what it is made of.

| | |
| :--- | :--- |
| File | `jwst-deploy-explode-rig.blend` (15 MB, no image textures) |
| Blender | 5.3 (EEVEE) |
| Units | metric, 1 unit = 1 m |
| Frames | 1 = stowed, 60 = deployed, 90 → 150 = exploded, 170 = end |
| Used in | Orbitwright — James Webb Space Telescope explainer (2026) |

## Timeline

| Frames | What moves |
| :--- | :--- |
| 1 → 60 | Mirror wings (3 segments each side) swing forward; secondary-mirror struts rise (upper strut bends at its knee); sunshield widens from 12 % to full width |
| 60 → 90 | Hold, fully deployed |
| 90 → 150 | Cold side (mirrors) up 5 m, instrument module back 3 m, spacecraft bus (sun side) down 4 m; sunshield stays |

## What's inside

| Collection | Part |
| :--- | :--- |
| `Mirror wing +Y` / `Mirror wing -Y` | the two folding wings of the primary mirror |
| `Secondary mirror struts`, `Upper strut (inner)`, `Upper strut (outer)` | the three struts and the secondary mirror |
| `Sunshield 5 layers` | five sunshield layers and the centre boom |
| `Telescope (cold side)` | primary mirror centre and backplane |
| `Instrument module` | instrument module behind the mirror |
| `Spacecraft bus (sun side)` | solar panel, antenna, electronics, thrusters, pallets |
| `Fixed` | parts that do not move in either rig |
| `Rig (empties)` | `deploy_*` and `explode_*` empties that carry the motion |
| `Lighting + camera` | sun (from below, like in space), fill light, camera |

All motion is keyframes on the empties: no drivers, no scripts.
`deploy_*` empties are baked every frame (1–60) so the hinges swing on arcs;
`explode_*` empties have two location keys each. Re-key them to change the timing.

## Changes from the source model

Based on NASA 3D Resources —
[James Webb Space Telescope (A)](https://github.com/nasa/NASA-3D-Resources/tree/master/3D%20Models/James%20Webb%20Space%20Telescope%20(A)).

- New materials (the source has flat colours only): gold mirror with slight per-segment variation,
  silver and violet kapton sunshield with a wrinkle bump, black and pink blankets, carbon fibre, aluminium, solar cells.
- One aft momentum-flap piece floated about 2.4 m away from its pallet in the source; it was removed and
  replaced with a mirrored copy of the attached piece on the other side.
- Glb node hierarchy flattened; parts grouped and rigged for deploy and explode.
- World: soft, invisible light lobes so the gold reads as metal; plain black background (no star map).

## Known limits

- The deploy is **simplified**: all parts move at once, with simple hinges. The real deployment took
  about two weeks, in a different order, with many more joints (the sunshield pallets did not fold here).
- The sunshield in the source model is about 20.0 × 14.3 m; the real one is about 21.2 × 14.2 m.
- The mirror segments are flat, not curved.
- The explode is for explaining the layout, not a real assembly.
