# Orbitwright — Blender spacecraft models

Spacecraft models and rigs made for the **Orbitwright** YouTube channel
(<https://www.youtube.com/@Orbitwright>), where we take spacecraft apart and explain how they work.
Every model here was used in a video.

## Models

| | Model | Folder |
| :--- | :--- | :--- |
| <img src="models/deep-space/voyager-explode-rig/exploded.png" width="240"> | **Voyager 1/2 — explode rig** (6 parts, frames 1→60) | [`models/deep-space/voyager-explode-rig/`](models/deep-space/voyager-explode-rig/) |
| <img src="models/observatories/jwst-deploy-explode-rig/deployed.png" width="240"> | **James Webb Space Telescope — deploy + explode rig** (stowed 1 → deployed 60 → exploded 150) | [`models/observatories/jwst-deploy-explode-rig/`](models/observatories/jwst-deploy-explode-rig/) |

Each model folder has the `.blend` (textures packed inside), finished renders and a `README.md`
with the parts, what was changed from the source, and known limits.

## License — what you can do

The files are under **CC BY-NC 4.0** with an extra permission for individual creators.
The exact terms are in [`LICENSE`](LICENSE). In short:

| You are… | You may… | You must… |
| :--- | :--- | :--- |
| Anyone | download, open, change, render, and share renders **non-commercially** (study, school, personal projects) | credit Orbitwright |
| An **individual creator** (one person or a one-person business) | also use them **commercially inside your own work**: monetised YouTube videos, streams, courses, books, prints, games, apps | credit Orbitwright |
| A company, studio or agency | use them non-commercially | ask first (open an issue) for commercial use |

**Nobody may:**
- resell or re-upload the `.blend` files, as-is or modified, including in asset packs or on model marketplaces
- use the files to train or evaluate AI models
- suggest that NASA or Orbitwright endorses your work

**Credit line:**

```text
3D model: Orbitwright — https://github.com/sort-tech/orbitwright-blender
```

### About NASA

- Models are based on [NASA 3D Resources](https://science.nasa.gov/3d-resources/), which are generally free of copyright in the US. Use follows the [NASA Images and Media Usage Guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/).
- NASA does not endorse Orbitwright or this repository.
- NASA logos and insignia are not licensed here. Where a source texture carried one, we removed it. If you find one we missed, please open an issue.
- Mission and spacecraft names describe the models only. "Orbitwright" and its logo are not covered by the license.

## Folder layout

```text
models/<destination>/<model-name>/       destination: deep-space, moon, mars, observatories …
  <model-name>.blend                     textures packed inside
  *.png                                  finished renders made from this .blend
  README.md                              parts, changes from the source, known limits
```

Names are lowercase with hyphens.

## Changelog

| Date | Change |
| :--- | :--- |
| 2026-12-12 | Added **James Webb Space Telescope — deploy + explode rig** (`models/observatories/jwst-deploy-explode-rig/`), with stowed, deployed and exploded renders. New gold / kapton / blanket materials; floating aft-flap piece in the source fixed. |
| 2026-12-06 | Added **Voyager 1/2 — explode rig** (`models/deep-space/voyager-explode-rig/`), with assembled and exploded renders. Plasma-wave antennas set to the real 10 m; NASA logo label removed from the body texture. |
| 2026-12-06 | Repository opened with `LICENSE` (CC BY-NC 4.0 + individual-creator commercial permission). |
