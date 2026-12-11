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

The files are under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** — the only condition is credit.
The exact terms are in [`LICENSE`](LICENSE). In short:

| You may… | You must… |
| :--- | :--- |
| download, open, change, render and share the files | **credit Orbitwright** with a link |
| use them **commercially** — videos, streams, courses, books, prints, games, apps, client work | link to the license |
| do this as a person, a company, a studio or a school | say if you changed the files |

You may not suggest that NASA or Orbitwright endorses your work.

**Credit line:**

```text
3D model: Orbitwright — https://github.com/sort-tech/orbitwright-blender (CC BY 4.0)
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
| 2026-12-12 | License changed to **CC BY 4.0** (credit only; commercial use open to everyone). Files downloaded earlier may still be used under CC BY-NC 4.0 or under CC BY 4.0. |
| 2026-12-12 | Added **James Webb Space Telescope — deploy + explode rig** (`models/observatories/jwst-deploy-explode-rig/`), with stowed, deployed and exploded renders. New gold / kapton / blanket materials; floating aft-flap piece in the source fixed. |
| 2026-12-06 | Added **Voyager 1/2 — explode rig** (`models/deep-space/voyager-explode-rig/`), with assembled and exploded renders. Plasma-wave antennas set to the real 10 m; NASA logo label removed from the body texture. |
| 2026-12-06 | Repository opened with `LICENSE` (CC BY-NC 4.0 + individual-creator commercial permission). |
