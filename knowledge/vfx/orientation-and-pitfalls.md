---
title: VFX orientation, pitfalls and freeze checks
topic: vfx/orientation-and-pitfalls
scope: generic
source: maintainer-skill
tags: vfx velocityperpendicular velocityparallel facingcamera zoffset flipbook aura emitcount timescale capture particle cap highlight
---
# VFX orientation, pitfalls and freeze checks

Reported by one source, not re-tested by us.

**Orientation by role**
- Rings, crescents, ground marks: VelocityPerpendicular (EmissionDirection Top lies on the floor). These carry the structure.
- Sparks, speed lines, flames: VelocityParallel.
- Flashes, glow, smoke, debris: FacingCamera. Upright smoke: FacingCameraWorldUp.

**Pitfalls**
- VelocityPerpendicular with Speed 0 may not draw; use 0.01.
- Needle textures on VelocityParallel need Rotation 90 or look sideways.
- Negative ZOffset sinks ground layers; raise the Attachment about 0.15 stud instead.
- Check a texture's flipbook grid; a wrong layout shows every cell at once.
- Don't put an EmitCount attribute on continuous emitters: they then emit once only.
- Continuous auras: Rate 15 to 150, Lifetime 0.2 to 1 s, about half LockedToPart.

**Frozen-frame check:** emit, wait, set TimeScale 0 on every emitter and cancel pending delayed emits, then capture (screen capture lags 1 to 2 s). To isolate a layer group, clone the effect to an empty stage and delete the others. Restore the camera afterwards. Call this a frame check, not watching it in motion.

**Budget (untested)**
- Add a client-wide cap on live particles (about 3,000) beside per-cast budgets; a full server of ultimates can reach tens of thousands.
- Keep one persistent Highlight and animate it: adding and removing can spike. Disabled ones still use a slot, so delete any you won't reuse.
