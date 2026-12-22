---
title: Effects that keep their colour in daylight (unverified)
topic: vfx/daylight-effects-tips
scope: generic
source: community-lesson
tags: vfx daylight outdoor bright wash out white beam particle lightemission lightinfluence additive smoke water fire ray foreshortened pointlight
---
# Effects that keep their colour in daylight

From the Roblox docs: `LightEmission` 0 blends normally and 1 is fully additive, and `LightInfluence` 0 ignores scene light. The rest is outside reading, not tested by us, so treat the numbers as starting values.

- **Unverified tip:** fully additive particles and Beams turn white or vanish against bright ground and sky.
- **Unverified tip:** **water, smoke and dust:** LightEmission 0 with LightInfluence about 0.7.
- **Unverified tip:** **fire, lightning and energy:** saturated colours from the first keypoint, LightEmission about 0.5 to 0.85 and moderate Brightness.
- **Unverified tip:** **rays:** an untextured core Beam with LightEmission 0 and LightInfluence 0 holds the colour. Lay a fainter textured glow Beam over it.
- **Unverified tip:** **rays pointing away from the camera** shrink to almost nothing from behind the player. Add a thin, flat, coloured strip on the ground under each one.
- **Unverified tip:** **impact PointLights:** Brightness about 2 or lower outdoors, or the floor bleaches.

Judge sub-second effects from a recorded Play clip on both a bright and a dark floor. A single screenshot catches a random moment. Related: vfx/brightness-and-timing-values, vfx/effect-anatomy-and-color.
