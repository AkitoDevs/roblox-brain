---
title: VFX brightness, black layers and timing
topic: vfx/brightness-and-timing-values
scope: generic
source: maintainer-skill
tags: vfx particleemitter brightness lightemission bloom black layer outline timing flash impact residue test scene
---
# VFX brightness, black layers and timing

Values reported from one source's measurements, not re-tested by us.

**Test scene:** ClockTime 14.5, Brightness 3, Ambient #464646, Bloom intensity 1, size 24, threshold 2, Atmosphere density 0.3. Check in daylight and on a dark floor.

**LightEmission (LE) and Brightness (Br), same orange glow texture**
- LE 1, Br 1: washes toward white in daylight.
- LE 0, Br 1: plain and dim (smoke, debris).
- LE -1, Br 1: dark brown (embers, shadows).
- LE -1, Br 8: saturated and opaque (main colour layers).
- LE -5, Br 20: very saturated with a dark edge (sparks, rings, slashes).
- LE 0, Br 0: solid black (black layers, impact frames).
- LE -12, Br 1222: white core with big bloom (core flash only).

Saturated colour sits at Br 8 to 14. At 40 or more any hue turns yellow-white, so limit that to 1 or 2 core layers. LightInfluence 0 ignores scene light.

**Black pairing:** the same texture twice, colour over black. For an outline make black about 1.5 times the size, with lower density (Rate 30 against 48). Mark black and white layers so recolouring keeps them.

**Timing**
- Flash, 0 to 0.1 s: implode flash (large to 0), stars, black crescents of about 0.045 s.
- Impact, 0.1 to 0.4 s: shock rings, crescents (RotSpeed 600 to 1200), sparks.
- Residue, 0.5 to 4 s: smoke, dust, marks, debris.
- Multi-hit: repeat with EmitDelay 0, 0.2, 0.3, dust near 0.43 s. Explosion: fire and sparks at 0, smoke and scorch at 0.1 s.
- Size eases out; flashes implode. Burst: Speed 100 to 500, Drag 10 to 100. Debris Acceleration Y -12 to -195.

**Checks:** stills at 0.05, 0.25 and 1 s; fail if colour reads white in daylight, a ground layer is missing, or recolouring loses the silhouette. More than 2 emitters at Br 40+ fails unless a white-out is wanted.
