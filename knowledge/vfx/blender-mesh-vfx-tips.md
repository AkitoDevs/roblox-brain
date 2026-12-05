---
title: Procedural Blender mesh VFX tips (unverified)
topic: vfx/blender-mesh-vfx-tips
scope: generic
source: maintainer-skill
tags: vfx blender numpy alpha texture noise slash ribbon crescent lightning fire shells afterimage photosensitivity flash unverified
---
# Procedural Blender mesh VFX tips (unverified)

Every line here is **untested**: notes from outside reading, not checked in Blender or Studio.

- **Alpha textures:** paint them in numpy (fractal noise) and write them with `images.pixels.foreach_set`. Make the noise tile horizontally for anything wrapped on a ring.
- **Crescent slash ribbon:** U runs along the arc, V across. Width follows sin(t × pi) to the power 0.6, weighted toward the head. Layer a dark under-layer, a glow and a thin core. Keep the slash clean, without spikes.
- **Ribbon falloff:** strength × u^1.6 × (1 - |2v - 1|); without it the ribbon shows hard rectangular edges.
- **Lightning:** two crossed flat fractal ribbons read from any angle.
- **Fire:** 3 to 4 nested shells with different tongue counts.
- **Baked afterimages:** copies baked in world space must be offset by (target - bake position), not by the target.
- **Photosensitivity:** keep flashes short and few, avoid fast strobing, and offer a reduced-flash setting.
